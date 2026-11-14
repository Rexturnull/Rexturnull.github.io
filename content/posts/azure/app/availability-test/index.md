+++
title = "Private 內網中自建 Availability Test：WebJob 實作"
date = 2026-11-14T09:00:00+08:00
tags = ["azure", "availability"]
cover = "cover.jpg"
summary = "Private 環境下內建 Availability Test 無法使用，我們可以採用內網 WebJob 自建探測，並將結果送到 Application Insights"
+++

# Introduction

最近在工作上遇到一個問題：基於安全性考量，公司的服務都透過 Private Endpoint 放在內網。這導致部分 Azure 原生的監控工具無法使用，例如 Application Insights 的 Availability Test。經過詢問與研究後發現，可以用客製化的方式達到同樣的效果。以下會簡單介紹其做法，並展示實際的運作結果。

# Availability Tests

Availability Test 是 Application Insights 提供的可用性探測功能：由 Azure 在各地區的探測節點定時對目標 URL 發出請求，檢查回應狀態與延遲，失敗時再觸發告警。

目前官方推薦的做法是使用 Standard test：

> Application Insights supports **Standard tests** for current availability monitoring
>
> <cite>— [Application Insights availability tests: Types of availability tests](https://learn.microsoft.com/en-us/azure/azure-monitor/app/availability#types-of-availability-tests)</cite>

不過 Standard test 有個限制，官方文件明確指出被探測的目標必須是 Public 的：

> They work for any HTTP or HTTPS endpoint accessible from the **public internet**, including REST APIs that your service depends on.
>
> <cite>— [Application Insights availability tests](https://learn.microsoft.com/en-us/azure/azure-monitor/app/availability)</cite>

> The URL can be any webpage you want to test, but it must be visible from the **public internet**.
>
> <cite>— [Application Insights availability tests: Create an availability test](https://learn.microsoft.com/en-us/azure/azure-monitor/app/availability#create-an-availability-test)</cite>

# Official Guidance

既然 Standard test 打不到內網，官方給的建議的方式是**在網路內部自行探測，再把結果送進 Application Insights**，實務上就是用 `TrackAvailability()` 寫自訂的 Availability Test：

> If you're testing behind a virtual network or testing **nonpublic endpoints**, you need to use the Functions Premium plan.
>
> <cite>— [Monitor .NET and Node.js Applications with Application Insights (Classic API 2.x)](https://learn.microsoft.com/en-us/previous-versions/azure/azure-monitor/app/classic-api#custom-availability-tests-with-trackavailability)</cite>

官方範例是用 Azure Functions 的 Timer Trigger 定時執行探測邏輯，結果會出現在 Availability 頁面，並標示為 **CUSTOM**。本文改用 App Service 的 WebJob 實作，排程加 `TrackAvailability()` 的概念相同。

需要留意的是，`TrackAvailability()` 這種自訂測試屬於舊版 SDK 的做法，官方文件已不再維護，並建議能用 Standard test 時就優先使用：

> Custom availability tests with `TrackAvailability()` are archived Classic API guidance: For existing implementations, see Custom availability tests with `TrackAvailability()`. Use standard tests for current availability monitoring when possible.
>
> <cite>— [Application Insights availability tests: Types of availability tests](https://learn.microsoft.com/en-us/azure/azure-monitor/app/availability#types-of-availability-tests)</cite>

---

# Implementation

## Overview

WebJob 的原始碼放在 [Availability-Web-Job](https://github.com/Rexturnull/Availability-Web-Job)，是一個 .NET console 應用程式，以 App Service 的 continuous WebJob 執行，不提供任何 HTTP endpoint，也不需要額外的 worker service host。`settings.job` 設定了 `is_singleton=true`，避免 App Service scale out 時多個 instance 同時探測。

這裡先講一個所有 continuous WebJob 共通的啟動方式：部署後 App Service 會從 `App_Data/jobs/continuous/<WebJob 名稱>/` 底下找 `run.cmd`，並依它寫的指令啟動程式。這個專案的 `run.cmd` 內容只有一行，直接呼叫 `dotnet` 啟動 publish 出來的 DLL：

```text
dotnet app-insights-availability-webjob.dll
```


整體流程是：WebJob 定時從內網對各個目標做探測，再把每個探測的結果用 `TrackAvailability()` 回報到 Application Insights。

<img src="./_src/webjob-architecture.drawio.png" width="800" alt="WebJob 架構圖：ASE 內的 WebJob 透過 Managed Identity 對 Storage、Key Vault、App Service、SQL 做探測，並以 TrackAvailability() 將結果回報到 Application Insights，再由 Metric 與 Log Analytics 呈現" />

下面三段是整個專案最重要的程式碼，其餘都是各個探測的細節。

## Timer Trigger

排程使用 WebJobs SDK 的 `TimerTrigger`（[Functions.cs](https://github.com/Rexturnull/Availability-Web-Job/blob/master/Functions.cs)）：

```csharp
public async Task RunProbesAsync(
    [TimerTrigger("%ProbeSchedule%", RunOnStartup = true, UseMonitor = false)] TimerInfo timerInfo,
    CancellationToken cancellationToken)
{
    await probeWorker.RunOnceAsync(cancellationToken);
}
```

- `%ProbeSchedule%` : 會從環境變數 `ProbeSchedule` 讀取，可填 `00:01:00` ，沒設定時預設每分鐘一次。
- `RunOnStartup = true` : 讓 WebJob 一啟動就先跑一次，部署完馬上就能驗證。
- `UseMonitor = false` : 不需要額外準備 `AzureWebJobsStorage` 來保存 timer 的狀態，每次探測都是獨立的、無狀態的。

## Run Probe

每個探測都包在同一個流程裡（[ProbeWorker.cs](https://github.com/Rexturnull/Availability-Web-Job/blob/master/Services/ProbeWorker.cs)）：計時、執行探測，探測丟出例外就視為失敗：

```csharp
Stopwatch stopwatch = Stopwatch.StartNew();
try
{
    await probe(operationId, properties, stoppingToken);
    stopwatch.Stop();
    availabilityTelemetryClient.Track(testName, startedAt, stopwatch.Elapsed, true,
        "Availability probe completed successfully.", operationId, properties);
}
catch (Exception exception)
{
    stopwatch.Stop();
    availabilityTelemetryClient.TrackException(exception, testName, operationId);
    availabilityTelemetryClient.Track(testName, startedAt, stopwatch.Elapsed, false,
        exception.Message, operationId, properties);
}
```

探測執行過程中會把目前進行到哪一步記在 `properties["step"]`，失敗時轉成 `failedStep` 一起送出，在 Portal 上就能直接看出是卡在哪一步。

## TrackAvailability

真正把結果送進 Application Insights 的只有這幾行（[AvailabilityTelemetryClient.cs](https://github.com/Rexturnull/Availability-Web-Job/blob/master/Services/AvailabilityTelemetryClient.cs)），對應的就是官方文件裡的 `TrackAvailability()`：

> Send information about availability of an application. Create a separate AvailabilityTelemetry instance for each call to TrackAvailability(AvailabilityTelemetry).
>
> <cite>— [TelemetryClient.TrackAvailability Method](https://learn.microsoft.com/en-us/dotnet/api/microsoft.applicationinsights.telemetryclient.trackavailability)</cite>

> Telemetry type used for availability web test results.
>
> <cite>— [AvailabilityTelemetry Class](https://learn.microsoft.com/en-us/dotnet/api/microsoft.applicationinsights.datacontracts.availabilitytelemetry)</cite>

```csharp
AvailabilityTelemetry telemetry = new(testName, timestamp, duration, options.Location, success, message)
{
    Id = operationId
};

telemetryClient.TrackAvailability(telemetry);
telemetryClient.Flush();
```

- `testName` 會變成 Availability 頁面上的測試名稱，本範例以 `{TestName}-heartbeat`、`-storage`、`-keyvault`、`-sql` 區分四個探測。
- `location` 會顯示在 Test location 欄位。
- `Flush()` 確保結果在 WebJob 繼續執行下一個探測前就已送出。

# Probes

WebJob 專案中內建四個探測，可以分別用 `Heartbeat__Enabled`、`Storage__Enabled`、`KeyVault__Enabled`、`Sql__Enabled` 開關，每個探測各自送出一筆 availability 結果。除了 Heartbeat 是取代內建的 Availability Test，其他三個是順便驗證 WebJob 所在環境能不能連到相依的 Azure 資源，如果不需要的話可以自行關閉。

## Heartbeat

等同於內建 Availability Test 做的事，只是請求改由內網發出：對 `ApplicationInsights__EndpointUrl` 發 HTTP GET，非 2xx 或逾時就視為失敗。

```csharp
using HttpResponseMessage response = await httpClient.GetAsync(applicationInsightsOptions.EndpointUrl, timeout.Token);
response.EnsureSuccessStatusCode();
```

## Storage

使用 managed identity 對 Blob container 實際做一次寫入，驗證權限與網路路徑都正常（[BlobProbeWriter.cs](https://github.com/Rexturnull/Availability-Web-Job/blob/master/Services/BlobProbeWriter.cs)）：

1. `upload` : 寫入一個隨機命名的 JSON blob。
2. `verify` : 讀回內容比對。
3. `cleanup` : 只保留最新 N 個探測 blob；若`Storage__RetainCount=0` 則驗證後直接刪除。

```csharp
properties["step"] = "upload";
await blobClient.UploadAsync(stream, new BlobUploadOptions { /* ... */ }, cancellationToken);

properties["step"] = "verify";
BlobDownloadResult download = await blobClient.DownloadContentAsync(cancellationToken);
if (download.Content.ToString() != content)
{
    throw new InvalidOperationException("Blob content read back does not match the uploaded content.");
}
```

> managed identity 需要 Role : Storage Blob Data Contributor

## Key Vault

用 managed identity 讀取指定的 secret，只確認可讀不記錄 secret 的值，只記錄名稱與版本：

```csharp
properties["secretName"] = keyVaultOptions.SecretName!;
properties["secretVersion"] =
    (await keyVaultSecretReader.GetSecretAsync(keyVaultOptions.SecretName!, stoppingToken)).Properties.Version;
```

> managed identity 需要 Role : Key Vault Secrets User

## SQL

連線到 Azure SQL 並執行查詢（預設 `SELECT 1`）。連線字串有兩種來源，擇一設定：直接放在 `Sql__ConnectionString`，或放在 Key Vault，由 `Sql__ConnectionStringSecretName` 指定 secret 名稱。後者每次探測都會重新讀取，secret 輪替後下一輪就生效（[SqlProbe.cs](https://github.com/Rexturnull/Availability-Web-Job/blob/master/Services/SqlProbe.cs)）。

```csharp
await using SqlConnection connection = new(builder.ConnectionString);
await connection.OpenAsync(cancellationToken);

await using SqlCommand command = new(options.Query, connection);
await command.ExecuteScalarAsync(cancellationToken);
```

# Deploy on ASE

## Environment Variables

這個 WebJob **所有設定都只來自環境變數**，也就是 App Service 的 Application settings，程式不讀取任何 JSON 設定檔。好處是同一份程式搬到另一個網站，只要換一組環境變數就能使用。

[Program.cs](https://github.com/Rexturnull/Availability-Web-Job/blob/master/Program.cs) 中先移除 WebJobs SDK 預設加入的 `appsettings.json` 來源，再只加入環境變數：

```csharp
builder.ConfigureAppConfiguration(configuration =>
{
    foreach (IConfigurationSource source in configuration.Sources.OfType<FileConfigurationSource>().ToList())
    {
        configuration.Sources.Remove(source);
    }

    configuration.AddEnvironmentVariables();
});
```

接著把設定綁到對應的 Options 類別：

```csharp
services.Configure<StorageOptions>(configuration.GetSection(StorageOptions.SectionName));
```

.NET 的設定系統會把環境變數名稱中的雙底線 `__` 當成階層分隔符，所以 `Storage__ContainerName` 會對應到 `Storage` 區段底下的 `ContainerName`，也就是 `StorageOptions.ContainerName`。

在 App Service 的 `Environment variables` 頁面新增這些 App settings：

<img src="./_src/env-variables.png" width="800" alt="App Service Environment variables 頁面" />

幾個設定上的重點：

- 沒設定時會依序找備援變數：連線字串可改用 App Service 連結 Application Insights 後自動產生的 `APPLICATIONINSIGHTS_CONNECTION_STRING`，測試名稱預設用 `WEBSITE_SITE_NAME`，location 預設用 `REGION_NAME`，managed identity 的 client ID 可用 `AZURE_CLIENT_ID`。
- `Storage__Enabled`、`KeyVault__Enabled`、`Sql__Enabled` 沒設定時都視為 `true`，所以**不使用的探測必須明確設成 `false`**，否則會因為缺少設定而啟動失敗。
- 啟用的探測若缺少必要設定，WebJob 啟動時就會失敗並列出缺少的 key。啟動 log 也會印出每個設定目前是來自環境變數、預設值還是備援變數，方便排查。

例如只做 Heartbeat 的站台，需要的設定只有這些：

```text
ApplicationInsights__TestName=web-XXX-XXX-dev-jpw-01
ApplicationInsights__EndpointUrl=https://XXX.dev.example.com
Storage__Enabled=false
KeyVault__Enabled=false
Sql__Enabled=false
```

完整的設定清單與說明請參考 [README](https://github.com/Rexturnull/Availability-Web-Job/blob/master/README.md)。

在開始部署之前，還需要先確認：

- App Service 已指派 user-assigned managed identity，並且依啟用的探測授權前面提到的 Storage、Key Vault 角色與 SQL 使用者。
- ASE 內的 App Service 要能連到 Application Insights ingestion endpoint、Blob endpoint、Key Vault endpoint 與 SQL endpoint（TCP 1433）。

## Package

```powershell
dotnet restore
dotnet build --configuration Release
```

WebJob 需要以 zip 部署，目錄結構必須是：

```text
App_Data/jobs/continuous/app-insights-availability-webjob/
├── run.cmd
├── settings.job
└── app-insights-availability-webjob.dll (以及其他 publish 輸出)
```

> 若是 internal ASE，部署來源必須在可以連到 ASE 內網的位置，例如 self-hosted agent 或同一個 VNet 內的 jump box。本案例則是直接在需要監控的站台內建立 WebJob，所以直接從該站台的 Portal 部署即可。

## Deploy with Portal

在 App Service 的 `WebJobs` 頁面按下 `Add`，新增 continuous WebJob 並上傳 zip。部署完成後，列表中會出現這個 WebJob，狀態為 `Running` 就代表已經啟動：

<img src="./_src/webjobs-blade.png" width="800" alt="App Service WebJobs 頁面" />

## Deploy with Azure CLI

也可以用 Azure CLI 的 zip deploy，適合放進 pipeline 自動化：

```powershell
az webapp deploy `
    --resource-group "<resource-group-name>" `
    --name "<app-service-name>" `
    --src-path "artifacts\app-insights-availability-webjob.zip" `
    --type zip
```

# Application Insights

部署完成後，先確認 App Service 已經連結 Application Insights，WebJob 才有可寫入的 connection string：

<img src="./_src/app-insights-blade.png" width="800" alt="App Service 的 Application Insights 頁面" />

`Live metrics` 可以即時看到 WebJob 每一輪探測送出的 trace，內容就是「Availability probe completed successfully.」：

<img src="./_src/live-metrics.png" width="800" alt="Application Insights Live metrics" />

`Availability` 頁面會列出四個探測，每個都有 **CUSTOM** 標記，這代表它們是透過 `TrackAvailability()` 自行回報的，不是內建的 Standard test：

<img src="./_src/availability-results.png" width="800" alt="Application Insights Availability 頁面" />

也可以在 `Logs` 用 KQL 查詢 `availabilityResults`，統計各個探測的成功與失敗次數：

```kusto
availabilityResults
| where name startswith "web-XXX-XXX-dev-jpw-01"
| summarize total = count(), failed = countif(success == false) by name
```

<img src="./_src/logs-kql-query.png" width="800" alt="Application Insights Logs KQL 查詢結果" />

因為結果已經是 Application Insights 的 availability 資料，後續可以和內建的 Availability Test 一樣，針對這些資料設定 Alert Rule 來做告警。

# Summary

在 Private 環境下，Application Insights 內建的 Availability Test 因為探測節點在公網而無法使用。這篇整理的做法是：在內網自行探測，再用 `TrackAvailability()` 把結果送回 Application Insights。

1. **用 WebJob 取代公網探測節點**：

   以 continuous WebJob 搭配 `TimerTrigger` 定時探測，跑在與目標相同的內網，自然能連到 Private Endpoint 後面的服務

2. **結果仍然回到 Application Insights**：

   每個探測都是一筆 availability 記錄，會出現在 Availability 頁面並標示為 **CUSTOM**，也能沿用 Logs 查詢與 Alert Rule

3. **設定全部交給環境變數**：

   程式不綁定任何環境，換到另一個站台只要換一組 App settings，不使用的探測明確關閉即可

不過這是要自己寫、自己維護的方案，官方也建議能用 Standard test 時就優先使用，雖然可以使用 Vibe Coding 大法門檻不會太高，但依然可以當作一個小練習；因為是自建的程式碼，探測內容就不必只限於一般的 Heartbeat ，順便驗證 Storage、Key Vault、SQL 這些相依資源，也是這個做法的額外好處。

> 現在你的內網站台也有心跳了，可喜可賀！
