<img src="./header.svg" alt="Franco Aseglio, DevOps, CI/CD and containers" width="100%">

![Docker](https://img.shields.io/badge/Docker-89b4fa?style=flat-square&logo=docker&logoColor=89b4fa&labelColor=313244)
![Kubernetes](https://img.shields.io/badge/Kubernetes-74c7ec?style=flat-square&logo=kubernetes&logoColor=74c7ec&labelColor=313244)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-cba6f7?style=flat-square&logo=githubactions&logoColor=cba6f7&labelColor=313244)
![Terraform](https://img.shields.io/badge/Terraform-b4befe?style=flat-square&logo=terraform&logoColor=b4befe&labelColor=313244)
![Ansible](https://img.shields.io/badge/Ansible-eba0ac?style=flat-square&logo=ansible&logoColor=eba0ac&labelColor=313244)
![Jenkins](https://img.shields.io/badge/Jenkins-f38ba8?style=flat-square&logo=jenkins&logoColor=f38ba8&labelColor=313244)
![Automation](https://img.shields.io/badge/Automation-a6e3a1?style=flat-square&logo=gnubash&logoColor=a6e3a1&labelColor=313244)

<br>

![stage 1](https://img.shields.io/badge/stage_1-pipeline_run-cba6f7?style=flat-square&labelColor=313244)

```diff
Run  franco/profile@main                           trigger: push
────────────────────────────────────────────────────────────────

+ [ OK ]  checkout      origin/main                         0.8s
+ [ OK ]  setup         zsh, neovim, git                    2.1s
+ [ OK ]  build         docker build -t skills .           14.3s
+ [ OK ]  test          break things on purpose             9.7s
! [ RUN ] deploy        kubectl apply -f next-level.yaml     ...
- [ ··· ] observe       queued

────────────────────────────────────────────────────────────────
status: in progress             learning in public since day one
```

<br>

![stage 2](https://img.shields.io/badge/stage_2-about-89b4fa?style=flat-square&labelColor=313244)

```dockerfile
FROM turin/italy:latest

# how I work
RUN automate --if "done it twice"
RUN document --while learning
RUN test --by "breaking things on purpose"

CMD ["ship", "--small", "--often"]
```

<br>

![stage 3](https://img.shields.io/badge/stage_3-projects-a6e3a1?style=flat-square&labelColor=313244)

| project | lang | description |
|:--|:--|:--|
| [**dotfiles**](https://github.com/FrancoAseglio/dotfiles) | `shell` | macOS dotfiles |
| [**todo-sidebar.nvim**](https://github.com/FrancoAseglio/todo-sidebar.nvim) | `lua` | manage a task list without leaving Neovim |
| [**docker-lab-notes**](https://github.com/FrancoAseglio/docker-lab-notes) | `dockerfile` | Docker, from first container to multi-platform builds |
| [**k8s-lab-notes**](https://github.com/FrancoAseglio/k8s-lab-notes) | `yaml` | Kubernetes, from Pods to RBAC, the API and security |
| [**github-actions-lab-notes**](https://github.com/FrancoAseglio/github-actions-lab-notes) | `yaml` | GitHub Actions, from triggers to reusable workflows |
| [**terraform-lab-notes**](https://github.com/FrancoAseglio/terraform-lab-notes) | `hcl` | Terraform, from state to modules and testing |
| [**ansible-lab-notes**](https://github.com/FrancoAseglio/ansible-lab-notes) | `yaml` | Ansible, from ad-hoc commands to roles and Vault ![in progress](https://img.shields.io/badge/-in_progress-f9e2af?style=flat-square&labelColor=313244) |

<!-- Uncomment once the repo is pushed and public: delete the blank line above
     and the comment markers, so the rows join the table.
| [**ansible-lab-notes**](https://github.com/FrancoAseglio/ansible-lab-notes) | `yaml` | Ansible, from ad-hoc commands to roles and Vault |
| [**observability-lab-notes**](https://github.com/FrancoAseglio/observability-lab-notes) | `yaml` | Prometheus, Grafana, Loki, OpenTelemetry and SLOs |
| [**gitops-lab-notes**](https://github.com/FrancoAseglio/gitops-lab-notes) | `yaml` | Helm, Kustomize and Argo CD, from chart to canary |
-->

Each **lab-notes** repo is a solo, hands-on series with an interactive quiz.

<br>

![stage 4](https://img.shields.io/badge/stage_4-stack-fab387?style=flat-square&labelColor=313244)

```yaml
apiVersion: profile.franco/v1
kind: Stack
metadata:
  name: franco
  namespace: devops
spec:
  terminal: [zsh, neovim, git]
  languages: [bash, python, lua]
  ci-cd: [github-actions, jenkins]
  containers: [docker, k8s]
  infrastructure: [linux, terraform, ansible]
  # coming soon ─────────────────────────────────
  # gitops: [helm, kustomize, argocd]
  # observability: [prometheus, grafana, loki, opentelemetry]
status:
  phase: Learning
```


