# Local Environment Setup

Install and configure development tools required for building the Joule A2A Agent.

---

## Prerequisites

- **Git CLI** — used to clone the Joule A2A Agent Toolkit. Download from [git-scm.com/install](https://git-scm.com/install/).

  ```bash
  git --version
  # Expected: git version 2.x.x
  ```

---

## Navigate to Your Workspace

Create a new folder as your workspace, then open a Terminal/Command Prompt and navigate to it.

```bash
cd /path/to/your/workspace
```

## 1. Install Node.js 24.x

This is the required runtime for the CAP application and build tools. Download it from [nodejs.org](https://nodejs.org), if it's not installed.

```bash
node --version
# Expected: v24.x.x
```

> [!NOTE]
> If `npm` is not recognized in the VS Code terminal, grant the required permissions to the current user:
>
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```

---

## 2. Install VS Code

This is the primary IDE for development. Download it from [code.visualstudio.com](https://code.visualstudio.com).

---

## 3. Install Claude Code CLI

Claude Code CLI is Anthropic's agentic AI coding partner that runs directly inside your terminal. Run the below command to install.

**On Windows**, run this first in PowerShell to allow npm-installed CLI tools to execute:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then install Claude Code:

```bash
npm install -g @anthropic-ai/claude-code
```

After installation, **close and reopen the terminal or VS Code if you are using integrated terminal**, then verify:

```bash
claude --version
```

---

## 4. Install Cloud Foundry CLI v8

This is required for deploying applications to SAP BTP, Cloud Foundry environment. Download it from [https://github.com/cloudfoundry/cli/releases](https://github.com/cloudfoundry/cli/releases). After installation, **close and reopen the terminal or VS Code if you are using integrated terminal**, then verify:

```bash
cf --version
# Expected: cf version 8.x.x
```

---

## 5. Install MTA Build Tool (mbt)

This builds multi-target application archives.

```bash
npm install -g mbt
mbt --version
# Expected: mbt version 1.x.x
```

---

## 6. Install MultiApps CF CLI Plugin

This is required for deploying `.mtar` archives with `cf deploy`.

```bash
cf install-plugin multiapps
cf plugins
# Verify: multiapps plugin listed (version 3.x.x or later)
```

---

## 7. Install SAP CDS Development Kit

CAP framework command-line tools.

```bash
npm install -g @sap/cds-dk
cds --version
```

---

## 8. Install Joule CLI

This is required for deploying Joule capabilities.

```bash
npm install -g @sap/joule-studio-cli --allow-scripts=keytar
joule --version
```

> [!NOTE]
> The `--allow-scripts=keytar` flag is required. Without it, npm prints a warning and the `keytar` native module (used for credential storage) is not built, which causes silent failures when the CLI tries to access stored credentials.

---

## 9. Clone the Joule A2A Agent Toolkit

The [Joule A2A Agent Toolkit](https://github.com/SAP-samples/joule-a2a-agent-toolkit) provides the Claude Code plugin to build, deploy, and connect AI agents to SAP Joule using the A2A (Agent-to-Agent) protocol on SAP BTP, Cloud Foundry environment.

Clone the toolkit **into your workspace folder** (the same folder you created at the start of this guide):

```bash
git clone https://github.com/SAP-samples/joule-a2a-agent-toolkit.git
```

> [!NOTE]
> After cloning, note the **full absolute path** to the `joule-a2a-agent-toolkit` folder — you will need it when opening the claude code cli.

---
## Checklist

- [ ] Git installed (`git --version`)
- [ ] Node.js 24.x installed (`node --version`)
- [ ] VS Code installed
- [ ] Claude Code CLI installed
- [ ] CF CLI v8 installed (`cf --version`)
- [ ] MBT installed globally (`mbt --version`)
- [ ] MultiApps CF plugin installed (`cf plugins`)
- [ ] CDS DK installed (`cds --version`)
- [ ] Joule CLI installed (`joule --version`)
- [ ] Joule A2A Agent Toolkit cloned (note the full path)

## Conclusion

You have successfully completed the local setup required to develop the Pro Code Agent. Next, proceed to [set up Joule and the SAP Build Work Zone](./Setup-Joule-Workzone.md) in the `HOW-PA Joule Agent nnn` subaccount.
