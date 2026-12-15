+++
title = "Helm：Kubernetes 的套件管理工具"
date = 2026-12-15T10:00:00+08:00
tags = ["kubernetes"]
cover = "cover.png"
summary = "認識 Helm Chart 的結構與運作方式，用 Helm 管理 Kubernetes 應用的部署與版本"
+++

# Introduction
Helm 英文意為「舵」，象徵它是協助舵手（Kubernetes）掌舵時不可或缺的工具，是一套專為 Kubernetes 而生的 **Package 管理系統**。

# Helm Chart
透過 Pod、Deployment、Service、Ingress、ConfigMap、Secret、Namespace 等基礎元件的組合，就能在 K8s 上打造出符合自身需求的系統。但光是建立一套簡單的系統，就得牽扯許多 K8s 元件、執行一大堆 `kubectl apply`；隨著系統越來越複雜，元件數量終將變得難以維護。

因此需要一個 Package 管理系統，將一整組元件打包成 Package，以整包為單位進行部署或更新，原本一連串的 `kubectl apply`，只需一個指令就能全部搞定。

<img src="./_src/Helm-Package.png" width="600" alt="Packaging ns, cm, secret, pod, deploy, svc and ing into a Helm package" />

> 在 Helm 的世界裡，Package 被稱為 **Helm Chart**，意為航海圖

事先把航海路線（系統所需的元件與設定）定義好，舵手只要依照航海圖執行，就能抵達預想的目的地

一整組定義好的系統能以 Package 的形式被**分享**與**重複使用**

# Helm Practice
延續 [上一篇](../k8s/) 的 Minikube 環境與 [k8s-playground](https://github.com/Rexturnull/k8s-playground) 範例，把 `ns1` 的元件打包成 Helm Chart。

```bash
# Install
brew install helm

# Scaffold a new chart
cd k8s-practice
helm create helm-chart
```

## Chart Arch
`helm create` 會產生一個 Chart 的基本結構

```text
helm-chart/
├── Chart.yaml      # Chart 的主要資訊
├── values.yaml     # 抽離出來的變數
├── charts/         # 相依的其他 Chart
└── templates/      # 要打包的 K8s 元件 yaml
```

## Package Helm Chart
1. 清空 `templates/` 目錄
2. 將 `ns1` 底下的元件放入 `templates/`，並拿掉檔名中的 id 數字（如 `deploy1.yaml` → `deploy.yaml`）；Namespace 本身不放入，改由 `helm install` 建立
3. 將元件中的 id 數字及 Deployment 的 `replicas` 抽離成變數，統一定義在 `values.yaml`

`values.yaml`
```yaml
nsId: 1
replicas: 3
```

`templates/deploy.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deploy{{ .Values.nsId }}
  namespace: ns{{ .Values.nsId }}
spec:
  replicas: {{ .Values.replicas }}
  ...
```

如此一來，就已經把整套系統打包成 Helm Chart 了。

若在某些情況下需要**複寫部分變數**，可將要複寫的變數和值做成獨立檔案。例如為 `ns2` 準備 `values-ns2.yaml`，將 `nsId` 複寫為 2：

`values-ns2.yaml`
```yaml
nsId: 2
```

在 chart 目錄下透過 `helm template`，可以預覽 templates 套入 values 後渲染出的最終 yaml
```bash
cd k8s-practice/helm-chart

# Render with the default values.yaml
helm template .

# Override values.yaml with values-ns2.yaml
helm template . --values=values-ns2.yaml

# Override a single value from the command line, same result as above
helm template . --set nsId=2
```

## Deploy
Helm 無法接管非它建立的資源，因此要先清掉上一篇用 `kubectl apply` 建立的元件
```bash
kubectl delete namespace ns1
kubectl delete namespace ns2
```

以 release 名稱 `chart1` 部署到 `ns1`，`--create-namespace` 會在 Namespace 不存在時自動建立
```bash
helm install chart1 . -n ns1 --create-namespace
kubectl get all -n ns1
```

同一個 Chart 以 `values-ns2.yaml` 覆寫 `nsId`，部署成另一個 release `chart2`
```bash
helm install chart2 . -n ns2 --create-namespace --values=values-ns2.yaml
kubectl get all -n ns2
```

開通 Ingress 對外連線
```bash
# Keep this terminal open while testing
minikube tunnel
```

# Helm Version Control
除了打包與安裝，Helm 也提供**版本控制**機制：每次 install、upgrade、rollback 都會產生一個新的 Revision，可隨時查看歷史紀錄並還原到任一版本。

## Upgrade
將 `values.yaml` 中的 `replicas` 從 3 改為 1

```yaml
nsId: 1
replicas: 1
```

以修改後的 Chart 更新 `chart1`，產生 Revision 2
```bash
helm upgrade chart1 . -n ns1

# deploy1 now has only 1 pod
kubectl get pods -n ns1

# Show the revision history of chart1
helm history chart1 -n ns1
```

<img src="./_src/Helm-Upgrade.png" width="700" alt="helm upgrade sets deploy1 replicas to 1, history shows revision 2" />

> `helm upgrade` 只會套用 Chart 的差異；若只改了 `app/` 程式碼、Chart 沒變，Pod 不會被重建，需依 [上一篇](../k8s/#redeploy) 的步驟重新 build image，並執行 `kubectl rollout restart`。

## Rollback
不指定版本則還原到上一版（Revision 1），產生 Revision 3
```bash
helm rollback chart1 -n ns1

# deploy1 is back to 3 pods
kubectl get pods -n ns1
helm history chart1 -n ns1
```

<img src="./_src/Helm-Rollback.png" width="700" alt="helm rollback to previous revision restores 3 pods, history shows revision 3" />

指定還原到 Revision 2（`replicas` 為 1），產生 Revision 4
```bash
helm rollback chart1 2 -n ns1

# deploy1 has 1 pod again
kubectl get pods -n ns1
helm history chart1 -n ns1
```

<img src="./_src/Helm-Rollback-Revision.png" width="700" alt="helm rollback to revision 2 sets 1 pod, history shows revision 4" />

> Rollback 不會刪除歷史，而是以目標版本的內容產生一個新的 Revision，因此 `helm history` 會保留每一次的還原紀錄。

# Cleanup
最後移除先前安裝的 Helm Chart，並刪除 Minikube 建立的 Cluster，結束這次 Demo。

移除 release 及其建立的所有元件，`helm delete` 為 `helm uninstall` 的別名
```bash
helm delete chart1 -n ns1
helm delete chart2 -n ns2
helm list -A

# Namespaces created by --create-namespace are not removed with the release
kubectl delete namespace ns1 ns2
```

先在 tunnel 的 Terminal 按 `Ctrl+C` 停止，再刪除整個 Cluster
```bash
minikube delete
```

# Artifact Hub
除了自行打包 Helm Chart，公開的 [Artifact Hub](https://artifacthub.io/) 上也有許多社群無私分享的實用 Helm Chart（如 ingress-nginx、Prometheus、Grafana 等），可直接套用。

以 Artifact Hub 上的 Bitnami nginx 為例
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm search repo nginx
helm install my-nginx bitnami/nginx
```

# Helm vs Kustomize
要解決「多份很像的 YAML」，除了 Helm 之外，另一個常見的選擇是 **Kustomize**。兩者的思路不太一樣：Helm 是**模板 + 變數**，Kustomize 則是**原始 YAML + 疊加修改**。

同樣以 `ns2` 為例，Kustomize 的結構如下

```text
kustomize/
├── base/                    # 共用的原始 YAML，不含任何模板語法
│   ├── kustomization.yaml
│   ├── cm.yaml
│   ├── deploy.yaml
│   └── ...
└── overlays/
    ├── ns1/
    │   └── kustomization.yaml
    └── ns2/
        └── kustomization.yaml   # 只描述 ns2 跟 base 不同的地方
```

`base/deploy.yaml` 就是一般的 K8s YAML，可以直接 `kubectl apply`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deploy
spec:
  replicas: 3
  ...
```

`base/kustomization.yaml` 列出要納入的元件
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - cm.yaml
  - secret.yaml
  - po.yaml
  - deploy.yaml
  - svc.yaml
  - ing.yaml
```

`overlays/ns2/kustomization.yaml` 引用 base，再疊加 ns2 的差異
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
namespace: ns2
patches:
  # Inline patch; can also reference a file: - path: deploy-patch.yaml
  - patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: deploy
      spec:
        replicas: 1
```

Kustomize 已內建在 kubectl 中，不需要另外安裝
```bash
# Render the final YAML, similar to helm template
kubectl kustomize overlays/ns2

# kustomize does not create the namespace for you
kubectl create namespace ns2
kubectl apply -k overlays/ns2
```

兩者的差異：
- **寫法**：Helm 在 YAML 中嵌入 `{{ .Values.xxx }}` 模板語法；Kustomize 維持純 YAML，用 patch 描述差異，可讀性較高，但邏輯判斷能力較弱
- **工具**：Helm 需要另外安裝 CLI；Kustomize 內建於 kubectl，透過 `-k` 即可使用
- **版本控制**：Helm 有 Release 與 Revision，可直接 `helm rollback`；Kustomize 只負責產生 YAML，不記錄部署歷史，版本只能靠 Git 管理
- **分享**：Helm Chart 可以打包發佈到 Chart Repository 與 Artifact Hub；Kustomize 較適合管理團隊自己的多環境設定

> 兩者並不互斥，實務上也常見用 Helm 安裝第三方套件，再用 Kustomize 對產生的 YAML 做最後的客製化。

# Summary
本篇透過 Helm 把上一篇散落的 K8s YAML 打包成 Chart，有了 Helm 或 Kustomize，終於不需要再維護多份長得幾乎一樣的 YAML。但部署這件事，依然仰賴人手動執行指令，新的問題也隨之浮現：
- **重複手動部署**：每次修改都要有人重新 build image、執行 `helm upgrade` 或 `kubectl rollout restart`，步驟一多就容易漏掉
- **被改了卻沒發現**：任何人都能用 `kubectl edit`、`kubectl scale` 直接修改 Cluster 上的資源，Cluster 的實際狀態與 Chart 的定義悄悄不一致，卻沒有人察覺
- **版本不同步**：Git 上的 Chart、本機的 Chart、Cluster 上正在跑的 Release 可能各是不同版本，`helm history` 也只記錄在 Cluster 裡，無法對應到是哪一個 commit 部署上去的

> 下一篇將介紹 **GitOps**，以 Git 作為部署的唯一來源，透過 **Argo CD** 自動把 Git 上的設定同步到 Cluster，並持續偵測兩者之間的差異。
