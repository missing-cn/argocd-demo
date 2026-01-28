# ArgoCD Deployment Strategies Demo / ArgoCD 发布策略演示

This repository demonstrates three common Kubernetes deployment strategies using ArgoCD, Kustomize, and Argo Rollouts.
本仓库演示了使用 ArgoCD、Kustomize 和 Argo Rollouts 实现的三种常见 Kubernetes 发布策略。

---

## Directory Structure / 目录结构

```
.
├── argocd/               # ArgoCD Application manifests / ArgoCD 应用清单
│   └── applications.yaml # Apps for Rolling, Blue-Green, and Canary / 发布策略应用配置
├── base/                 # Shared base manifests / 共享基础清单
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/             # Environment-specific strategies / 特定发布策略配置
    ├── Rolling/          # Standard K8s RollingUpdate / 标准滚动更新
    ├── Blue-Green/       # Argo Rollouts Blue-Green / 蓝绿发布
    └── Canary/           # Argo Rollouts Canary / 金丝雀发布
```

---

## Installation Guide / 安装指南

### 1. Install ArgoCD (安装 ArgoCD)
**English:**
```bash
# Create namespace
kubectl create namespace argocd
# Install ArgoCD manifests
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```
**中文：**
```bash
# 创建命名空间
kubectl create namespace argocd
# 安装 ArgoCD 清单
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### 2. Install Argo Rollouts Controller (安装 Argo Rollouts 控制器)
**English:**
```bash
# Create namespace
kubectl create namespace argo-rollouts
# Install controller
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
```
**中文：**
```bash
# 创建命名空间
kubectl create namespace argo-rollouts
# 安装控制器
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
```

### 3. Install Argo Rollouts Kubectl Plugin (安装 Kubectl 插件)
**English:**
```bash
# MacOS/Linux via brew
brew install argoproj/tap/kubectl-argo-rollouts
```
**中文：**
```bash
# MacOS/Linux 通过 brew 安装
brew install argoproj/tap/kubectl-argo-rollouts
```

---

## GitOps Configuration / GitOps 配置指南

### ArgoCD Application Setup (ArgoCD 应用配置)
**English:**
Define an `Application` resource with Repo URL, Path (e.g., `overlays/Canary`), and Cluster URL.
**中文：**
定义包含仓库地址 (Repo URL)、路径 (Path，如 `overlays/Canary`) 和集群地址的 `Application` 资源。

---

## Deployment Methods / 发布方法

### 1. Rolling Update (滚动发布)
- **Method**: Standard Kubernetes `Deployment`.
- **Trigger**: Change logic in `base/deployment.yaml`.

### 2. Blue-Green Deployment (蓝绿发布)
- **Method**: Argo Rollouts Blue-Green.
- **Trigger**: Update `overlays/Blue-Green/rollout.yaml`.
- **Promotion**: `kubectl argo rollouts promote demo-app -n demo-blue-green`.

### 3. Canary Deployment (金丝雀发布)
- **Method**: Argo Rollouts Canary.
- **Trigger**: Update `overlays/Canary/rollout.yaml`.
- **Promotion**: `kubectl argo rollouts promote demo-app -n demo-canary`.

---

## How to use / 如何使用
1. Fork this repo / Fork 本仓库。
2. Update `repoURL` in `argocd/applications.yaml` / 在 `argocd/applications.yaml` 中更新仓库地址。
3. Apply applications / 应用配置：`kubectl apply -f argocd/applications.yaml`.
