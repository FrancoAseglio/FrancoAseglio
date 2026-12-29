<img src="./header.svg" alt="Franco Aseglio, DevOps, CI/CD and containers. Junior Cloud &amp; DevOps engineer: 9 lab series, 129 labs, 1034 quiz questions, learning in public." width="100%">

![pipeline](https://img.shields.io/badge/pipeline-running-f9e2af?style=flat-square&labelColor=313244)
![branch](https://img.shields.io/badge/branch-main-89b4fa?style=flat-square&labelColor=313244)
![trigger](https://img.shields.io/badge/trigger-learning_in_public-cba6f7?style=flat-square&labelColor=313244)

<br>

![release](https://img.shields.io/badge/latest_release-minishop-f5c2e7?style=flat-square&labelColor=313244)

<a href="https://francoaseglio.github.io/minishop-path/"><img src="./minishop-home.png" alt="Minishop delivery path: a map of 14 stops, from a local run to a one-click Jenkins pipeline" width="100%"></a>

<br>

![build](https://img.shields.io/badge/job_1-build_·_lab--notes-a6e3a1?style=flat-square&labelColor=313244)

| # | artifact | stage | from … to | labs · quiz | status |
|:-:|:--|:--|:--|:-:|:-:|
| 01 | [**docker**](https://github.com/FrancoAseglio/docker-lab-notes) | `containers` | first container to multi-platform builds | 12 · 116 | ![passed](https://img.shields.io/badge/-passed-a6e3a1?style=flat-square&labelColor=313244) |
| 02 | [**k8s**](https://github.com/FrancoAseglio/k8s-lab-notes) | `containers` | Pods to RBAC, the API and security | 29 · 141 | ![passed](https://img.shields.io/badge/-passed-a6e3a1?style=flat-square&labelColor=313244) |
| 03 | [**github-actions**](https://github.com/FrancoAseglio/github-actions-lab-notes) | `ci/cd` | triggers to reusable workflows | 14 · 103 | ![passed](https://img.shields.io/badge/-passed-a6e3a1?style=flat-square&labelColor=313244) |
| 04 | [**jenkins**](https://github.com/FrancoAseglio/jenkins-lab-notes) | `ci/cd` | setup wizard to delivery pipelines | 12 · 115 | ![passed](https://img.shields.io/badge/-passed-a6e3a1?style=flat-square&labelColor=313244) |
| 05 | [**terraform**](https://github.com/FrancoAseglio/terraform-lab-notes) | `iac` | state to modules and testing | 14 · 83 | ![passed](https://img.shields.io/badge/-passed-a6e3a1?style=flat-square&labelColor=313244) |
| 06 | [**ansible**](https://github.com/FrancoAseglio/ansible-lab-notes) | `iac` | ad-hoc commands to roles and Vault | 12 · 127 | ![passed](https://img.shields.io/badge/-passed-a6e3a1?style=flat-square&labelColor=313244) |
| 07 | [**gitops**](https://github.com/FrancoAseglio/gitops-lab-notes) | `delivery` | Helm chart to Argo CD canary | 12 · 117 | ![pending](https://img.shields.io/badge/-pending-89dceb?style=flat-square&labelColor=313244) |
| 08 | [**observability**](https://github.com/FrancoAseglio/observability-lab-notes) | `operations` | metrics to logs, traces and SLOs | 12 · 91 | ![pending](https://img.shields.io/badge/-pending-89dceb?style=flat-square&labelColor=313244) |
| 09 | [**linux-admin**](https://github.com/FrancoAseglio/linux-admin-lab-notes) | `systems` | shell tools to SELinux and boot recovery | 12 · 141 | ![running](https://img.shields.io/badge/-running-f9e2af?style=flat-square&labelColor=313244) |

<br>

![package](https://img.shields.io/badge/job_2-package_·_tools-89b4fa?style=flat-square&labelColor=313244)

| artifact | lang | what it does |
|:--|:--|:--|
| [**dotfiles**](https://github.com/FrancoAseglio/dotfiles) | `shell` | macOS dotfiles |
| [**todo-sidebar.nvim**](https://github.com/FrancoAseglio/todo-sidebar.nvim) | `lua` | manage a task list without leaving Neovim |

<br>

![deploy](https://img.shields.io/badge/job_3-deploy_·_manifest-cba6f7?style=flat-square&labelColor=313244)

```yaml
# franco.yaml: how it is built, and what it runs on
apiVersion: profile.franco/v1
kind: Engineer
metadata:
  name: franco
  namespace: devops
  labels:
    level: junior
    mode: learning-in-public
spec:
  image: turin/italy:latest
  command: ["ship", "--small", "--often"]
  habits:
    - automate --if "done it twice"
    - document --while learning
    - test --by "breaking things on purpose"
  stack:
    terminal: [zsh, neovim, git]
    languages: [bash, python, lua]
    containers: [docker, k8s]
    ci-cd: [github-actions, jenkins]
    infrastructure: [linux, terraform, ansible]
    gitops: [helm, kustomize, argocd]
    observability: [prometheus, grafana, loki, opentelemetry]
status:
  phase: Learning
```

<br>

![observe](https://img.shields.io/badge/job_4-observe_·_run_log-fab387?style=flat-square&labelColor=313244)

```diff
Run  franco/profile@main                           trigger: push
────────────────────────────────────────────────────────────────

+ [ OK ]  containers    docker, k8s                      12 + 29
+ [ OK ]  ci/cd         github-actions                        14
+ [ OK ]  iac           terraform, ansible               14 + 12
+ [ OK ]  release       minishop                        14 stops
! [ RUN ] ci/cd         jenkins                              ...
! [ RUN ] delivery      gitops                               ...
! [ RUN ] operations    observability                        ...
! [ RUN ] systems       linux-admin                          ...
- [ ··· ] next          vault, supply-chain security      queued

────────────────────────────────────────────────────────────────
status: in progress             learning in public since day one
```
