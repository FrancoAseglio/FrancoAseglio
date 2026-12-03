<img src="./header.svg" alt="Franco Aseglio, DevOps, CI/CD and containers" width="100%">

![Docker](https://img.shields.io/badge/Docker-89b4fa?style=flat-square&logo=docker&logoColor=89b4fa&labelColor=313244)
![Kubernetes](https://img.shields.io/badge/Kubernetes-74c7ec?style=flat-square&logo=kubernetes&logoColor=74c7ec&labelColor=313244)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-cba6f7?style=flat-square&logo=githubactions&logoColor=cba6f7&labelColor=313244)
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

LABEL name="Franco Aseglio"
LABEL focus="DevOps, cloud, CICD, containers"

ENV OS=macOS \
    SHELL=zsh \
    EDITOR=neovim

# principles
RUN automate --if "done it twice"
RUN document --while learning

CMD ["ship", "--small", "--often"]
```

<br>

![stage 3](https://img.shields.io/badge/stage_3-projects-a6e3a1?style=flat-square&labelColor=313244)

| project | lang | description |
|:--|:--|:--|
| [**dotfiles**](https://github.com/FrancoAseglio/dotfiles) | `shell` | macOS dotfiles |
| [**todo-sidebar.nvim**](https://github.com/FrancoAseglio/todo-sidebar.nvim) | `lua` | manage a tasks list without leaving Neovim |
| [**docker-lab-notes**](https://github.com/FrancoAseglio/docker-lab-notes) | `javascript` | solo, hands-on Docker notes, interactive quiz |
| [**k8s-lab-notes**](https://github.com/FrancoAseglio/k8s-lab-notes) | `javascript` | solo, hands-on Kubernetes notes, interactive quiz |
| [**github-action-lab-notes**](https://github.com/FrancoAseglio/github-action-lab-notes) | `javascript` | solo, hands-on github actions notes, interactive quiz |

<br>

![stage 4](https://img.shields.io/badge/stage_4-stack-fab387?style=flat-square&labelColor=313244)

```toml
[terminal]
tools = ["zsh", "neovim", "git"]

[devops]
tools = ["docker", "kubernetes", "github-actions", "jenkins", "linux"]

[languages]
tools = ["bash", "lua", "python"]
```

