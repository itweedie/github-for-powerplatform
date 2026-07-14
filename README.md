

# Power Platform Solution CI/CD Template

This is a **template repository** for implementing automated CI/CD pipelines for Power Platform solutions using GitHub Actions and the Power Platform CLI (PAC CLI).

## 🎯 Overview

This template provides three simple workflows to manage Power Platform solutions:

1. **Stage A: Export** - Export solutions from your dev environment to the 'dev' branch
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

1. **Stage A**: Run workflow to export solution to branch 'dev'
2. **Stage B**: Run workflow to build a new artifact
3. **Stage C**: Deploy the new solution using the artifact

| Workflow | File | Purpose |
|----------|------|---------|
| **Stage A: Export to GitHub** | `stage-a-pac-cli-export-to-github.yml` | Export solution from dev environment to 'dev' branch |
| **Stage B: Build Solution** | `stage-b-pac-cli-build-solution.yml` | Package solution into deployable artifact |
| **Stage C: Import Solution** | `stage-c-pac-cli-import-solution.yml` | Deploy solution to target environment |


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

3. **Run the Workflows**
   - Go to Actions tab
   - Follow the suggested workflow: Stage A → Stage B → Stage C

## 📚 Workflow Details

### Stage A: Export to GitHub

**File**: `.github/workflows/stage-a-pac-cli-export-to-github.yml`

**Purpose**: Export your solution from the dev environment to the 'dev' branch

**What it does**:
- Increments solution version in source environment
- Exports both managed and unmanaged solution files
- Unpacks solution to source control files
- Extracts environment variables and connection references
- Creates deployment settings file
- Commits all files to the 'dev' branch

**Inputs**:
- Environment URL (your dev environment)
- Solution Name
- Branch Name (use 'dev')

**Outputs**:
- Solution files in `solutions/{SolutionName}/`
- Deployment settings JSON file
- Component summary JSON file



### Stage B: Build Solution

**File**: `.github/workflows/stage-b-pac-cli-build-solution.yml`

**Purpose**: Package the solution into a deployable artifact

**What it does**:
- Packs solution source files into deployable zip files
- Creates managed and/or unmanaged packages
- Uploads as GitHub artifacts with a build number

**Inputs**:
- Solution Name
- Build Type (Both/Managed Only/Unmanaged Only)

**Outputs**:
- Artifact: `{SolutionName}-solution-{buildNumber}`
- Contains: Managed and/or unmanaged zip files

### Stage C: Import Solution to Environment

**File**: `.github/workflows/stage-c-pac-cli-import-solution.yml`

**Purpose**: Deploy the solution to your target environment

**What it does**:
- Downloads the specified build artifact
- Authenticates to target environment
- Imports the solution
- Activates plugins and publishes workflows (optional)

**Inputs**:
- Target Environment URL
- Build Artifact Name (e.g., `SolutionName-solution-123`)
- Solution File (Managed/Unmanaged)
- Activate Plugins (true/false)
- Publish Workflows (true/false)

**Outputs**:
- Solution deployed to target environment


## 📊 Example Scenario

### Deploying a new canvas app

**Stage A: Export to dev branch**
```
1. Developer creates canvas app in Dev environment
2. Run "Export to GitHub" workflow
   - Branch: dev
   - Solution: MyCanvasApp
3. Solution committed to dev branch ✅
```

**Stage B: Build artifact**
```
1. Run "Build Solution" workflow
   - Solution: MyCanvasApp
   - Type: Both
2. Artifact created: MyCanvasApp-solution-45 ✅
```

**Stage C: Deploy to target environment**
```
1. Run "Import Solution to Environment" workflow
   Inputs:
     - Target: https://test.crm.dynamics.com
     - Artifact: MyCanvasApp-solution-45
     - Solution File: Managed
     - Activate Plugins: true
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