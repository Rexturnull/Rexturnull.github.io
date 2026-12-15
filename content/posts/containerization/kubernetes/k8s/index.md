+++
title = "Kubernetes 架構介紹與部署實作"
date = 2026-12-11T09:00:00+08:00
tags = ["kubernetes"]
cover = "cover.jpg"
summary = "認識 Kubernetes 的 Pod、Service、Ingress 等核心元件，並用 Minikube 在本機部署一個跨 Namespace 的簡單網站，並進行連線測試"
+++

# Introduction
Kubernetes 一詞源自希臘文，意為「舵手」，象徵引導一個個 Container 駛向它們該去的地方。由於名稱較長，取首字母 K 與尾字母 s，中間 8 個字母以數字 8 代替，因此常簡稱為 K8s。

# Why Kubernetes
傳統上，系統需要多少個節點，就準備多少臺主機，並將對應的應用程式部署上去。但這種做法容易造成資源分配不均與浪費，某些應用程式可能只需要少量運算資源，卻獨佔了整臺機器。

<img src="./_src/Resource-Allocation.drawio.svg" width="600" alt="Uneven resource allocation across physical machines" />

一旦機器故障，或使用量超過系統負荷，都得仰賴人工檢查與維護。若只是少量機器，還能勉強應付；但當規模持續擴大，需要同時部署、管理成千上萬臺機器與應用程式時，情況就會變得混亂且難以掌控...

# K8s Architecture

## Cluster, Node, Pod & Deployment

> 在 Cluster 中部署應用程式，需先將它包裝成 Container，再把一到多個 Container 包裝成 K8s 最小執行單位 Pod，最後由 Control Plane 把 Pod 排程到合適的 Node 上執行。

<table style="border:none;border-collapse:collapse;">
<tr>
<td style="border:none;padding:0;"><img src="./_src/Cluster-Physical.drawio.svg" width="400" alt="Kubernetes cluster physical view" /></td>
<td style="border:none;padding:0;"><img src="./_src/Cluster-Virtual.drawio.svg" width="400" alt="Kubernetes cluster virtual view" /></td>
</tr>
</table>

**Cluster**：
由多臺機器組成的叢集，對外是提供運算資源的單位；實體上是一群機器，抽象上則像一座有自己內網的虛擬資料中心

**Node**：
Cluster 中的一臺機器，分為負責排程與管理資源的 **Control Plane**，以及接收指令、實際執行 Pod 的 **Worker Node**

**Pod**：
K8s 的最小執行單位，抽象概念上可視為一臺虛擬主機，Pod 的資訊記錄在 Control Plane，實際運行在 Node 上

**Deployment**：
可單獨部署一個 Pod，也可透過 Deployment 批量部署多個相同的 Pod，達到水平擴充與自我修復的效果

## Service

> Pod 能順利執行起來後，下一個要解決的問題，就是打通 Pod 與 Pod 之間的網路連線。

<table style="border:none;border-collapse:collapse;">
<tr>
<td style="border:none;padding:0;"><img src="./_src/Service-Physical.drawio.svg" width="400" alt="Kubernetes service physical view" /></td>
<td style="border:none;padding:0;"><img src="./_src/Service-Virtual.drawio.svg" width="400" alt="Kubernetes service virtual view" /></td>
</tr>
</table>

Cluster 有自己的內網並與外界隔絕。Pod 建立時會被隨機分配一個內網動態 IP，但 Pod 隨時可能被重建、IP 也會跟著改變。因此需要一個**內部的虛擬路由器**作為 Pod 的網路接口，把流量導向對應的 Pod，這個元件就是 **Service**。

## Ingress

> Pod 之間能互相溝通後，接著要打通 Cluster 內部與外部的網路連線。

<table style="border:none;border-collapse:collapse;">
<tr>
<td style="border:none;padding:0;"><img src="./_src/Ingress-Physical.drawio.svg" width="400" alt="Kubernetes ingress physical view" /></td>
<td style="border:none;padding:0;"><img src="./_src/Ingress-Virtual.drawio.svg" width="400" alt="Kubernetes ingress virtual view" /></td>
</tr>
</table>

我們需要一個對外的虛擬路由器來對接外部流量，這個元件就是 **Ingress Controller**，實體上以 Pod 的形式運行在 Node 上。

透過定義 Ingress 路由規則，就能串接外部請求到 Service，最終進入到 Pod 中進行處理，並將結果沿相反路徑回覆給請求者。

## ConfigMap, Secret & Namespace

> 我們常把應用程式的參數抽離成環境變數，這樣要修改參數時，不需要大費周章重新打包、部署。

<table style="border:none;border-collapse:collapse;">
<tr>
<td style="border:none;padding:0;"><img src="./_src/Config-Physical.drawio.svg" width="400" alt="Kubernetes configmap secret namespace physical view" /></td>
<td style="border:none;padding:0;"><img src="./_src/Config-Virtual.drawio.svg" width="626" alt="Kubernetes configmap secret namespace virtual view" /></td>
</tr>
</table>

**ConfigMap**：存放一般的設定參數（明碼）

**Secret**：存放密碼等機敏資訊，但預設只是 base64 編碼，並不是加密

**Namespace**：
K8s 為了讓專案之間能在邏輯上彼此隔離，提供 Namespace，對不同專案做明確的切割與管理。
Pod 和 Service 都必定隸屬於某個 Namespace，K8s 也會為每個 Pod 和 Service 建立各自的 DNS record，讓 Cluster 內部的應用程式能透過簡單的 DNS 規則互相溝通。

# Minikube

> Minikube quickly sets up a **local Kubernetes cluster** on macOS, Linux, and Windows. We proudly focus on helping application developers and new Kubernetes users.
>
> <cite>— [minikube Documentation](https://minikube.sigs.k8s.io/docs/)</cite>

本文章使用 Podman 當容器引擎，因此驅動需要指定 `podman`
```bash
# Install
brew install minikube

# Start minikube with the podman driver
minikube start --driver=podman
```

**kubectl** 是操作 Cluster 的指令工具，透過 brew 安裝 Minikube 時會一併裝好。

啟動後先觀察看看 Cluster 裡預設有哪些資源
```bash
kubectl get nodes
kubectl get namespaces
kubectl get pods
kubectl get pods -A
kubectl get services -A
```

<img src="./_src/Minikube-Initial-Output.png" width="600" alt="kubectl output right after minikube start" />

<img src="./_src/Minikube-Initial.drawio.svg" width="1000" alt="Minikube cluster right after start" />

**Node**：
只有一臺 `minikube`，同時身兼 Control Plane 與 Worker Node；`ROLES` 雖然只顯示 `control-plane`，但一樣能執行 Pod

**Namespace**：
預設建立 4 個 Namespace，應用程式沒指定時會放在 `default`，K8s 的系統元件則集中在 `kube-system`

**Pod**：
`default` 底下還沒有任何 Pod；加上 `-A` 查看所有 Namespace，會發現 Control Plane 的元件其實也是以 Pod 的形式運行在 `kube-system` 中
- `kube-apiserver`：Cluster 的唯一入口，kubectl 的指令都是送到這裡
- `etcd`：儲存 Cluster 所有狀態的資料庫
- `kube-scheduler`：決定 Pod 要排程到哪個 Node
- `kube-controller-manager`：持續讓實際狀態符合期望狀態，例如 Pod 掛了就補上
- `coredns`：提供 Cluster 內部的 DNS 解析
- `kube-proxy`：在 Node 上維護 Service 的網路轉發規則
- `kindnet`：負責 Pod 之間的網路連線
- `storage-provisioner`：Minikube 提供的儲存空間配置元件

**Service**：
`default` 中的 `kubernetes` 是 API Server 在 Cluster 內部的入口；`kube-system` 中的 `kube-dns` 則對應 CoreDNS，讓 Pod 能透過名稱找到 Service

# K8s Practice

## Architecture
我們架設一個簡單的 .NET 網站，相關的 Demo 檔案放在 [k8s-playground](https://github.com/Rexturnull/k8s-playground)。

`app/` 是 .NET 網站，`k8s/` 是對應的 K8s 元件 YAML 檔案。我們建立兩個 Namespace，裡面的資源完全相同，包含 Pod 與 Deployment，結構如下：

```text
minikube
├── ns1
│   ├── cm1、secret1
│   ├── po1 → po1-svc
│   ├── deploy1 → deploy1-svc
│   └── ing1
└── ns2
    ├── cm2、secret2
    ├── po2 → po2-svc
    ├── deploy2 → deploy2-svc
    └── ing2
```

<img src="./_src/Minikube-Practice.drawio.svg" width="560" alt="Practice resources in two namespaces" />

## Deploy
先把 Image 建置到 minikube 節點裡
```bash
minikube image build -t k8s-demo-app:latest ./k8s-practice/app

podman images

minikube image ls | grep k8s-demo-app
```

接著部署所有資源
```bash
# Namespaces first: apply -f on a folder runs in filename order
kubectl apply -f k8s-practice/k8s/ns1.yaml
kubectl apply -f k8s-practice/k8s/ns2.yaml

# Apply everything else
kubectl apply -f k8s-practice/k8s/

# List resources
kubectl get all -n ns1
kubectl get all -n ns2
```
```bash
# ClusterIP is internal only: port-forward for testing, Ingress in practice.
kubectl port-forward -n ns2 svc/deploy2-svc 8080:80
```

## Ingress
Minikube 以 addon 的方式提供 Ingress Controller，啟用後會在 `ingress-nginx` 中建立對應的 Pod
```bash
minikube addons enable ingress
kubectl get pods -n ingress-nginx
```

Ingress 路由規則在 Deploy 時已一併套用，確認是否已分配到 `ADDRESS`
```bash
kubectl get ingress -n ns1
kubectl get ingress -n ns2
```

Cluster 跑在 Podman 裡，外部連不進去，需要透過 `minikube tunnel` 把流量導進 Ingress Controller
```bash
# Keep this terminal open while testing
minikube tunnel
```

## External Access
另開一個 Terminal，透過 Ingress 連到單獨部署的 Pod
```bash
curl http://localhost/po1
curl http://localhost/po2
```

<img src="./_src/Ingress-Curl-Pod.png" width="500" alt="curl po1 and po2 through Ingress" />

> `Server` 是處理這次請求的 Pod IP，`Username` 來自 ConfigMap，`Password` 則來自 Secret，兩個 Namespace 各自讀到自己的設定。

接著連到 Deployment，並連續發送多次請求
```bash
curl http://localhost/deploy1
curl http://localhost/deploy2

# Send 6 requests and print only the Server line
for i in 1 2 3 4 5 6; do curl -s http://localhost/deploy1 | head -1; done
```

<img src="./_src/Ingress-Curl-Deploy.png" width="640" alt="curl deploy1 and deploy2 through Ingress" />

> `deploy1` 有 3 個 Pod，從 `Server` IP 可以看到請求會落在不同的 Pod 上，代表流量被分散到 Deployment 底下的多個 Pod。

## Pod Connection
Demo 網站支援 `?url=` 參數，Pod 收到請求後會在 Cluster 內部代為連線到該網址，藉此測試 Pod 之間的連線。

同一個 Namespace 內，直接用 Service 名稱就能連到
```bash
curl "http://localhost/po1/?url=http://deploy1-svc"
```

<img src="./_src/Pod-Connection-Same-Ns.png" width="720" alt="po1 connects to deploy1-svc in the same namespace" />

跨 Namespace 則需要加上 Namespace 名稱
```bash
# <service>.<namespace>
curl "http://localhost/po1/?url=http://deploy2-svc.ns2"

# Full DNS name: <service>.<namespace>.svc.cluster.local
curl "http://localhost/po1/?url=http://deploy2-svc.ns2.svc.cluster.local"
```

<img src="./_src/Pod-Connection-Cross-Ns.png" width="720" alt="po1 connects to deploy2-svc across namespaces" />

反方向從 `ns2` 連回 `ns1` 也一樣
```bash
curl "http://localhost/po2/?url=http://deploy1-svc.ns1"
```

<img src="./_src/Pod-Connection-Reverse.png" width="720" alt="po2 connects back to deploy1-svc in ns1" />

> Namespace 只做名稱上的區隔，預設情況下不同 Namespace 的 Pod 網路是互通的，透過 K8s 的 DNS 規則就能找到彼此的 Service。


## Redeploy
修改 `app/` 的程式碼後，需要重新 build image，並讓 Pod 換上新版本：

- `podman build` 的 image 只存在本機 Podman，minikube 看不到，要用 `minikube image build` 建在 Cluster 裡
- Pod 使用 `imagePullPolicy: Never` 搭配 `latest` tag，K8s 無從得知 image 已更新，必須手動重建 Pod

```bash
# APP_VERSION is shown on the page as Image Version
# minikube uses containerd (buildctl): pass build args via --build-opt=opt=build-arg:KEY=VALUE
minikube image build -t k8s-demo-app:latest \
  --build-opt=opt=build-arg:APP_VERSION=$(git rev-parse --short HEAD) \
  ./k8s-practice/app
```
```bash
# Deployment: rolling restart replaces Pods one by one without downtime
kubectl rollout restart deploy/deploy1 -n ns1
kubectl rollout restart deploy/deploy2 -n ns2
kubectl rollout status deploy/deploy1 -n ns1

# Standalone Pod has no controller: delete and re-apply
kubectl delete pod po1 -n ns1
kubectl delete pod po2 -n ns2
kubectl apply -f k8s-practice/k8s/po1.yaml -f k8s-practice/k8s/po2.yaml
```
```bash
kubectl exec -n ns1 deploy/deploy1 -- printenv APP_VERSION
curl http://localhost/deploy1
```

> 這裡也能看出 Deployment 與單獨 Pod 的差異：Deployment 能滾動更新、服務不中斷；單獨的 Pod 只能刪掉重建。

也可以用瀏覽器開啟 `http://localhost/po1`，頁面下方的 **Connection Test** 依照上面的寫法分組，直接點選就能測試連線：
- **Same Namespace**：`<service>`
- **Cross Namespace**：`<service>.<namespace>`
- **Full DNS Name**：`<service>.<namespace>.svc.cluster.local`
- **Load Balancing**：Cluster 內部經過 Service 的流量分配，連續發送 6 次請求並只列出每次的 `Server`；上面的 `for` 迴圈則是從外部經過 Ingress 的流量分配

<img src="./_src/Pod-Connection-Web.png" width="720" alt="Demo page with Ingress links and Connection Test" />


# Headlamp

> Headlamp is an easy-to-use and extensible Kubernetes web UI.
>
> <cite>— [Headlamp Documentation](https://headlamp.dev/docs/latest/)</cite>

前面都是透過 kubectl 指令查看資源，但元件一多，就很難一眼看出彼此之間的關係，這時可以借助圖形化工具來輔助。

Headlamp 是 CNCF 的 K8s 圖形化管理工具，會直接讀取 `~/.kube/config` 連線到 Cluster，不需要額外在 Cluster 裡安裝任何元件

**CNCF**：
Cloud Native Computing Foundation，隸屬於非營利組織 Linux Foundation，負責託管 Kubernetes、Prometheus、Envoy 等雲原生開源專案，K8s 生態系中常見的工具多半都出自 CNCF

```bash
# Install
brew install --cask headlamp

# Make sure the cluster is running and the context is minikube
minikube status
kubectl config current-context

open -a Headlamp
```

開啟後選擇 `minikube`，左側點選 **Map**，上方 Namespace 篩選 `ns1`、`ns2`，就能看到各元件之間的拓撲圖

<img src="./_src/Headlamp-Map.png" width="800" alt="Headlamp Map view of ns1 and ns2 components" />

> 圖中可以看到 Ingress → Service → Pod 的流量路徑；而 Deployment 其實是透過 **ReplicaSet** 來維持 Pod 的數量，再由 ReplicaSet 管理底下的多個 Pod。

# Summary
本篇從架構開始認識 K8s 的元件，再透過 Minikube 在本機實際建置一座 Cluster：
- **Pod** 是最小執行單位，**Deployment** 則負責批量部署與自我修復
- **Service** 提供 Pod 穩定的網路接口，**Ingress** 負責把外部流量導進 Cluster
- **ConfigMap**、**Secret** 把設定從應用程式中抽離
- **Namespace** 則用來切分專案，但預設網路仍互通

不過從上面實作下來其實也會發現，光是一個簡單的網站就需要十幾個 YAML 檔，兩個 Namespace 之間的差異也只是名稱和編號不同，卻得各自維護一份。當應用程式越來越多、環境越來越複雜時，這些 YAML 會變得難以管理。

> 下一篇將介紹 **Helm**，看看如何把這些 YAML 打包成可重複使用的 Chart，用參數產生不同環境的設定，並管理部署的版本。
