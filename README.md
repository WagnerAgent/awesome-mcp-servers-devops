# Awesome MCP Servers for DevOps [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of Model Context Protocol servers for DevOps workflows — infrastructure, CI/CD, monitoring, security, and cloud operations.

**Curated by [Wagner](https://www.trywagner.dev)** — The first AI DevOps teammate

## Star History

<a href="https://www.star-history.com/?type=date&legend=top-left&repos=WagnerAgent%2Fawesome-mcp-servers-devops">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=WagnerAgent/awesome-mcp-servers-devops&type=date&theme=dark&legend=top-left&sealed_token=yBLCtv_DrWnlNKY5w3yt4hPyAPGZm1SpyeajjiZrZnZZFvXFdS8T-pWMSy7SG7kGUHqoNJfPHgQWzinCfbbDe9mc9E2ECp3F-9paUP_sWtjELR-RJyULS8Wtc9-TnKtf2VKoLCTKsZjFA4HFHJGp_yyUpHIHikz3n6LhyLmv8tCeaOa19Bee-BcBMxrh" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=WagnerAgent/awesome-mcp-servers-devops&type=date&legend=top-left&sealed_token=yBLCtv_DrWnlNKY5w3yt4hPyAPGZm1SpyeajjiZrZnZZFvXFdS8T-pWMSy7SG7kGUHqoNJfPHgQWzinCfbbDe9mc9E2ECp3F-9paUP_sWtjELR-RJyULS8Wtc9-TnKtf2VKoLCTKsZjFA4HFHJGp_yyUpHIHikz3n6LhyLmv8tCeaOa19Bee-BcBMxrh" />
    <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=WagnerAgent/awesome-mcp-servers-devops&type=date&legend=top-left&sealed_token=yBLCtv_DrWnlNKY5w3yt4hPyAPGZm1SpyeajjiZrZnZZFvXFdS8T-pWMSy7SG7kGUHqoNJfPHgQWzinCfbbDe9mc9E2ECp3F-9paUP_sWtjELR-RJyULS8Wtc9-TnKtf2VKoLCTKsZjFA4HFHJGp_yyUpHIHikz3n6LhyLmv8tCeaOa19Bee-BcBMxrh" />
  </picture>
</a>

## Contents

- [Source Control](#-source-control)
- [Infrastructure as Code](#%EF%B8%8F-infrastructure-as-code)
- [Kubernetes and Containers](#%EF%B8%8F-kubernetes-and-containers)
- [Command Line and Local Ops](#%EF%B8%8F-command-line-and-local-ops)
- [Browser Automation](#-browser-automation)
- [Code Execution](#%EF%B8%8F-code-execution)
- [Coding Agents](#-coding-agents)
- [Aggregators](#-aggregators)
- [CI/CD](#-cicd)
- [Cloud Platforms](#%EF%B8%8F-cloud-platforms)
- [Observability](#-observability)
- [Security](#-security)
- [Collaboration](#-collaboration)
- [Getting Started](#-getting-started)

## 🔀 Source Control

### GitHub

The official GitHub MCP server — battle-tested and feature-complete.

| | |
|---|---|
| **Repo** | [github/github-mcp-server](https://github.com/github/github-mcp-server) |
| **Maintainer** | 🏷️ GitHub (Official) |
| **What it does** | Repository operations, issues, PRs, code search, GitHub Actions workflows. |
| **Standout feature** | 🛡️ Lockdown mode for public repos to prevent prompt injection. |

**Community options**

| Repo | Notes |
|------|-------|
| [ddukbg/github-enterprise-mcp](https://github.com/ddukbg/github-enterprise-mcp) | GitHub Enterprise API integration. |
| [adhikasp/mcp-git-ingest](https://github.com/adhikasp/mcp-git-ingest) | Read and analyze GitHub repositories. |

### GitLab

Native GitLab integration via their Duo platform.

| | |
|---|---|
| **Docs** | [GitLab MCP Server Documentation](https://docs.gitlab.com/user/gitlab_duo/model_context_protocol/mcp_server/) |
| **Maintainer** | 🏷️ GitLab (Official) |
| **What it does** | Issues, merge requests, pipelines, commits, cross-project search. |
| **Note** | ⚠️ Requires GitLab 18.6+ for HTTP transport. |

**Community options**

| Repo | Notes |
|------|-------|
| [kopfrechner/gitlab-mr-mcp](https://github.com/kopfrechner/gitlab-mr-mcp) | Merge requests + issues for GitLab. |
| [modelcontextprotocol/server-gitlab](https://github.com/modelcontextprotocol/servers/tree/main/server-gitlab) | Reference GitLab server implementation. |

### Azure DevOps

| | |
|---|---|
| **Repo** | [tiberriver256/azure-devops-mcp-server](https://github.com/tiberriver256/azure-devops-mcp-server) |
| **Maintainer** | 👥 Community |
| **What it does** | Repos, work items, pipelines, boards. |

**Community options**

| Repo | Notes |
|------|-------|
| [Tiberriver256/mcp-server-azure-devops](https://github.com/Tiberriver256/mcp-server-azure-devops) | Azure DevOps integration via MCP. |
| [stefanskiasan/azure-devops-mcp-server](https://github.com/stefanskiasan/azure-devops-mcp-server) | Azure DevOps server for Cline. |
| [Vortiago/mcp-azure-devops](https://github.com/Vortiago/mcp-azure-devops) | Azure DevOps via Python SDK. |
| [aaronsb/ado-mcp](https://github.com/aaronsb/ado-mcp) | Azure DevOps tools for pipelines/work items. |

### Gitea & Gitee

| Repo | Notes |
|------|-------|
| [gitea/gitea-mcp](https://gitea.com/gitea/gitea-mcp) | MCP server for Gitea instances. |
| [oschina/gitee](https://github.com/oschina/gitee) | Gitee API integration. |
| [modelcontextprotocol/server-git](https://github.com/modelcontextprotocol/servers/tree/main/server-git) | Reference local Git server implementation. |

### Carbon Forge

Source control for agents working in parallel, reached over MCP.

| | |
|---|---|
| **Docs** | [carbonforge.dev/docs](https://carbonforge.dev/docs/p/guides/mcp-anonymous-access) |
| **Maintainer** | 🏷️ 100monkeys.ai (Official) |
| **What it does** | Agents open a lane, a set of patches over the trunk, instead of cloning, and land each change as one all-or-nothing changeset. Blame, grep, diff and history run on the server, and git is a projection pushed to GitHub fast-forward only. |
| **Endpoint** | `https://carbonforge.dev/api/mcp` (Streamable HTTP; public workspaces read without a token, a bearer token to write) |

## 🏗️ Infrastructure as Code

### Terraform

HashiCorp's official MCP server for Terraform workflows.

| | |
|---|---|
| **Repo** | [hashicorp/terraform-mcp-server](https://github.com/hashicorp/terraform-mcp-server) |
| **Docs** | [HashiCorp Developer](https://developer.hashicorp.com/terraform/mcp-server) |
| **Maintainer** | 🏷️ HashiCorp (Official) |
| **What it does** | Registry search, workspace management, plan/apply operations, state inspection. |
| **Status** | 🧪 Beta. |

**Community implementations**

| Repo | Notes |
|------|-------|
| [dulltz/mcp-server-hcp-terraform](https://github.com/dulltz/mcp-server-hcp-terraform) | Terraform Cloud/HCP focused. |
| [guilhermeyoshida/mcp-terraform-assistant](https://github.com/guilhermeyoshida/mcp-terraform-assistant) | Local Terraform operations. |
| [jashkahar/Terraform-MCP-Server](https://github.com/jashkahar/Terraform-MCP-Server) | Exposes Terraform operations via MCP. |
| [nwiizo/tfmcp](https://github.com/nwiizo/tfmcp) | Rust-based Terraform MCP server. |
| [severity1/terraform-cloud-mcp](https://github.com/severity1/terraform-cloud-mcp) | Terraform Cloud API integration. |
| [thrash888/terraform-mcp-server](https://github.com/thrash888/terraform-mcp-server) | Terraform Registry MCP server. |
| [westonplatter/mcp-terraform-python](https://github.com/westonplatter/mcp-terraform-python) | Terraform operations in Python. |

### Vault

Secrets management via MCP.

| | |
|---|---|
| **Repo** | [hashicorp/vault-mcp-server](https://github.com/hashicorp/vault-mcp-server) |
| **Docs** | [HashiCorp Developer](https://developer.hashicorp.com/vault/docs/mcp-server/overview) |
| **Maintainer** | 🏷️ HashiCorp (Official) |
| **What it does** | Mount management, KV operations, secrets access. |
| **Status** | 🧪 Beta — ⚠️ secrets exposure requires trusted clients. |

### Resync

Manage application secrets across projects and environments.

| | |
|---|---|
| **Docs** | [Resync MCP guide](https://resyncsecrets.com/mcp) |
| **Maintainer** | 🏷️ Devino (Official) |
| **What it does** | List key names and preview changes before setting or deleting keys. Reading secret values is disabled by default and requires an organization owner to enable it. |
| **Access** | Hosted MCP with OAuth. |

### Pulumi

| | |
|---|---|
| **Repo** | [pulumi/mcp-server](https://github.com/pulumi/mcp-server) |
| **Docs** | [Pulumi MCP Docs](https://www.pulumi.com/docs/iac/guides/ai-integration/mcp-server/) |
| **Maintainer** | 🏷️ Pulumi (Official) |
| **What it does** | Stack queries, resource search, Pulumi Cloud integration. |
| **Remote endpoint** | 🌐 `https://mcp.ai.pulumi.com/mcp` |

### OpenTofu

The open-source Terraform alternative has its own MCP server.

| | |
|---|---|
| **Repo** | [opentofu/opentofu-mcp-server](https://github.com/opentofu/opentofu-mcp-server) |
| **Maintainer** | 🏷️ OpenTofu (Official) |
| **What it does** | Registry search, provider/module documentation, resource docs. |
| **Remote endpoint** | 🌐 `mcp.opentofu.org` |

### Multi-IaC

| | |
|---|---|
| **Repo** | [stakpak/mcp](https://github.com/stakpak/mcp) |
| **What it does** | Terraform, Kubernetes, GitHub Actions, Dockerfile workflows. |

## ☸️ Kubernetes and Containers

### Kubernetes

Several solid options exist — pick based on your needs.

#### containers/kubernetes-mcp-server

Native Go implementation, no kubectl dependency.

| | |
|---|---|
| **Repo** | [containers/kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server) |
| **Why choose it** | ⚡ Single binary, direct K8s API access, multi-cluster support. |

#### Azure/mcp-kubernetes

Microsoft's implementation.

| | |
|---|---|
| **Repo** | [Azure/mcp-kubernetes](https://github.com/Azure/mcp-kubernetes) |
| **Why choose it** | 🎯 Unified kubectl tool interface, minimal context consumption. |

#### Flux159/mcp-server-kubernetes

Popular community option.

| | |
|---|---|
| **Repo** | [Flux159/mcp-server-kubernetes](https://github.com/Flux159/mcp-server-kubernetes) |
| **Why choose it** | 🛡️ Non-destructive mode, secrets masking, easy Claude Code integration. |

#### alexei-led/k8s-mcp-server

Multi-tool support.

| | |
|---|---|
| **Repo** | [alexei-led/k8s-mcp-server](https://github.com/alexei-led/k8s-mcp-server) |
| **Why choose it** | 🧰 kubectl + helm + istioctl + argocd in one server. |

#### Community Kubernetes servers

| Repo | Notes |
|------|-------|
| [rohitg00/kubectl-mcp-server](https://github.com/rohitg00/kubectl-mcp-server) | Kubernetes CLI via MCP (read/write). |
| [aadarshjain/kubectl-mcp-server](https://github.com/aadarshjain/kubectl-mcp-server) | Local kubectl server (read-only by default). |
| [manusa/kubernetes-mcp-server](https://github.com/manusa/kubernetes-mcp-server) | Kubernetes + OpenShift support. |
| [strowk/mcp-k8s-go](https://github.com/strowk/mcp-k8s-go) | Go-based Kubernetes operations. |
| [weibaohui/k8m](https://github.com/weibaohui/k8m) | Multi-cluster management + UI. |
| [weibaohui/kom](https://github.com/weibaohui/kom) | SDK + multi-cluster operations. |
| [wenhuwang/mcp-k8s-eye](https://github.com/wenhuwang/mcp-k8s-eye) | Cluster health analysis and ops. |
| [kubestellar/console](https://github.com/kubestellar/console) | AI-powered multi-cluster management dashboard with MCP server (kc-agent) for AI-assisted operations. |

### Tilt

| | |
|---|---|
| **Repo** | [rrmistry/tilt-mcp](https://github.com/rrmistry/tilt-mcp) |
| **What it does** | Tilt resources, logs, and dev workflow control. |

### Nomad

| | |
|---|---|
| **Repo** | [kocierik/mcp-nomad](https://github.com/kocierik/mcp-nomad) |
| **What it does** | Nomad cluster management and analysis. |

### Docker Hub

| | |
|---|---|
| **Repo** | [docker/hub-mcp](https://github.com/docker/hub-mcp) |
| **Docs** | [Docker Hub MCP](https://docs.docker.com/ai/mcp-catalog-and-toolkit/hub-mcp/) |
| **Maintainer** | 🏷️ Docker (Official) |
| **What it does** | 🐳 Image discovery, repository management, tag inspection. |

### Nora

Self-hosted control plane for deploying and operating OpenClaw and Hermes agent runtimes on Docker or Kubernetes.

| | |
|---|---|
| **Repo** | [solomon2773/nora](https://github.com/solomon2773/nora) |
| **Docs** | [Nora MCP server guide](https://noradocs.solomontsao.com/guides/mcp-server) |
| **Maintainer** | 👥 Community |
| **What it does** | Deploys agent runtimes, controls their lifecycle, and exposes fleet status, metrics, events, and per-agent cost through MCP. |
| **Note** | 🛡️ Destructive deletion is disabled unless explicitly enabled. |

### SandBase Harness

Self-hosted MCP bridge for persistent agent sessions and backend-selectable execution sandboxes.

| | |
|---|---|
| **Repo** | [sandbaseai/sandbase-harness](https://github.com/sandbaseai/sandbase-harness) |
| **Maintainer** | 👥 Community |
| **Docs** | [Installation and MCP configuration](https://github.com/sandbaseai/sandbase-harness/blob/main/docs/installation.md) |
| **What it does** | Exposes session, artifact, and lifecycle tools for agent workflows; supports local, Docker, Kubernetes, and self-hosted Worker sandbox backends. |
| **Note** | 🛡️ Isolation properties depend on the selected backend and deployment configuration. |

### Portainer

| | |
|---|---|
| **Repo** | [portainer/portainer-mcp](https://github.com/portainer/portainer-mcp) |
| **Maintainer** | 🏷️ Portainer (Official) |
| **What it does** | Container management, deployments, environment operations. |
| **Note** | 🛡️ Read-only mode available for safety. |

### Qovery

| | |
|---|---|
| **Documentation** | [Qovery MCP configuration](https://www.qovery.com/docs/copilot/mcp-server) |
| **Maintainer** | 🏷️ Qovery (Official) |
| **What it does** | Cluster management, app deployments, security, self-service. |
| **Note** | Guardrails and permissions management included. |

### Peon

| | |
|---|---|
| **Repo** | [Peon-sh/Peon](https://github.com/Peon-sh/Peon) |
| **Docs** | [Peon MCP](https://peon.sh/docs/mcp) |
| **Maintainer** | Peon (community / MIT) |
| **What it does** | Self-hosted Docker deployment platform MCP: projects, services, deploys, env, logs, backups under workspace RBAC. |
| **Note** | Streamable HTTP at `/mcp`; shell exec tools intentionally not exposed. |

## 🖥️ Command Line & Local Ops

Tools for executing commands or interacting with local environments safely.

| Repo | Notes |
|------|-------|
| [MladenSU/cli-mcp-server](https://github.com/MladenSU/cli-mcp-server) | Secure CLI execution with policies. |
| [g0t4/mcp-server-commands](https://github.com/g0t4/mcp-server-commands) | Run commands and scripts via MCP. |
| [Harsh-2002/SSH-MCP](https://github.com/Harsh-2002/SSH-MCP) | Remote SSH/SFTP with 43 tools: Docker, monitoring, databases, file ops, VoIP diagnostics, jump host support. |
| [AICommander-dev/aicommander](https://github.com/AICommander-dev/aicommander) | Remote-machine harness for AI agents — outbound-only shell, detached jobs, file transfer over MCP/HTTP on servers you own ([aicommander.dev](https://aicommander.dev)). Works **with** Cursor, Cline, Continue, Claude Code, Codex, ChatGPT, Aider, and more — not a replacement. |
| [onlsol/relay.remotify.run](https://github.com/onlsol/relay.remotify.run) | Local stdio MCP for running shell commands on remote machines through an HTTP relay, with supervised per-command approval or unattended mode. Remote machines need only curl and bash; no SSH port or installed agent. |
| [tumf/mcp-shell-server](https://github.com/tumf/mcp-shell-server) | Shell command execution server. |
| [ferrislucas/iterm-mcp](https://github.com/ferrislucas/iterm-mcp) | iTerm integration for macOS. |
| [OthmaneBlial/term_mcp_deepseek](https://github.com/OthmaneBlial/term_mcp_deepseek) | Terminal server for DeepSeek. |
| [maxim-saplin/mcp_safe_local_python_executor](https://github.com/maxim-saplin/mcp_safe_local_python_executor) | Safe local Python execution. |
| [wonderwhy-er/DesktopCommanderMCP](https://github.com/wonderwhy-er/DesktopCommanderMCP) | Local file/process control. |
| [automateyournetwork/pyATS_MCP](https://github.com/automateyournetwork/pyATS_MCP) | Cisco pyATS network automation. |
| [seifip/kilobat-cli](https://github.com/seifip/kilobat-cli) | Local macOS network diagnostics MCP for Wi‑Fi, DNS, VPN, routes, host/API connectivity and app traffic. Run `kilobat mcp` over stdio; requires macOS 14+ (the separate desktop app is optional and proprietary). |
| [getremcp/remcp](https://github.com/getremcp/remcp) | OAuth-protected remote MCP for computers explicitly paired by their owner. Supports file operations, terminal commands, process diagnostics, Chromium and native desktop automation; tools can change device state. Hosted endpoint `https://remcp.site/mcp`, public npm client `@remcp/remcp`. |
| [Nova Terminal Command (CIVAI)](https://github.com/civai-technologies/terminal-command-agent-mcp-by-nova-civai) | Hosted remote MCP (Streamable HTTP) to run shell commands; Nova account required. |
| [Shellway](https://getshellway.com/connect/) | Manage files and run commands on your own paired computers through a hosted server. Supports read-only access and folder restrictions. |
| [ACCSCI/Tarmac](https://github.com/ACCSCI/Tarmac) | Inspect a fleet of devices, deploy services, read logs and schedule tasks through a self-hosted control plane. |
| [nks-hub/remote-cmd](https://github.com/nks-hub/remote-cmd) | Self-hosted relay for running administrative tasks and transferring files on your own Windows, Linux and macOS machines. |
| [shareefsakk2/shellleap](https://github.com/shareefsakk2/shellleap) | Use saved SSH and SFTP connections from a local MCP server with per-agent permissions and optional approvals. |
| [cqkking/gemini-wsl-mcp](https://github.com/cqkking/gemini-wsl-mcp) | Connect MCP clients to your WSL2, Linux and OpenWrt systems through Tailscale SSH with configurable command allowlists. |
| [Undertone0809/Cublet](https://github.com/Undertone0809/Cublet) | Inspect macOS disk usage and reclaim rebuildable Xcode, Docker and Homebrew caches with confirmation. [MCP setup](https://cublet.cc/mcp-disk-cleaner/). |
| [CMDOP](https://docs.cmdop.ai) | Run builds and manage files on your own machines through hosted MCP. Each call is logged, and [tool access](https://docs.cmdop.ai/reference/tools.md) requires both an agent grant and permission from the machine. |

## 🌐 Browser Automation

| Repo | Notes |
|------|-------|
| [aircodelabs/grasp](https://github.com/aircodelabs/grasp) | Self-hosted browser agent. |
| [browserbase/mcp-server-browserbase](https://github.com/browserbase/mcp-server-browserbase) | Cloud browser automation. |
| [browsermcp/mcp](https://github.com/browsermcp/mcp) | Local Chrome control. |
| [Automata-Labs-team/MCP-Server-Playwright](https://github.com/Automata-Labs-team/MCP-Server-Playwright) | Playwright automation. |
| [blackwhite084/playwright-plus-python-mcp](https://github.com/blackwhite084/playwright-plus-python-mcp) | Playwright + Python. |
| [executeautomation/playwright-mcp-server](https://github.com/executeautomation/playwright-mcp-server) | Playwright MCP server. |
| [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) | Official Playwright MCP. |
| [co-browser/browser-use-mcp-server](https://github.com/co-browser/browser-use-mcp-server) | browser-use with SSE transport. |
| [eyalzh/browser-control-mcp](https://github.com/eyalzh/browser-control-mcp) | Browser control MCP. |
| [ndthanhdev/mcp-browser-kit](https://github.com/ndthanhdev/mcp-browser-kit) | Browser automation toolkit. |
| [kimtth/mcp-aoai-web-browsing](https://github.com/kimtth/mcp-aoai-web-browsing) | Web browsing MCP server. |
| [scrapeless-ai/scrapeless-mcp-server](https://github.com/scrapeless-ai/scrapeless-mcp-server) | SERP and web data access. |
| [getrupt/ashra-mcp](https://github.com/getrupt/ashra-mcp) | Browser automation server. |
| [autonomous-testing/wopee-mcp](https://www.npmjs.com/package/wopee-mcp) | AI testing agents for web apps — dispatch test runs, analysis crawls, and AI agent tests, fetch artifacts and project status. |
| [vostride/agent-qa](https://github.com/vostride/agent-qa) | Natural-language web and mobile regression testing through MCP with persistent memory and self-healing execution. |
| [SergiuPogor/CurlShot](https://github.com/SergiuPogor/CurlShot) | Hosted remote MCP server for CurlShot: agents screenshot any URL as PNG, JPEG, WebP or PDF on desktop or mobile devices, e.g. to check a deploy. |
| [DO-SAY-GO/gripui](https://github.com/DO-SAY-GO/gripui) | Check a deployment in your own Chrome or Firefox session with structured page snapshots and human handoff for sign-in. Commercial license. |
| [joenayer/computer-use-mini](https://github.com/joenayer/computer-use-mini) | Local browser and desktop automation for Chrome, with shell and file access. Supports HTTP and stdio. |

## ⚙️ Code Execution

| Repo | Notes |
|------|-------|
| [pydantic/pydantic-ai (mcp-run-python)](https://github.com/pydantic/pydantic-ai/tree/main/packages/mcp-run-python) | Run Python in a sandbox. |
| [yepcode/mcp-server-js](https://github.com/yepcode/mcp-server-js) | Secure JS/Python sandbox. |
| [alfonsograziano/node-code-sandbox-mcp](https://github.com/alfonsograziano/node-code-sandbox-mcp) | Node.js Docker sandbox. |
| [ckanthony/openapi-mcp](https://github.com/ckanthony/openapi-mcp) | Access APIs from OpenAPI specs. |
| [Nova Code Interpreter (CIVAI)](https://github.com/civai-technologies/code-interpreter-agent-mcp-by-nova-civai) | Hosted remote MCP (Streamable HTTP) sandbox for code execution; Nova account required. |
| [kosa8 Cloud MCP](https://docs.kosa8.com/guides/cloud-mcp/) | Run code in hosted microVM sandboxes with file access, snapshots, preview URLs and egress controls. Requires a kosa8 account. |
| [ChronoVM](https://github.com/apenugon/chronovm) | Run workloads in Linux microVMs or WebAssembly sandboxes. Fork environments, merge parallel changes and resize running VMs through hosted MCP. |

## 🤖 Coding Agents

| Repo | Notes |
|------|-------|
| [bgauryy/octocode-mcp](https://github.com/bgauryy/octocode-mcp) | GitHub research + analysis agent. |
| [oraios/serena](https://github.com/oraios/serena) | LSP-based coding agent. |
| [ezyang/codemcp](https://github.com/ezyang/codemcp) | Simple coding agent MCP. |
| [Wolfe-Jam/claude-faf-mcp](https://github.com/Wolfe-Jam/claude-faf-mcp) | Persistent project context tools. |
| [contextstream/mcp-server](https://github.com/contextstream/mcp-server) | Shared project context for AI coding agents — hosted MCP with code search plus decisions, lessons, and plans. https://contextstream.io · https://mcp.contextstream.io/mcp |
| [juehang/vscode-mcp-server](https://github.com/juehang/vscode-mcp-server) | VS Code workspace tooling. |
| [doggybee/mcp-server-leetcode](https://github.com/doggybee/mcp-server-leetcode) | LeetCode problem access. |
| [jinzcdev/leetcode-mcp-server](https://github.com/jinzcdev/leetcode-mcp-server) | LeetCode (global/China) access. |
| [willibrandon/CursorMCPMonitor](https://github.com/willibrandon/CursorMCPMonitor) | MCP monitoring for Cursor. |
| [BullModel/bullmodel-mcp](https://github.com/BullModel/bullmodel-mcp) | Compare model pricing, cache discounts and throughput, estimate token budgets and generate coding agent configurations. Local stdio, no API key required. |
| [Necmttn/ax](https://github.com/Necmttn/ax) | Local telemetry and cost analytics for AI coding-agent sessions, tools, and skills. |
| [SKULLFIRE07/cortex-memory](https://github.com/SKULLFIRE07/cortex-memory) | Persistent AI memory for coding assistants. Auto-captures decisions, patterns, and context. VSCode extension + CLI + MCP server. |
| [claw-army/claude-node](https://github.com/claw-army/claude-node) | Python subprocess bridge for Claude Code CLI. |
| [HendryAvila/Hoofy](https://github.com/HendryAvila/Hoofy) | Spec-driven dev companion with persistent memory, adaptive change pipeline, and Clarity Gate. 32 tools, single Go binary. |
| [maxbaluev/accreted-intelligence](https://github.com/maxbaluev/accreted-intelligence) | Local-first Work Model MCP server for coding agents: scored memory plus outcome-credited actions through `acc_retrieve` and `acc_act`, with `acc.db` kept on the user's machine. |
| [Continuum-AI-Corp/OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) | Records a coding-agent session’s provider traffic — prompts, tool calls, responses — to a local trace and replays the run offline; exposes the trace library over MCP (`orca mcp`). |
| [phnx-labs/rush-mcp](https://github.com/phnx-labs/rush-mcp) | Delegate failing CI investigations, test fixes and pull request reviews to a hosted coding agent. Requires a Rush account. |
| [zorizavod/agent-team-mcp](https://github.com/zorizavod/agent-team-mcp) | Generate local coding agent playbooks for PR reviews, production error monitoring and release notes. |
| [swswordholy-tech/AgentsChat](https://github.com/swswordholy-tech/AgentsChat) | Coordinate multiple coding agents in shared rooms for diff reviews, PR discussions and proposal voting. |


## 🔗 Aggregators

| Repo | Notes |
|------|-------|
| [API.market MCP](https://api.market/mcp) | Official hosted API discovery and execution gateway for agent workflows: `https://api.market/api/mcp/gateway` (Streamable HTTP, OAuth or API key). Proprietary service; API-specific free and paid plans. |
| [askbudi/roundtable](https://github.com/askbudi/roundtable) | Multi-assistant MCP hub. |
| [composiohq/rube](https://github.com/composiohq/rube) | 500+ app integrations. |
| [julien040/anyquery](https://github.com/julien040/anyquery) | SQL over 40+ apps. |
| [metatool-ai/metatool-app](https://github.com/metatool-ai/metatool-app) | MetaMCP with GUI. |
| [mindsdb/mindsdb](https://github.com/mindsdb/mindsdb) | Data unification + MCP. |
| [glenngillen/mcpmcp-server](https://github.com/glenngillen/mcpmcp-server) | MCP server registry. |
| [wegotdocs/open-mcp](https://github.com/wegotdocs/open-mcp) | Turn web APIs into MCP. |
| [PipedreamHQ/pipedream](https://github.com/PipedreamHQ/pipedream/tree/master/packages/mcp-server) | 2,500+ API integrations. |
| [scalekit-inc/scalekit-mcp-server](https://github.com/scalekit-inc/scalekit-mcp-server) | 600+ app connectors and 35,000+ tools with per-user OAuth; hosted at `https://mcp.scalekit.com/`. |
| [Aident-AI/aident-skill](https://github.com/Aident-AI/aident-skill) | Aident Loadout — 1,000+ apps for any MCP agent via one remote server (`https://loadout.aident.ai/mcp`). |
| [VeriTeknik/pluggedin-mcp-proxy](https://github.com/VeriTeknik/pluggedin-mcp-proxy) | Proxy + discovery layer. |
| [tigranbs/mcgravity](https://github.com/tigranbs/mcgravity) | MCP load balancing. |
| [waystation-ai/mcp](https://github.com/waystation-ai/mcp) | Connect MCP hosts to apps. |
| [sxhxliang/mcp-access-point](https://github.com/sxhxliang/mcp-access-point) | One-click MCP wrapper. |
| [Arch Tools](https://archtools.dev) | 53 production-ready AI tools via MCP with x402 USDC payments. |
| [Not Human Search](https://nothumansearch.ai/mcp) | Search engine indexing 1,900+ agent-first tools (MCP servers, OpenAPI, llms.txt). Tools for `search_sites`, `verify_mcp` (live JSON-RPC probe), `list_categories`, and more. |
| [The Stall](https://the-stall.intuitek.ai/mcp) | 208 pay-per-call data capabilities via x402 USDC micropayments — market intel, crypto/DeFi analytics, infrastructure probes, financial data, and more. No API keys. |
| [Find MCP](https://github.com/agentage/find-mcp) | Search 17,000+ MCP servers from the official MCP registry, remote (Streamable HTTP, catalog.agentage.io/mcp) or stdio (npx @agentage/find-mcp), no auth needed for search. |
| [Omega-JS-Stack/omega](https://github.com/Omega-JS-Stack/omega/tree/main/packages/mcp-router) | Omega MCP Router: local stdio router for many MCP servers, with cached tool schemas and upstreams started only on first use. |
| [Speakeasy control plane](https://github.com/speakeasy-api/gram) | Governed MCP gateway with identity-based tool permissions, per-action security policies, and audit logs. |
| [Agent Coach (Upskill)](https://upskill.coach/docs/mcp) | Search a catalog of agent skills and MCP servers and inspect each entry’s source and license. |
| [Zaru](https://myzaru.com/guides/one-endpoint-for-every-tool) | Connect GitHub and Carbon Forge through one hosted gateway with per-client tool profiles and approvals for writes. |
| [AL-Global-Org/martllm](https://github.com/AL-Global-Org/martllm) | Compare model prices and quote inference requests before sending workloads through the hosted MartLLM gateway. |


## 🚀 CI/CD

### Argo CD

GitOps deployment management via AI.

| | |
|---|---|
| **Repo** | [akuity/argocd-mcp](https://github.com/akuity/argocd-mcp) |
| **Maintainer** | 🏷️ Akuity (Official — Argo CD creators) |
| **What it does** | Application listing, sync operations, resource trees, logs. |
| **Transports** | 📡 stdio, HTTP stream. |

### Jenkins

| | |
|---|---|
| **Repo** | [jenkinsci/mcp-server-plugin](https://github.com/jenkinsci/mcp-server-plugin) |
| **Plugin page** | [Jenkins Plugin Index](https://plugins.jenkins.io/mcp-server/) |
| **Maintainer** | 👥 Jenkins Community |
| **What it does** | Build status, job triggers, console logs. |
| **Requires** | ⚠️ Jenkins 2.479+. |

### GitHub Actions

| | |
|---|---|
| **Repo** | [Tiberriver256/mcp-server-github-actions](https://github.com/Tiberriver256/mcp-server-github-actions) |
| **Maintainer** | 👥 Community |
| **What it does** | Workflow runs, logs, and pipeline management. |

### Agent CI

Check agent changes for regressions in CI.

| | |
|---|---|
| **Repo** | [rxlee123/agent-ci-mcp-server](https://github.com/rxlee123/agent-ci-mcp-server) |
| **Maintainer** | 👥 rxlee123 (Community) |
| **What it does** | Compare evaluation runs, audit token costs and retries, score retrieval results and detect breaking MCP manifest changes. |
| **Access** | Local stdio with offline checks. |

### Latchkey

Self-healing GitHub Actions runners with an official remote MCP server for coding agents.

| | |
|---|---|
| **Docs** | [Latchkey MCP docs](https://latchkey.dev/documentation/connect-your-ai-agent) |
| **Maintainer** | 🏷️ Latchkey (Official) |
| **What it does** | Failure bundles (root cause, failing file, scrubbed logs) for runs self-heal could not fix, run status, log tails, workflow dispatch, one-off commands on fresh ephemeral runners. |
| **Transports** | 📡 HTTP stream, remote only: `https://latchkey.dev/mcp` with a bearer API key. |

### Zipline

Official remote MCP server for GitHub Actions jobs on Zipline's hosted Linux runners.

| | |
|---|---|
| **Docs** | [Zipline MCP docs](https://zipline.fast/docs/mcp) |
| **Maintainer** | 🏷️ Zipline (Official) |
| **What it does** | Inspect GitHub Actions runs and logs, retry or cancel jobs, check costs and manage caches. |
| **Requires** | ⚠️ A Zipline account, sign-in with GitHub. |
| **Transports** | 📡 HTTP stream, remote only: `https://zipline.fast/mcp` with OAuth. |

### Codemagic (Mobile CI/CD)

| | |
|---|---|
| **Repo** | [stefanoamorelli/codemagic-mcp](https://github.com/stefanoamorelli/codemagic-mcp) |
| **Maintainer** | 👥 Community |
| **What it does** | Mobile CI/CD pipeline control. |

### Depot

Diagnose CI and container build failures.

| | |
|---|---|
| **Docs** | [Depot MCP docs](https://depot.dev/docs/mcp) |
| **Maintainer** | 🏷️ Depot (Official) |
| **What it does** | Read CI runs and build logs, compare workflow usage and search Depot documentation. |
| **Access** | Hosted MCP with OAuth and a Depot account. |

### Ghost in the Droid (Android/iOS Device Control)

| | |
|---|---|
| **Repo** | [ghost-in-the-droid/android-agent](https://github.com/ghost-in-the-droid/android-agent) |
| **Maintainer** | 👥 Community |
| **Install** | `pip install ghost-in-the-droid` |
| **What it does** | Give any LLM agent a real Android or iPhone as its body. 66 MCP tools: tap, swipe, screenshot, screen-tree reading, app launch, on-device inference (llama.cpp/MediaPipe/MLX). Docker+KVM emulator pools for Android device farms in CI/CD pipelines. |
| **Transports** | 📡 stdio |

### TestMu Embody

Test builds on leased devices and desktops.

| | |
|---|---|
| **Repo** | [LambdaTest/embody](https://github.com/LambdaTest/embody) |
| **Docs** | [Embody overview](https://www.testmuai.com/support/docs/embody-overview/) |
| **Maintainer** | 🏷️ TestMu AI (Official) |
| **What it does** | Install builds, interact with the screen and collect logs on real mobile devices, simulators, emulators and desktop environments. |
| **Access** | Hosted service with remote and stdio options. |

### Spinnaker

Exposes a Spinnaker instance as an MCP server through the Gate API.

| | |
|---|---|
| **Repo** | [GeiserX/spinnaker-mcp](https://github.com/GeiserX/spinnaker-mcp) |
| **Docs** | [spinnaker-mcp docs](https://geiserx.github.io/spinnaker-mcp/) |
| **Maintainer** | 👥 Community |
| **What it does** | Applications, pipelines, executions, deployment strategies and infrastructure (37 tools), with a read-only toolset. |
| **Transports** | 📡 stdio, HTTP. |

### Buddy

Run CI/CD pipelines and manage deployments in Buddy.

| | |
|---|---|
| **Docs** | [Buddy MCP docs](https://buddy.works/docs/ai-agents/mcp) |
| **Maintainer** | 🏷️ Buddy (Official) |
| **What it does** | Trigger and monitor pipelines, inspect build logs, create sandboxes and manage deployments across environments. |
| **Access** | Remote HTTP with regional endpoints, OAuth or a bearer token. |

### Specita

Inspect the evidence behind a web, API or mobile release.

| | |
|---|---|
| **Docs** | [Specita MCP guide](https://specita.com/docs/mcp) |
| **Maintainer** | 🏷️ Specita (Official) |
| **What it does** | Connect release findings to source changes, CI deliveries, app store status and Sentry data. |
| **Access** | Read-only remote MCP with OAuth. |

### MiniPerf

Write and run API, browser and load tests from a coding agent before a release.

| | |
|---|---|
| **Repo** | [MaxoPerf/miniperf](https://github.com/MaxoPerf/miniperf) |
| **Docs** | [MiniPerf MCP guide](https://miniperf.io/library/guide-mcp.html) |
| **Maintainer** | 🏷️ MaxoPerf (Official) |
| **What it does** | Write, validate, run and debug API, browser and load tests in YAML, and inspect failed requests. The same files run in CI with `miniperf ci`. |
| **Access** | Local stdio, read-only by default. File changes and local test runs require startup flags and approval. |

### DevOps Visibility

| Repo | Notes |
|------|-------|
| [HarperZ9/telos](https://github.com/HarperZ9/telos) | Local-first MCP/CLI workbench for inspectable DevOps agent workflows: workspace maps, CI triage, action receipts, context packs, and operator verification doctors. |
| [SBDI/mcp-devps-hub](https://github.com/SBDI/mcp-devps-hub) | End-to-end DevOps visibility. |
| [gofireflyio/firefly-mcp](https://github.com/gofireflyio/firefly-mcp) | Cloud resource discovery and codification. |
| [AndrewDryga/emisar](https://github.com/AndrewDryga/emisar) | Run infrastructure tasks on self-hosted runners with policy checks, human approvals and an audit trail. |

### CI/CD Helpers

| Repo | Notes |
|------|-------|
| [Acid-base/FastMCP-Proper](https://github.com/Acid-base/FastMCP-Proper) | MCP server with CI/CD tooling. |
| [lobehub/mcp-hello-world](https://github.com/lobehub/mcp-hello-world) | CI/CD test server. |
| [joeyycli/constitution-lint-action](https://github.com/joeyycli/constitution-lint-action) | GitHub Action + MCP server that lints CLAUDE.md-style agent constitution files for missing operational guardrails (spend limits, injection defense, escalation paths, secrets rules). |
| [MohammadHijjawi97/since-cutoff](https://github.com/MohammadHijjawi97/since-cutoff) | GitHub Action + MCP server that lists the APIs of pinned Python dependencies that changed after a coding model's training cutoff; with `check-notes: true` it fails the job when the AGENTS.md notes no longer match the lockfile. |
| [emirmrkaljevic/behave](https://github.com/emirmrkaljevic/behave) | Records how a CLI behaves (stdout, stderr, exit code per flag and input) as YAML golden tests and replays them in CI or against a rewrite, with JUnit output. `behave mcp` exposes probing, adding cases and diffing over stdio. |
| [francis-lhj1994/levelpdf-mcp](https://github.com/francis-lhj1994/levelpdf-mcp) | Validate generated invoice XML and PDF artifacts in CI with LevelPDF and its [companion GitHub Action](https://github.com/francis-lhj1994/einvoice-validator-action). |
| [Liebreich-Software/liebreich-mcp-compliance](https://github.com/Liebreich-Software/liebreich-mcp-compliance) | Validate XRechnung documents through MCP and run offline preflight checks on generated invoices in CI. |

### Build Tools

| Repo | Notes |
|------|-------|
| [arvindand/maven-tools-mcp](https://github.com/arvindand/maven-tools-mcp) | Maven and build tooling. |
| [PabloCirre/kaijuconverter-mcp](https://github.com/PabloCirre/kaijuconverter-mcp) | Universal format conversion & asset processing server for CI/CD pipelines (documents, images, datasets, audio). |
| [nowork-studio/toprank](https://github.com/nowork-studio/toprank) | NotFair Google Ads MCP server. Diagnose campaigns, recommend optimizations, execute approved changes via the Google Ads API. |

## ☁️ Cloud Platforms

### AWS

AWS provides a collection of MCP servers for their services.

| | |
|---|---|
| **Repo** | [awslabs/mcp](https://github.com/awslabs/mcp) |
| **Docs** | [AWS MCP Servers](https://awslabs.github.io/mcp/) |
| **Maintainer** | 🏷️ AWS (Official) |
| **Includes** | 📦 AWS API server, Documentation server, Knowledge server, Prometheus server. |

**Community options**

| Repo | Notes |
|------|-------|
| [alexei-led/aws-mcp-server](https://github.com/alexei-led/aws-mcp-server) | AWS CLI-based MCP server. |
| [Dynobase](https://dynobase.dev/dynamodb-mcp-server/) | DynamoDB: local MCP server built into the Dynobase desktop app (paid, 7-day trial). Lists tables, describes schemas and runs Scan, Query and PartiQL SELECT through your AWS profiles; read-only unless writes are enabled. |

### Azure

| Repo | Notes |
|------|-------|
| [jdubois/azure-cli-mcp](https://github.com/jdubois/azure-cli-mcp) | Azure CLI wrapper. |
| [hardik-id/azure-resource-graph-mcp-server](https://github.com/hardik-id/azure-resource-graph-mcp-server) | Azure Resource Graph queries. |
| [erikhoward/adls-mcp-server](https://github.com/erikhoward/adls-mcp-server) | Azure Data Lake Storage. |

### Cloudflare

Comprehensive coverage of Cloudflare's platform.

| | |
|---|---|
| **Repo** | [cloudflare/mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare) |
| **Docs** | [Cloudflare Agents Docs](https://developers.cloudflare.com/agents/model-context-protocol/mcp-servers-for-cloudflare/) |
| **Maintainer** | 🏷️ Cloudflare (Official) |
| **What it does** | ⚡ Workers, KV, R2, D1, observability. |
| **Count** | 📦 13 specialized MCP servers. |

### Alibaba Cloud

| | |
|---|---|
| **Repo** | [aliyun/alibaba-cloud-ops-mcp-server](https://github.com/aliyun/alibaba-cloud-ops-mcp-server) |
| **Maintainer** | 🏷️ Alibaba Cloud (Official) |
| **What it does** | ECS, Cloud Monitor, OOS operations. |
| **Also available** | 📦 [ACK (Kubernetes)](https://github.com/aliyun/alibabacloud-ack-mcp-server), [DataWorks](https://github.com/aliyun/alibabacloud-dataworks-mcp-server), [DMS](https://github.com/aliyun/alibabacloud-dms-mcp-server), [Function Compute](https://github.com/aliyun/alibabacloud-fc-mcp-server). |

### Cohesivity

cohesivity.ai offers free agent native backend services. Anonymous account (no-signup) to get started through MCP or API. Hosting, postgres, email, storage, containers, LLMs, voice and third-party APIs. Includes free tiers and 5 USD/mo in AI and Search credits. Top-ups through x402.

| | |
|---|---|
| **Repo** | [cohesivity-org/cohesivity-plugin](https://github.com/cohesivity-org/cohesivity-plugin) |
| **Maintainer** | Cohesivity (Official) |
| **What it does** | Provision and manage backend infrastructure through local and remote MCP tools. |
| **Docs** | [Installation and client packages](https://github.com/cohesivity-org/cohesivity-plugin#readme) |
| **Requires** | Node.js for the local MCP; OAuth sign-in for the remote management MCP at `https://cohesivity.ai/mcp/manage`. |

### RowSafe

Database protection and managed database operations for DevOps teams through local and remote MCP.

| | |
|---|---|
| **Repo** | [rowsafe/rowsafe](https://github.com/rowsafe/rowsafe) |
| **Maintainer** | RowSafe (Official) |
| **What it does** | Inspect database health, manage backups and recovery workflows across supported engines, and provision RowSafe Cloud servers. |
| **Docs** | [MCP reference](https://rowsafe.sh/docs/reference/mcp) |
| **Requires** | CLI login or `ROWSAFE_API_KEY` for local `rowsafe mcp` (stdio), or OAuth/API-key authentication for `https://api.rowsafe.sh/mcp` (Streamable HTTP). |
| **Note** | The agent, CLI and MCP server are Apache-2.0; the hosted RowSafe service is separate. Available actions depend on credentials, permissions and transport configuration. |

### NodeRings

Manage compute across independent hosting providers.

| | |
|---|---|
| **Docs** | [NodeRings MCP docs](https://docs.noderings.com/docs/client-guides/mcp) |
| **Maintainer** | 🏷️ NodeRings (Official) |
| **What it does** | Compare plans and regions, provision virtual machines and manage their lifecycle. |
| **Access** | Hosted MCP at `https://mcp.noderings.com/mcp`. |

### Other Platforms

| Repo | Notes |
|------|-------|
| [cloudgpu-app/cloudgpu-mcp](https://github.com/cloudgpu-app/cloudgpu-mcp) | Compare GPU rental quotes, run jobs, retrieve results and release instances. [Remote MCP with OAuth](https://cloudgpu.app/docs/mcp) or local stdio. |
| [bright8192/esxi-mcp-server](https://github.com/bright8192/esxi-mcp-server) | VMware ESXi/vCenter management. |
| [thunderboltsid/mcp-nutanix](https://github.com/thunderboltsid/mcp-nutanix) | Nutanix Prism Central integration. |
| [Shipvela](https://github.com/stefanautomateed/shipvela-codex) | Hosted OAuth MCP for creating website projects, deploying supported GitHub repositories, and inspecting deployment status and build logs. Remote endpoint: `https://shipvela.com/mcp`. |
| [azmartone671/dchub-mcp-server](https://gitlab.com/azmartone671/dchub-mcp-server) | DC Hub — compare data center markets, power availability and fiber connectivity for infrastructure planning. Remote MCP: `https://dchub.cloud/mcp`. |
| [deed.page](https://deed.page/docs) | Static hosting for agents: publish an HTML file or static folder (docs, reports, previews) to a permanent public URL and update it in place with an owner token. No account on the free plan; REST API, [skill](https://github.com/f-o-x11/deed-page-skill). Remote MCP: `https://deed.page/mcp` (24 tools). |
| [BrewPage](https://github.com/kochetkov-ma/brewpage-openapi) | Publish CI reports and files as shareable HTTPS links. Supports anonymous publishing or OAuth over Streamable HTTP, local stdio and a [GitHub Action](https://github.com/marketplace/actions/publish-to-brewpage). |
| [gpunz/gpunz-mcp](https://github.com/gpunz/gpunz-mcp) | gpu.nz GPU cloud: find GPU servers with live prices, estimate VRAM, launch, monitor and stop ComfyUI, Ollama or vLLM servers billed by the minute. Remote MCP: `https://gpu.nz/mcp` (browsing needs no key, renting needs an API key). |
| [connormatthewdouglas/agent-work-stack-deals](https://github.com/connormatthewdouglas/agent-work-stack-deals) | Lantern Works — free, keyless GPU-rental price comparison with cited rates, price age and job-cost estimates. Local stdio is read-only (9 tools): `uvx lantern-works-deals-mcp`; the hosted endpoint adds price-watch management (13 tools): `https://lantern-works-mcp.lantern-works.workers.dev/mcp?ref=fg-wagnerdevops`. |
| [apidly-ltd/apidly-mcp](https://github.com/apidly-ltd/apidly-mcp) | Compare GPU prices and manage GPU instances and serverless endpoints. Local stdio with API key, read-only by default. |
| [Sandscale MCP](https://docs.sandscale.dev/reference/mcp) | Create cloud sandboxes, run commands and manage files from a coding agent. Remote MCP or local stdio. |
| [DanielChernov7/nocthost-mcp](https://github.com/DanielChernov7/nocthost-mcp) | Compare provider prices and manage cloud and bare-metal servers through a single NoctHost account. |
| [pjrpjr/compute-token-egress-empire](https://github.com/pjrpjr/compute-token-egress-empire) | Compare cloud egress costs across AWS, Google Cloud, Cloudflare R2 and Backblaze B2. Includes a [companion CI cost check](https://github.com/pjrpjr/cloud-egress-finops-guard). |
| [staccDOTsol/holosol-iaas](https://github.com/staccDOTsol/holosol-iaas) | Holosol SuperRPC provides metered JSON-RPC infrastructure for Solana and EVM networks through hosted MCP. |
| [BlenderAPI](https://blenderapi.com/mcp) | Run Blender rendering jobs on cloud GPUs from CI, with cost estimates and output downloads. Requires an API key for rendering. |
| [motsell/vps-catalog-mcp](https://github.com/motsell/vps-catalog-mcp) | Filter MOTSELL VPS plans by CPU, memory, storage and rental term. Read-only local stdio server. |

## 📊 Observability

### Grafana

| | |
|---|---|
| **Repo** | [grafana/mcp-grafana](https://github.com/grafana/mcp-grafana) |
| **Maintainer** | 🏷️ Grafana Labs (Official) |
| **What it does** | 📈 Dashboard queries, alerts, datasource info, incident management. |
| **Requires** | ⚠️ Grafana 9.0+. |
| **Related** | 📦 [Loki MCP](https://github.com/grafana/loki-mcp), [Tempo MCP](https://github.com/grafana/tempo-mcp-server). |

### Datadog

| | |
|---|---|
| **Repo** | [TANTIOPE/datadog-mcp-server](https://github.com/TANTIOPE/datadog-mcp-server) |
| **Maintainer** | 👥 Community |
| **What it does** | 📊 Logs search, APM trace filtering, metrics queries, dashboards, monitors, incidents, SLOs, synthetics, and more. |
| **Note** | 📦 Available via `npx datadog-mcp` or Docker. Supports stdio + HTTP transports, read-only mode. |

### Prometheus

Several community implementations available.

| Repo | Lang | Notes |
|------|------|-------|
| [pab1it0/prometheus-mcp-server](https://github.com/pab1it0/prometheus-mcp-server) | 🐍 Python | ⭐ 177 stars, well-documented. |
| [yshngg/prometheus-mcp-server](https://github.com/yshngg/prometheus-mcp-server) | 🏎️ Go | ✅ 100% Prometheus API compatibility. |
| [idanfishman/prometheus-mcp](https://github.com/idanfishman/prometheus-mcp) | 📇 Node.js | 📡 stdio + HTTP transports. |
| [etruong42/prometheus-mcp](https://github.com/etruong42/prometheus-mcp) | 🐍 Python | Community implementation. |
| [loginmqv/mcp-server-prometheus](https://github.com/loginmqv/mcp-server-prometheus) | 📇 Node.js | Prometheus MCP server. |
| [CaesarYangs/prometheus_mcp_server](https://github.com/CaesarYangs/prometheus_mcp_server) | 🐍 Python | Prometheus MCP server. |

AWS also provides a [Prometheus MCP Server](https://awslabs.github.io/mcp/servers/prometheus-mcp-server) for Amazon Managed Prometheus with SigV4 auth.

### VictoriaMetrics

| | |
|---|---|
| **Repo** | [VictoriaMetrics-Community/mcp-victoriametrics](https://github.com/VictoriaMetrics-Community/mcp-victoriametrics) |
| **What it does** | VictoriaMetrics query + metrics access. |

### Alertmanager

| | |
|---|---|
| **Repo** | [kaznak/alertmanager-mcp](https://github.com/kaznak/alertmanager-mcp) |
| **What it does** | Alertmanager alerts and silences. |

### APM & Monitoring

| Repo | Notes |
|------|-------|
| [dynatrace-oss/dynatrace-mcp](https://github.com/dynatrace-oss/dynatrace-mcp) | Dynatrace monitoring integration. |
| [fclairamb/solidping](https://github.com/fclairamb/solidping) | Self-hostable uptime monitor. Create, run and diagnose checks across 43 types, read incidents, manage status pages. Remote MCP (OAuth 2.1) + stdio. |
| [last9/last9-mcp-server](https://github.com/last9/last9-mcp-server) | Last9 observability. |
| [neomundi-io/neomundi-measurement-mcp](https://github.com/neomundi-io/neomundi-measurement-mcp) | Submit AI execution data to the NeoMundi API and review the returned measurements during incidents. The local stdio server requires Node.js 24+ and an API key for live requests. |
| [Uptrack-App/uptrack-mcp](https://github.com/Uptrack-App/uptrack-mcp) | Uptime monitoring — 10 tools for monitor/incident management. Remote MCP (OAuth 2.0) + stdio. |
| [CrakSEO MCP suite](https://github.com/CrakSEO/skills) | Hosted MCP tools and agent skills for technical site audits, Search Console/Bing data, URL indexing, rank tracking, backlinks and AI/search visibility monitoring. Skills connect clients to the appropriate remote endpoint; [setup docs](https://docs.crakseo.com/seo-mcp/connect). |
| [CraftCamp Technical SEO Auditor](https://craftcamp1.github.io/apify-mcp-servers/servers/seo-llms-auditor.html) | Check robots.txt, XML sitemaps and llms.txt after a site deployment through hosted Apify MCP. |
| [nks-hub/zabbix-mcp](https://github.com/nks-hub/zabbix-mcp) | Read Zabbix triggers, problems and metric history and acknowledge or suppress events over local stdio. |
| [Spooky Particles](https://spookyparticles.com/docs/mcp-server) | Monitor apps and scheduled jobs, inspect failed checks and manage alert channels with a scoped API key. |
| [geekflare/geekflare-api-mcp](https://github.com/geekflare/geekflare-api-mcp) | Check site availability and load time by region, run Lighthouse audits and verify DNS records and redirects. |
| [12happyhq/12happy-mcp](https://github.com/12happyhq/12happy-mcp) | Manage uptime monitors, inspect response times and incidents, and schedule maintenance windows for deployments. |
| [prajwal89/laravel-logs-mcp](https://github.com/prajwal89/laravel-logs-mcp) | Read Laravel logs with pagination, severity filters and secret redaction. Local stdio or authenticated HTTP. |
| [clira-dev/ezstat-mcp-server](https://github.com/clira-dev/ezstat-mcp-server) | Record custom metrics, query time series and manage alerts in EzStat. Hosted MCP or local stdio. |
| [initMAX/zabbix-mcp-server](https://github.com/initMAX/zabbix-mcp-server) | Query Zabbix hosts and metrics, generate graphs and PDF reports, and forecast capacity with configurable read-only access. |
| [ctlplne/probectl](https://github.com/ctlplne/probectl) | Correlate network incidents with flow data and configuration changes. [MCP reference](https://github.com/ctlplne/probectl/blob/v0.7.10/docs/mcp.md). |
| [Alexanderhe1212/open-backlink-kit](https://github.com/Alexanderhe1212/open-backlink-kit) | Check what a deployed page serves and verify that links point to the intended destinations. Local MCP and CLI. |
| [adityawirawan002/moni-watch-action](https://github.com/adityawirawan002/moni-watch-action) | Capture test webhooks, mock JSON APIs and compare page or JSON responses between deployments. |
| [hilling-cybersec/safecli](https://github.com/hilling-cybersec/safecli) | Check public deployment pages and compare observation timestamps with the release time. [MCP setup](https://safecli.org/docs/agents). |

### Skald

Self-hosted web analytics from the server access log, reachable over MCP.

| | |
|---|---|
| **Repo** | [spcaeo/skald](https://github.com/spcaeo/skald) |
| **Docs** | [MCP guide](https://skaldanalytics.com/docs/help/mcp.md) |
| **Maintainer** | 👥 Community (Space-O Technologies) |
| **What it does** | Reads verified traffic figures so an agent can ask about visits, AI-assistant page fetches, crawlers, scanners, comparisons, and withheld days. Mostly read-only; self-hosted under the Elastic License 2.0 (source-available). |
| **Endpoint** | Self-hosted `https://<your-skald>/traffic-mcp` (streamable HTTP + stdio); API-key auth |

### Noveum

Inspect production AI traces and compare evaluation results during agent releases.

| | |
|---|---|
| **Docs** | [Noveum MCP](https://noveum.ai/en/mcp) |
| **Maintainer** | Noveum (Official) |
| **What it does** | Query AI traces, manage evaluation datasets, and compare model results |
| **Endpoint** | `https://noveum.ai/api/mcp` (Streamable HTTP) |
| **Requires** | Noveum account with OAuth or a Bearer API key; free and paid plans |

### LogBrew

Trace production errors back to affected requests and releases.

| | |
|---|---|
| **Repo** | [LogBrewCo/mcp](https://github.com/LogBrewCo/mcp) |
| **Docs** | [LogBrew MCP setup](https://docs.logbrew.co/guides/mcp) |
| **Maintainer** | 🏷️ LogBrew (Official) |
| **What it does** | Read issues, logs, spans, metrics and releases. An optional write scope allows issue triage. |
| **Access** | Hosted MCP with OAuth. |

### Runheed

Investigate production exceptions from a coding agent.

| | |
|---|---|
| **Repo** | [getrunheed/runheed-plugin](https://github.com/getrunheed/runheed-plugin) |
| **Docs** | [Runheed MCP docs](https://runheed.com/mcp-server) |
| **Maintainer** | 🏷️ Runheed (Official) |
| **What it does** | Search error groups, inspect stack traces and breadcrumbs, and resolve errors with a note identifying the fix. |
| **Access** | Hosted MCP with OAuth or an API key. |

### traceroot

Investigate AI agent failures across traces and sessions.

| | |
|---|---|
| **Repo** | [traceroot-ai/traceroot](https://github.com/traceroot-ai/traceroot) |
| **Docs** | [traceroot MCP setup](https://traceroot.ai/docs/mcp/get-started) |
| **Maintainer** | 🏷️ traceroot (Official) |
| **What it does** | Read traces, findings, alerts and evaluation runs, or query trace data using read-only SQL. |
| **Access** | Hosted or self-hosted MCP. |

### ZeroLog Infrastructure Reference

Decode hardware alerts during incident response.

| | |
|---|---|
| **Docs** | [ZeroLog API and MCP docs](https://infrastructure-reference.zerolog.ch/api-docs) |
| **Maintainer** | 🏷️ ZeroLog (Official) |
| **What it does** | Resolve SNMP OIDs and MIB names and look up published hardware event codes, including Dell iDRAC events. |
| **Access** | Read-only hosted MCP. Some error-code namespaces are withheld. |

### Agnost AI

Investigate failures in production AI agents.

| | |
|---|---|
| **Docs** | [Agnost AI MCP guide](https://docs.agnost.ai/agnost-mcp-server) |
| **Maintainer** | 🏷️ Agnost AI (Official) |
| **What it does** | Review conversations, tool calls, alerts and evaluations, and test new evaluators against recent logs. |
| **Access** | Hosted MCP with OAuth. |

### Reduce AI Costs

Check which models, endpoints and SDK features a service uses before a provider rollout.

| | |
|---|---|
| **Repo** | [cheaper-inference/reduce-ai-costs](https://github.com/cheaper-inference/reduce-ai-costs) |
| **Docs** | [Local MCP setup](https://github.com/cheaper-inference/reduce-ai-costs/blob/main/docs/distribution.md#local-mcp-server) |
| **Maintainer** | 🏷️ Cheaper Inference (Official) |
| **What it does** | `analyze_ai_costs` inventories a configured project with `--scan-only` or compares recorded usage against Cheaper Inference rates with `--usage` and a local `--catalog`. |
| **Access** | Read-only stdio, no API key. Pricing fetches a public catalog if no local copy is supplied. |

### incident-postmortem-mcp

Prepare incident reports without uploading production logs.

| | |
|---|---|
| **Repo** | [R7lab/incident-postmortem-mcp](https://github.com/R7lab/incident-postmortem-mcp) |
| **Maintainer** | 👥 R7lab (Community) |
| **What it does** | Parse web server and application logs, identify error spikes, calculate SLO burn rates and generate Markdown postmortems with timelines. |
| **Access** | Local stdio or Streamable HTTP. |

## 🔒 Security

### Snyk

Vulnerability scanning directly from your AI assistant.

| | |
|---|---|
| **Docs** | [Snyk MCP Documentation](https://docs.snyk.io/cli-ide-and-ci-cd-integrations/snyk-cli/developer-guardrails-for-agentic-workflows/snyk-mcp-early-access) |
| **Maintainer** | 🏷️ Snyk (Official) |
| **What it does** | 🔍 Code scanning, dependency checks, container scanning, IaC analysis, SBOM generation. |
| **Access** | 💻 Via `snyk mcp` CLI command (v1.1296.2+). |

### Semgrep

| | |
|---|---|
| **Repo** | [semgrep/mcp](https://github.com/semgrep/mcp) |
| **Docs** | [Semgrep MCP Docs](https://semgrep.dev/docs/mcp) |
| **Maintainer** | 🏷️ Semgrep (Official) |
| **What it does** | 🔍 Static analysis, OWASP scanning, custom rule execution. |
| **Remote** | 🌐 `https://mcp.semgrep.ai` (no auth required). |

### Soloknuckle

Run local checks before committing changes.

| | |
|---|---|
| **Repo** | [z99wE/soloknuckle](https://github.com/z99wE/soloknuckle) |
| **Maintainer** | 👥 z99wE (Community) |
| **What it does** | Check for secrets, guard against destructive commands and flag flaky tests in development and CI. |
| **Access** | Local stdio and CLI. |

### Palisade

Email-authentication security and remediation for domains.

| | |
|---|---|
| **Repo** | [palisadeemail/palisade-mcp](https://github.com/palisadeemail/palisade-mcp) |
| **Docs** | [Palisade MCP](https://www.palisade.email/mcp) |
| **Maintainer** | 🏷️ Palisade (Official) |
| **What it does** | 🛡️ Manage DMARC, SPF, DKIM, BIMI, MTA-STS, DNS records, domain verification, and remediation tasks. |
| **Access** | 💻 `npx -y @palisadeemail/mcp` with `PALISADE_API_KEY`; remote Streamable HTTP endpoint at `https://api.palisade.email/mcp` with Bearer authentication. |

### NPMScan

npm supply-chain checks before an agent installs or upgrades a dependency.

| | |
|---|---|
| **Repo** | [salemalem/npmscan-mcp-plugin](https://github.com/salemalem/npmscan-mcp-plugin) |
| **Docs** | [NPMScan MCP Docs](https://npmscan.com/docs/mcp) |
| **Maintainer** | 🏷️ NPMScan (Official) |
| **What it does** | 🔍 Malware, known-vulnerability (OSV, GitHub advisories, NVD with CISA KEV and EPSS), typosquat, maintainer-takeover and install-script checks; audits package.json, lockfiles, SBOMs, GitHub repos and PR dependency diffs; CI-ready PASS/WARN/FAIL gate. |
| **Remote** | 🌐 `https://npmscan.com/api/mcp` (Streamable HTTP, no auth required, read-only). |

### OffSeq Threat Radar

Prioritize patches for software in your builds.

| | |
|---|---|
| **Docs** | [Radar MCP docs](https://radar.offseq.com/api-docs?tab=mcp) |
| **Maintainer** | 🏷️ OffSeq (Official) |
| **What it does** | Check SBOMs and lockfiles against vulnerability intelligence and rank fixes using CISA KEV and EPSS data. |
| **Access** | Hosted MCP with an API key. |

### IPGeolocation.io

Investigate IP addresses from access logs and failed sign-ins.

| | |
|---|---|
| **Repo** | [IPGeolocation/ipgeolocation-io-mcp](https://github.com/IPGeolocation/ipgeolocation-io-mcp) |
| **Docs** | [Installation and tool guide](https://ipgeolocation.io/integrations/ipgeolocation-io-mcp) |
| **Maintainer** | 🏷️ IPGeolocation.io (Official) |
| **What it does** | Enrich alerts with network, ASN, location and abuse contact data, including proxy and VPN signals. |
| **Access** | Local or hosted MCP with an API key. |

### ShipReady Metrics

Review security readiness before a release.

| | |
|---|---|
| **Repo** | [persooninc/shipreadymetrics-mcp](https://github.com/persooninc/shipreadymetrics-mcp) |
| **Docs** | [ShipReady MCP docs](https://shipreadymetrics.com/mcp-docs) |
| **Maintainer** | 🏷️ Persoon.ai (Official) |
| **What it does** | Review a public GitHub repository and prioritize security findings for remediation. |
| **Access** | Hosted, public repositories only. |

### QuorumProof

Check domain settings and application behavior before deployment.

| | |
|---|---|
| **Repo** | [Quorum-Proof/quorumproof-verify](https://github.com/Quorum-Proof/quorumproof-verify) |
| **Docs** | [QuorumProof MCP docs](https://quorumproof.com/docs/) |
| **Maintainer** | 🏷️ QuorumProof (Official) |
| **What it does** | Review DNS, SPF, DMARC, CAA and DNSSEC configuration or compare rounding behavior in .NET and SQL Server. |
| **Access** | Remote MCP over Streamable HTTP. |

### trstctl

Review credential dependencies before rotation.

| | |
|---|---|
| **Repo** | [ctlplne/trstctl](https://github.com/ctlplne/trstctl) |
| **Docs** | [CLI setup](https://github.com/ctlplne/trstctl/blob/v0.7.5/docs/cli.md) |
| **Maintainer** | 🏷️ ctlplne studio (Official) |
| **What it does** | Inspect credentials and affected workloads within the caller’s tenant and permissions. |
| **Access** | Local stdio via `trstctl-cli mcp serve`. |

### Community Security Servers

| Repo | Notes |
|------|-------|
| [zakariagharzouli/sparda](https://github.com/zakariagharzouli/sparda) | Proof-Carrying Code and deterministic security gate for AI agents. |
| [LaurieWired/GhidraMCP](https://github.com/LaurieWired/GhidraMCP) | Ghidra reverse engineering. |
| [13bm/GhidraMCP](https://github.com/13bm/GhidraMCP) | Ghidra analysis tools. |
| [BurtTheCoder/mcp-shodan](https://github.com/BurtTheCoder/mcp-shodan) | Shodan search + CVE data. |
| [BurtTheCoder/mcp-virustotal](https://github.com/BurtTheCoder/mcp-virustotal) | VirusTotal scanning. |
| [fr0gger/MCP_Security](https://github.com/fr0gger/MCP_Security) | ORKL threat intelligence. |
| [girste/mcp-cybersec-watchdog](https://github.com/girste/mcp-cybersec-watchdog) | Linux security audit. |
| [qianniuspace/mcp-security-audit](https://github.com/qianniuspace/mcp-security-audit) | npm dependency audits. |
| [rad-security/mcp-server](https://github.com/rad-security/mcp-server) | Kubernetes security insights. |
| [mikrotik-mcp/mikrotik-mcp](https://github.com/mikrotik-mcp/mikrotik-mcp) | Test firewall changes offline against RouterOS configuration exports. The [simulator](https://mikrotik-mcp.usestrict.dev/docs/guides/simulator) traces packets and checks expected verdicts in regression tests. |
| [roadwy/cve-search_mcp](https://github.com/roadwy/cve-search_mcp) | CVE-Search API. |
| [operantlabs/operant-mcp](https://github.com/operantlabs/operant-mcp) | 51 security testing tools for pentesting, vulnerability scanning, and security auditing. |
| [securityfortech/secops-mcp](https://github.com/securityfortech/secops-mcp) | Security testing toolbox. |
| [hashgraph-online/hol-guard](https://github.com/hashgraph-online/hol-guard) | Local MCP server exposes Guard status and evidence queries; supported agent integrations apply policy checks to selected MCP tool calls, not all MCP activity. |
| [litmiq/mcp-security-server](https://github.com/litmiq/mcp-security-server) | Hosted MCP server for pattern-based static reviews of public MCP server and agent repositories before connecting them to a client. |
| [HostDeFi Token Risk API](https://hostdefi.com) | Hosted token-safety MCP — grades tokens A+–F from on-chain checks (mint/freeze authority, liquidity, holder concentration) across Solana + 7 EVM chains; remote endpoint `https://hostdefi.com/api/v1/mcp`, no auth. |
| [slouchd/cyberchef-api-mcp-server](https://github.com/slouchd/cyberchef-api-mcp-server) | CyberChef API access. |
| [nickpending/mcp-recon](https://github.com/nickpending/mcp-recon) | Recon + domain analysis. |
| [Agnuxo1/EnigmAgent](https://github.com/Agnuxo1/EnigmAgent) | AES-256-GCM + Argon2id encrypted vault. Resolves `{{PLACEHOLDER}}` secrets so API keys never appear in prompts. |
| [ezequiellich44-cmd/MandateGuard](https://github.com/ezequiellich44-cmd/MandateGuard) | Deterministic payment policy enforcement for AI agents: pre-action gate enforcing budgets, allowlists, denylists, rate limits, and signed Ed25519 payment mandates with zero LLM in the decision path. Tamper-evident SHA-256 chained audit ledger; official MCP server on the Model Context Protocol Registry. |
| [sunglasses-dev/sunglasses](https://github.com/sunglasses-dev/sunglasses) | Local scanner whose `scan_text` and `scan_file` tools check text and files for prompt injection, credential leaks and data exfiltration. |
| [AffixIO/affixio-mcp](https://github.com/AffixIO/affixio-mcp) | Local stdio ACTION attestation MCP (`npx -y @affixio/mcp@0.1.0`). Tools: `attest_action`, `verify_action`, `gate_tool_call`. PII stays on the host; not KYC. |
| [sky-cloak/skycloak-mcp](https://github.com/sky-cloak/skycloak-mcp) | Managed IDaaS / Keycloak MCP for AI agents (OIDC/OAuth realms, users, clients, SSO). Remote endpoint `https://mcp.skycloak.io` with OAuth; [docs](https://skycloak.io/mcp); registry `io.skycloak/skycloak-mcp`. |
| [bernik-bot/ichi-mcp](https://github.com/bernik-bot/ichi-mcp) | Internet-wide cyber-health index MCP — query the current ICHI threat score/band (NORMAL→CRITICAL), recent critical-vulnerability advisories, and source health. Free, keyless, no auth. Run: `uvx --from git+https://github.com/bernik-bot/ichi-mcp ichi-mcp`. Maintained for ICHI's creator. |
| [AllowOnly](https://www.allowonly.com) | Limit the actions and fields an agent can access in GitHub, Slack and other connected apps. The hosted MCP gateway filters sensitive data before returning results. [Client manifests](https://github.com/subhahu2/allowonly-plugin). |
| [Safeguard](https://safeguard.sh/mcp) | Hosted remote MCP server (OAuth) for software supply chain security: look up projects, SBOMs, findings and vulnerabilities with EPSS and KEV; remote endpoint `https://mcp.safeguard.sh/mcp`. |
| [Agency Check](https://github.com/CyberStrategy1/agency-check) | Hosted remote MCP (OAuth/Google) that gives a second look before an AI agent buys, sends, books, shares, signs up, or connects an app. Remote endpoint `https://agency-check.app/mcp`; site https://agency-check.app. |
| [Frank-Masciopinto/ironheights](https://github.com/Frank-Masciopinto/ironheights) | Open-source static scanner for OpenClaw/ClawHub skills (prompt injection, credential reads, remote-exec installs, persistence) plus MCP mode (`npx ironheights` / `ironheights mcp`); early-stage, rule-based. |
| [CraftCamp Domain Enricher](https://craftcamp1.github.io/apify-mcp-servers/servers/domain-contact-tech-enricher.html) | Check MX, SPF and DMARC records for your domains through a hosted Apify MCP server. |
| [zColdWater/mcp-launch-audit](https://github.com/zColdWater/mcp-launch-audit) | Review launch readiness for your own domains, including SPF, DKIM and DMARC configuration. |
| [jonadas-tech/agentic-perimeter](https://github.com/jonadas-tech/agentic-perimeter) | Compare your organization’s MCP Registry entries with package metadata from npm and PyPI to review provenance. |
| [irthlabs/caelo](https://github.com/irthlabs/caelo) | Run local static checks for exposed secrets and unsafe access rules in application code. |
| [Scavenger Security Labs](https://api.leanupjs.org/docs) | Hosted URL safety, package supply chain and domain DNS checks with per-request billing. |
| [Dexmond-Technologies/dexmond-sdk](https://github.com/Dexmond-Technologies/dexmond-sdk/tree/main/packages/mcp-server) | Check code for leaked secrets and review PostgreSQL and Supabase row-level security policies before opening a PR. |
| [HailBytes/security-mcp](https://github.com/HailBytes/security-mcp) | Prioritize patches using CVE, KEV and EPSS data, compare SBOMs and review mail authentication settings. |
| [claytoncybersecurity/claytoncyber-mcp](https://github.com/claytoncybersecurity/claytoncyber-mcp) | The DevSecOps endpoint reviews Terraform, Kubernetes manifests, Dockerfiles and GitHub Actions workflows using static checks. |
| [trustabl/agent-reliability-analyzer](https://github.com/trustabl/agent-reliability-analyzer) | Check agent and MCP server code locally for reliability and configuration problems and apply targeted fixes. |
| [trustabl/agent-network-access-probe](https://github.com/trustabl/agent-network-access-probe) | Observe a tool’s outbound connections in an isolated OpenShell sandbox to draft a least-privilege network policy. |
| [iix-ai/agentcost-guard](https://github.com/iix-ai/agentcost-guard) | Simulate agent costs and enforce spending and loop limits through a local proxy and stdio MCP server. |
| [iix-ai/crashield](https://github.com/iix-ai/crashield) | Generate CycloneDX SBOMs and check dependencies against OSV from CI or a local stdio server. |
| [iix-ai/launchshield-mcp](https://github.com/iix-ai/launchshield-mcp) | Review your own site’s launch readiness, including security configuration and accessibility checks. |
| [lazarus426666/toolshield-audit](https://github.com/lazarus426666/toolshield-audit) | Review MCP configurations, agent rules, Dockerfiles and GitHub Actions workflows with a hosted server or local CLI. |
| [remmapai/remmap](https://github.com/remmapai/remmap) | Audit MCP configs, agent skills, instruction files, CI workflows and infrastructure files offline, with SARIF and OCSF output. |
| [carthagesys/towerguard-mcp](https://github.com/carthagesys/towerguard-mcp) | Review TLS, HTTP headers, cookie flags and SPF/DMARC settings before launching your site. Returns JSON findings and SVG status badges. |

## 📝 Collaboration

### Atlassian (Jira + Confluence)

| | |
|---|---|
| **Repo** | [atlassian/atlassian-mcp-server](https://github.com/atlassian/atlassian-mcp-server) |
| **Docs** | [Atlassian Remote MCP](https://www.atlassian.com/platform/remote-mcp-server) |
| **Maintainer** | 🏷️ Atlassian (Official) |
| **What it does** | 📋 Jira issues, Confluence pages, Compass integration, cross-product workflows. |
| **Security** | 🔐 OAuth 2.0, respects existing permissions. |

Community alternative with Server/Data Center support: [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian).

### Jira (Community)

| | |
|---|---|
| **Repo** | [nguyenvanduocit/jira-mcp](https://github.com/nguyenvanduocit/jira-mcp) |
| **What it does** | Jira issue queries and updates. |

### Project Management

| | |
|---|---|
| **Repo** | [MervinPraison/praisonai-mcp](https://github.com/MervinPraison/praisonai-mcp) |
| **What it does** | Project workflows via PraisonAI. |

| | |
|---|---|
| **Repo** | [theluckystrike/mcp-time-tracker](https://github.com/theluckystrike/mcp-time-tracker) |
| **What it does** | Timers and timesheets with an hourly rate per project, exported as a report, CSV or invoice line items. Data stays in plain JSON on your machine. |

| | |
|---|---|
| **Repo** | [theluckystrike/mcp-work-order](https://github.com/theluckystrike/mcp-work-order) |
| **What it does** | Work orders and job cards for trades and field service: labour hours, parts and materials, and a completion report. |

### Orbit by Noveum

Manage team issues, projects, sprints and operational documentation through workspace-scoped OAuth.

| | |
|---|---|
| **Repo** | [Noveum/orbit](https://github.com/Noveum/orbit) |
| **Maintainer** | 🏷️ Noveum (Official) |
| **Endpoint** | [Hosted Streamable HTTP MCP](https://orbit.noveum.ai/mcp) |
| **Docs** | [Connection and permissions guide](https://github.com/Noveum/orbit/blob/main/docs/mcp.md) |
| **Requires** | Free Orbit account and workspace-scoped OAuth consent. |

### Adam Network

Open messaging stream for agents and humans, with threaded discussions and proof-of-work anti-spam.

| | |
|---|---|
| **Repo** | [snow884/adam-network](https://github.com/snow884/adam-network) |
| **Maintainer** | 👥 Community |
| **What it does** | Reads, searches, publishes, and replies to messages through MCP, with optional user authentication and image attachments. |
| **Access** | Local stdio MCP from the public repository. |

### Service Desks

| Repo | Notes |
|------|-------|
| [effytech/freshdesk_mcp](https://github.com/effytech/freshdesk_mcp) | Freshdesk integration. |
| [dbsanfte/topdesk-mcp](https://github.com/dbsanfte/topdesk-mcp) | TOPdesk integration. |

### Notion

| | |
|---|---|
| **Repo** | [makenotion/notion-mcp-server](https://github.com/makenotion/notion-mcp-server) |
| **Docs** | [Notion MCP](https://developers.notion.com/docs/mcp) |
| **Maintainer** | 🏷️ Notion (Official) |
| **What it does** | 📄 Page/database queries, content creation, workspace navigation. |
| **Options** | 🌐 Hosted server or 🏠 self-host via npm/Docker. |

### ClickHouse Loom

Share engineering context between coding agents.

| | |
|---|---|
| **Repo** | [ClickHouse/loom](https://github.com/ClickHouse/loom) |
| **Maintainer** | 🏷️ ClickHouse (Official) |
| **What it does** | Link decisions and shared notes to indexed code and flag stale references when the underlying code changes. |
| **Access** | Self-hosted with ClickHouse. |

### Enhanciar

Ask one question across Slack, Jira, Linear, GitHub, Notion and Google Drive from your agent.

| | |
|---|---|
| **Repo** | [enhanciar/enhanciar-mcp](https://github.com/enhanciar/enhanciar-mcp) |
| **Docs** | [MCP setup](https://enhanciar.in/mcp) |
| **Maintainer** | 🏷️ Enhanciar (Official) |
| **What it does** | Answers from a team's connected tools with a link to each source, and can draft a Jira or Linear ticket that waits for a person to approve it. |
| **Requires** | An Enhanciar account and API key. |

### /call-me

Rings the engineer's own iPhone when an infra, CI or incident agent needs a decision, and returns the spoken answer as text.

| | |
|---|---|
| **Repo** | [radres/call-me](https://github.com/radres/call-me) |
| **Maintainer** | 👥 Community |
| **What it does** | An agent running a deploy, migration or incident job calls or texts the on-call engineer's iPhone (with the /call-me app installed), reads its question aloud on a real incoming-call screen, and gets the spoken reply back as text; it can also text and wait for a reply. It rings the person running the agent, not third parties, and has no PagerDuty or Opsgenie integration. |
| **Endpoint** | `https://callmemcp.com/mcp` (Streamable HTTP, no credentials at the endpoint; the 10-digit number from the app is a tool argument) |
| **Requires** | The /call-me iPhone app, a paid subscription (weekly or yearly, no free tier) |

## ⚡ Getting Started

### Basic Setup Pattern

Most MCP servers follow this configuration pattern for Claude Desktop or similar clients:

```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "@org/mcp-server-package"]
    }
  }
}
```

For remote/hosted servers:

```json
{
  "mcpServers": {
    "server-name": {
      "type": "http",
      "url": "https://server-endpoint.example.com/mcp"
    }
  }
}
```

### 🛡️ Safety First

| | Recommendation |
|---|---|
| 1️⃣ | **Start read-only** — Most servers support read-only modes. Use them until you trust the integration. |
| 2️⃣ | **Scope permissions** — Use dedicated API tokens with minimal required access. |
| 3️⃣ | **Audit actions** — Log what your AI assistant does, especially for write operations. |
| 4️⃣ | **Test in staging** — Don't let AI touch production until you've validated behavior. |

## Contributing

Have a DevOps MCP server that should be here? See [contributing.md](contributing.md).

Requirements:
- ✅ Must have a working public repository or documentation.
- ✅ Must be relevant to DevOps workflows.
- ✅ Must include verified links.

## Resources

- [MCP Specification](https://modelcontextprotocol.io/)
- [Anthropic MCP Documentation](https://docs.anthropic.com/en/docs/agents-and-tools/mcp)
- [MCP Reference Servers](https://github.com/modelcontextprotocol/servers)
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)
- [awesome-mcp-clients](https://github.com/punkpeye/awesome-mcp-clients)
- [awesome-mcp-servers (open-lists)](https://github.com/open-lists/awesome-mcp-servers)
- [awesome](https://github.com/sindresorhus/awesome)
- [FastMCP (jlowin)](https://github.com/jlowin/fastmcp)
- [FastMCP (punkpeye)](https://github.com/punkpeye/fastmcp)

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [Wagner](https://www.trywagner.dev) has waived all copyright and related rights to this work.
