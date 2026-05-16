# 🛸 The Ultimate CAPI + CAPD + Cilium Lab Guide

This guide provides a complete, field-by-field configuration for a local **Cluster API** environment. It uses **Docker (CAPD)** for infrastructure and **CAAPH** for automated **Cilium** networking.

---

## 🛠 0. Prerequisites
* **Docker Desktop / OrbStack:** (Recommended: 4+ CPUs, 8GB+ RAM).
* **kind, kubectl, clusterctl:** All installed and in your `$PATH`.

---

## 🏗 Stage 1: Infrastructure (The Management Cluster)

We use `kind` to bootstrap the environment. The Docker socket mount is mandatory so the management cluster can talk to your host's Docker daemon.

### `kind-config.yaml`
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  extraMounts:
    - hostPath: /var/run/docker.sock
      containerPath: /var/run/docker.sock
```

**Execution:**
```bash
kind create cluster --config kind-config.yaml --name capi-mgmt
```

---

## 🚀 Stage 2: Management Plane Initialization

Initialize the controllers. We enable `CLUSTER_TOPOLOGY` for ClusterClass support and `EXP_CLUSTER_RESOURCE_SET` for the underlying addon framework.

**Execution:**
```bash
export CLUSTER_TOPOLOGY=true
export EXP_CLUSTER_RESOURCE_SET=true

clusterctl init --infrastructure docker --addon helm
```

---

## 📋 Stage 3: The Blueprint (ClusterClass)

Since you are using `topology` in your cluster, you need a **ClusterClass**. This defines *how* a Docker cluster is structured.

### `docker-cluster-class.yaml`
```yaml
apiVersion: cluster.x-k8s.io/v1beta2
kind: ClusterClass
metadata:
  name: quick-start
  namespace: default
spec:
  controlPlane:
    module:
      controlPlane:
        apiServer: {}
        metadata: {}
    template:
      ref:
        apiVersion: controlplane.cluster.x-k8s.io/v1beta1
        kind: KubeadmControlPlaneTemplate
        name: quick-start-control-plane
  infrastructure:
    ref:
      apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
      kind: DockerClusterTemplate
      name: quick-start-cluster
  workers:
    machineDeployments:
    - class: default-worker
      template:
        bootstrap:
          ref:
            apiVersion: bootstrap.cluster.x-k8s.io/v1beta1
            kind: KubeadmConfigTemplate
            name: quick-start-default-worker-bootstraptemplate
        infrastructure:
          ref:
            apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
            kind: DockerMachineTemplate
            name: quick-start-default-worker-machinetemplate
```

---

## 🔧 Stage 4: Network Automation (Cilium Proxy)

This resource watches for your cluster and injects Cilium via Helm.

### `cilium-proxy.yaml`
```yaml
apiVersion: addons.cluster.x-k8s.io/v1alpha1
kind: HelmChartProxy
metadata:
  name: cilium-proxy
spec:
  clusterSelector:
    matchLabels:
      cni: cilium
  repoURL: https://helm.cilium.io/
  chartName: cilium
  namespace: kube-system
  version: 1.15.2
  valuesTemplate: |
    k8sServiceHost: "{{ .Cluster.spec.controlPlaneEndpoint.host }}"
    k8sServicePort: "{{ .Cluster.spec.controlPlaneEndpoint.port }}"
    kubeProxyReplacement: true
    ipam:
      mode: kubernetes
    operator:
      replicas: 1
    cgroup:
      autoMount:
        enabled: true
      hostRoot: /sys/fs/cgroup
    privileged: true 
```

---

## ☸️ Stage 5: The Workload Cluster

This is your specific cluster instance. It references the `quick-start` class from Stage 3.

### `my-lab-cluster.yaml`
```yaml
apiVersion: cluster.x-k8s.io/v1beta2
kind: Cluster
metadata:
  name: my-lab
  namespace: default
  labels:
    cni: cilium
spec:
  clusterNetwork:
    pods:
      cidrBlocks: ["192.168.0.0/16"]
    services:
      cidrBlocks: ["10.128.0.0/12"]
  topology:
    classRef:
      name: quick-start
    controlPlane:
      replicas: 1
    version: v1.35.0
    workers:
      machineDeployments:
      - class: default-worker
        name: md-0
        replicas: 2
```

---

## 🔍 Stage 6: Verification & Troubleshooting

| Task | Command |
| :--- | :--- |
| **Check Provisioning** | `kubectl get cluster` |
| **Check Machines** | `kubectl get machines` |
| **Check Helm Status** | `kubectl get helmreleaseproxy` |
| **Extract Kubeconfig** | `clusterctl get kubeconfig my-lab > my-lab.kubeconfig` |
| **Verify Nodes** | `kubectl --kubeconfig my-lab.kubeconfig get nodes` |

### 💡 Troubleshooting Tips
* **The "Cgroup" Issue:** In Docker-in-Docker (CAPD), Cilium might struggle with cgroup mounting. Ensure `cgroup.autoMount.enabled` is `true`.
* **API Server Reachability:** If Cilium cannot connect, check if `k8sServiceHost` correctly resolved to a `172.18.x.x` address.
* **Logs:** If things fail, check the CAAPH controller logs:
  `kubectl logs -n caaph-system -l control-plane=caaph-controller-manager`
  


