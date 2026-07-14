# Power Platform Solution CI/CD Template

This is a **template repository** for implementing automated CI/CD pipelines for Power Platform solutions using GitHub Actions and the Power Platform CLI (PAC CLI).

## 📖 Description

Template repository for automating Power Platform solution CI/CD using GitHub Actions. Includes workflows for exporting, building, and deploying Power Apps, Power Automate, and other components across multiple environments.

### Key Features

- **Dual Workflow Options**: Choose between PAC CLI direct installation or Microsoft Power Platform Tools marketplace actions
- **Complete Solution Lifecycle**: Export from development, build artifacts, and deploy to target environments
- **Automated Processes**: Reduce manual errors and streamline solution deployments
- **Branch-Based Development**: Maintain solution source control with Git integration
- **Environment Flexibility**: Deploy to multiple environments (dev, test, production)

### Ideal For

- Organizations implementing ALM for Power Platform
- Teams looking to automate Power Platform deployments
- Developers transitioning to professional DevOps practices
- Projects requiring version control for Power Platform solutions


## 🎯 Overview

This template provides **two different workflow approaches**, each with three stages to manage Power Platform solutions:

### Workflow Types

1. **PAC CLI Workflows** - Direct PAC CLI installation from NuGet
2. **Power Platform Tools Workflows** - Uses Microsoft marketplace actions

### Three Stages (Available in Both Workflow Types)

1. **Stage A: Export** - Export solutions from your dev environment to a branch
2. **Stage B: Build** - Package solutions into deployable artifacts
3. **Stage C: Deploy** - Deploy solutions to target environments

## 📋 Table of Contents

- [Suggested Workflow](#suggested-workflow)
- [Getting Started](#getting-started)
- [Workflow Details](#workflow-details)

## 🔄 Suggested Workflow

```mermaid
graph LR
    A[Dev Environment] -->|Stage A: Export| B[dev Branch]
    B -->|Stage B: Build| C[Artifact]
    C -->|Stage C: Deploy| D[Target Environment]
```

### Simple Three-Step Process

1. **Stage A**: Export solution from source environment to a branch
2. **Stage B**: Build solution artifact from source
3. **Stage C**: Deploy solution artifact to target environment

### Available Workflows

#### PAC CLI Workflows (Direct NuGet Installation)

| Stage | Workflow | File | Purpose |
|-------|----------|------|---------|
| **A** | Export to GitHub | `pac-cli-stage-a-export-to-github.yml` | Export solution from dev environment to branch |
| **B** | Build Solution | `pac-cli-stage-b-build-solution.yml` | Package solution into deployable artifact |
| **C** | Import Solution | `pac-cli-stage-c-import-solution.yml` | Deploy solution to target environment |

#### Power Platform Tools Workflows (Marketplace Actions)

| Stage | Workflow | File | Purpose |
|-------|----------|------|---------|
| **A** | Export to GitHub | `pptools-stage-a-export-to-github.yml` | Export solution from dev environment to branch |
| **B** | Build Solution | `pptools-stage-b-build-solution.yml` | Package solution into deployable artifact |
| **C** | Import Solution | `pptools-stage-c-import-solution.yml` | Deploy solution to target environment |

### Key Differences Between Workflow Types

| Feature | PAC CLI Workflows | Power Platform Tools Workflows |
|---------|-------------------|-------------------------------|
| **Installation Method** | Downloads PAC CLI directly from NuGet | Uses Microsoft marketplace action |
| **Setup Steps** | 3 steps (Checkout, Install, Verify) | 3 steps (Checkout, Install, Add to PATH) |
| **Build Commands** | Direct `pac solution pack` commands | Uses `pack-solution@v1` marketplace action |
| **Recommended For** | Direct control, custom scripting | Simplified marketplace integration |

**Both workflow types provide the same functionality - choose based on your preference!**


## 🛠️ Getting Started

### Prerequisites

1. **GitHub Repository Secrets & Variables**

   Configure these in your repository settings:

   **Secrets** (Settings → Secrets and variables → Actions → Secrets):
   - `CLIENTSECRET` - Service principal client secret

   **Variables** (Settings → Secrets and variables → Actions → Variables):
   - `CLIENTID` - Service principal application (client) ID
   - `TENANTID` - Azure AD tenant ID

2. **Service Principal Setup**
   - Create an App Registration in Azure AD
   - Create client secret
   - Add service principal as System Administrator in Power Platform environments

### Using This Template

1. **Create Repository from Template**
   ```
   Click "Use this template" → "Create a new repository"
   ```

2. **Configure Secrets & Variables**
   - Add the secrets and variables listed above

3. **Choose Your Workflow Type**
   - **PAC CLI Workflows**: Direct control with NuGet installation
   - **PPTools Workflows**: Marketplace actions integration
   - Both provide identical functionality!

4. **Run the Workflows**
   - Go to Actions tab
   - Select your preferred workflow type (PAC CLI or PPTools)
   - Follow the three-stage process: Stage A → Stage B → Stage C

## 📚 Workflow Details

### Stage A: Export to GitHub

**PAC CLI File**: `.github/workflows/pac-cli-stage-a-export-to-github.yml`  
**PPTools File**: `.github/workflows/pptools-stage-a-export-to-github.yml`

**Purpose**: Export your solution from the source environment to a specified branch

**Stages**:
1. Checkout repository
2. Install PAC CLI (via NuGet or marketplace action)
3. Verify/Configure PAC CLI
4. Authenticate to Power Platform
5. Increment solution version in source environment
6. Export solution (managed and unmanaged)
7. Unpack solution to source control
8. Extract environment variables and connection references
9. Create deployment settings file
10. Commit and push to specified branch

**Inputs**:
- Environment URL (your source environment)
- Solution Name
- Branch Name (e.g., 'dev', 'main', 'feature/solution-updates')

**Outputs**:
- Solution files in `solutions/{SolutionName}/`
- Deployment settings JSON file
- Component summary JSON file



### Stage B: Build Solution

**PAC CLI File**: `.github/workflows/pac-cli-stage-b-build-solution.yml`  
**PPTools File**: `.github/workflows/pptools-stage-b-build-solution.yml`

**Purpose**: Package the solution from source into deployable artifact(s)

**Stages**:
1. Checkout repository
2. Install PAC CLI (via NuGet or marketplace action)
3. Verify/Configure PAC CLI
4. Verify solution source files exist
5. Prepare output directory
6. Pack unmanaged solution (if selected)
7. Pack managed solution (if selected)
8. Upload artifacts with build number

**Inputs**:
- Solution Name
- Build Type (Both/Managed Only/Unmanaged Only)

**Outputs**:
- Artifact: `{SolutionName}-solution-{buildNumber}`
- Contains: Managed and/or unmanaged zip files

### Stage C: Import Solution to Environment

**PAC CLI File**: `.github/workflows/pac-cli-stage-c-import-solution.yml`  
**PPTools File**: `.github/workflows/pptools-stage-c-import-solution.yml`

**Purpose**: Deploy the solution artifact to your target environment

**Stages**:
1. Checkout repository
2. Install PAC CLI (via NuGet or marketplace action)
3. Verify/Configure PAC CLI
4. Download specified build artifact
5. Verify artifact contents
6. Authenticate to target environment
7. Import solution to target environment
8. Publish customizations (if selected)

**Inputs**:
- Target Environment URL
- Build Artifact Name (e.g., `SolutionName-solution-123`)
- Build Workflow Run ID (from Stage B workflow run URL)
- Solution File (Managed/Unmanaged)
- Activate Plugins (true/false)
- Publish Workflows (true/false)

**Outputs**:
- Solution deployed to target environment


## 📊 Example Scenario

### Deploying a new canvas app

> **Note**: Choose either PAC CLI or PPTools workflows - both achieve the same result!

**Stage A: Export to branch**
```
1. Developer creates canvas app in Dev environment
2. Run "Export to GitHub" workflow (PAC CLI or PPTools)
   - Branch: dev
   - Solution: MyCanvasApp
   - Environment URL: https://dev.crm.dynamics.com
3. Solution committed to dev branch ✅
```

**Stage B: Build artifact**
```
1. Run "Build Solution" workflow (PAC CLI or PPTools)
   - Solution: MyCanvasApp
   - Type: Both (Managed & Unmanaged)
2. Artifact created: MyCanvasApp-solution-45 ✅
```

**Stage C: Deploy to target environment**
```
1. Run "Import Solution to Environment" workflow (PAC CLI or PPTools)
   Inputs:
     - Target: https://test.crm.dynamics.com
     - Artifact: MyCanvasApp-solution-45
     - Build Run ID: 1234567890
     - Solution File: Managed
     - Activate Plugins: true
     - Publish Workflows: true
2. Solution deployed ✅
```

## 🔐 Security Best Practices

- ✅ Use service principals (not personal accounts)
- ✅ Store secrets in GitHub Secrets (never in code)
- ✅ Use managed solutions for production deployments
- ✅ Limit who can run import workflows

## 🤝 Contributing

This is a template repository. Fork it and customize for your organization's needs!

## 📝 License

This template is provided as-is for use in your Power Platform projects.

## 🆘 Troubleshooting

### Build fails
- Verify solution source files exist in `solutions/{SolutionName}/`
- Check PAC CLI version compatibility

### Import fails
- Verify target environment URL is correct
- Check service principal permissions
- Ensure artifact name matches exactly

### Export not committing
- Verify branch name is correct
- Check repository permissions for GITHUB_TOKEN


**Questions?** Check the workflow logs in the Actions tab for detailed error messages.
