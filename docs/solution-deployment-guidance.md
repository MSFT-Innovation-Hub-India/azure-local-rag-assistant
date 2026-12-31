# Deploy the PDF assistant to a new Azure Local cluster

This records the successful deployment to **`link-22387-aks`** in
**`link-22387-rg`**. Run the PowerShell examples from the repository root.
For another lab, replace the cluster, context and resource group with the
verified target names. Pass the context explicitly: some older examples and
tools still default to `zines-22325-aks`.

## What differed from the runbook?

The assistant deployment used the existing [runbook](ASSISTANT.md) and repository
tools. No application code, Dockerfiles, or assistant manifests needed changes.
The images were already in an approved external ACR, so we reused their recorded
digests; **we did not build images or create a registry for this deployment**.

The earlier platform bring-up was not just a cluster-name substitution:

| What happened | What changed |
|---|---|
| WinGet reported Helm installed, but PowerShell could not find it. | The existing Helm executable's directory was added to the Windows user PATH. |
| The old Istio chart endpoint returned `403`, so Helm had no cached index. | We changed the local chart repository URL to `https://blob.istio.io/istio-release/charts`. The correction is in [PREREQUISITES.md](PREREQUISITES.md#b4-platform-administrator-only-gateway-api-crds-then-istio). The repository configuration is local to Helm, not a setting on either cluster. |
| `az k8s-extension create` failed with `No module named 'rpds.rpds'`. | Azure CLI's bundled Python 3.14 was loading a native `rpds` extension built for Python 3.13. The targeted local repair supplied the matching Windows x64 Python 3.14 binary from the installed `connectedk8s` extension and preserved the extension versions. Check the installed Python ABI and extension import paths before repairing; don't blindly copy binaries on another workstation. |
| The old model-catalog query returned no rows. | The new operator stored the catalog compressed in `binaryData['catalog.json.gz']`, not `data['catalog.json']`. Only the inspection query needed to change. |
| The 14B model initially had no eligible worker with enough compute. | The lab owner added the `slmnodepool` capacity. The existing model deployment then became Ready without deleting or recreating it. This was a platform prerequisite, not a change made by the assistant installer. |

## 1. Connect and verify the target

In **terminal 1**, use the Azure CLI profile for the **lab**. Check the selected
account first. If you have not already signed in, follow
[the tenant/subscription steps](PREREQUISITES.md#a2-sign-in-to-the-tenant-containing-the-lab).
Leave the proxy running:

```powershell
az account show --query "{subscription:name,cloud:environmentName}" -o table
az connectedk8s proxy --resource-group link-22387-rg --name link-22387-aks
```

In **terminal 2**, verify the platform and both existing model deployments:

```powershell
$context = 'link-22387-aks'
$labGroup = 'link-22387-rg'
$namespace = 'assistant-demo'

kubectl config current-context
kubectl --context $context get nodes -L kubernetes.azure.com/agentpool
kubectl --context $context get gatewayclass istio
az k8s-extension list --cluster-name $context --resource-group $labGroup `
    --cluster-type connectedClusters -o table
kubectl --context $context -n foundry-local-operator get modeldeployments,pods,services
kubectl --context $context get storageclass default
kubectl --context $context -n kube-system get service kube-dns-upstream
kubectl --context $context get namespace $namespace --ignore-not-found
```

The Link cluster already had both extensions in **Succeeded**, the `istio`
GatewayClass accepted, both Qwen models **Running / Ready**, the Azure Local
`default` StorageClass, and `kube-dns-upstream`. `assistant-demo` did not exist.
These checks do not modify the cluster. Stop on any unexpected result.

**If preparing a different, unconfigured cluster:** the platform administrator,
not the assistant installer, must first install the
[Gateway API and Inference Extension CRDs, in that order, then Istio base and istiod](PREREQUISITES.md#b4-platform-administrator-only-gateway-api-crds-then-istio).
The Link setup used Gateway API `v1.4.0`, Inference Extension `v1.5.0`, and
Istio `1.31` with Inference Extension support. Fetching the Helm index is a
local operation; the CRDs must be on the target cluster before installing the
inference-enabled `istiod`. Next install
[certificate management](PREREQUISITES.md#b5-platform-administrator-only-certificate-management-extension),
then the [Foundry Local extension](PREREQUISITES.md#b6-platform-administrator-only-foundry-local-extension),
and [deploy the two Qwen models](PREREQUISITES.md#b8-platform-administrator-only-deploy-the-qwen-cpu-models).
Use the target's names and approved versions/settings in those commands. Skip
resources already installed and healthy. Do not retry cluster-scoped writes,
change other workloads, or work around insufficient capacity.

## 2. Prepare the deployment tools and images

We reused an existing Python 3.12 virtual environment. On a fresh checkout, use
the [isolated environment steps](DEPLOYMENT.md#1-prepare-isolated-application-dependencies).
Do not use Azure CLI's bundled Python.

The prior build had saved the three image digests in ignored
`.local\acr-images.json`. Use the file only if it points to the approved registry
and references the intended release. If you lack that file or need to publish
to another registry, first follow [Rebuild the images](#rebuild-the-images-in-another-tenant-or-subscription).

```powershell
$python = '.\.venv\Scripts\python.exe'
$images = Get-Content .\.local\acr-images.json -Raw -ErrorAction Stop | ConvertFrom-Json
$registry = $images.registry
$acrProfile = (Resolve-Path .\.local\acr-azure -ErrorAction Stop).Path
$acrSubscription = Read-Host 'Subscription ID of the approved registry'
if (-not $acrSubscription) { throw 'A registry subscription is required.' }

$deployArgs = @(
    '--context', $context,
    '--app-image', $images.app_image,
    '--embeddings-image', $images.embeddings_image,
    '--qdrant-image', $images.qdrant_image,
    '--registry-config-stdin',
    '--model-deployment', 'qwen2-5-0-5b-cpu',
    '--model-deployment', 'qwen2-5-14b-cpu'
)
```

`.local\acr-azure` is the separately signed-in **registry** CLI profile, not
the lab profile. For a fresh registry login, use the profile setup below. The
first model argument is the default in the UI.

## 3. Run read-only preflight, then apply

We requested an expiring ACR pull token in the registry profile, restored the
lab profile, and piped credentials to the deployer without printing or saving
them. The all-zero username is the ACR convention for this token. Run this
function definition in terminal 2:

```powershell
function Invoke-AssistantDeploy {
    param([switch]$Apply)

    $previousConfig = $env:AZURE_CONFIG_DIR
    try {
        $env:AZURE_CONFIG_DIR = $acrProfile
        $loginJson = az acr login --name $registry --subscription $acrSubscription `
            --expose-token --only-show-errors -o json
        if ($LASTEXITCODE -ne 0) { throw 'Cannot obtain ACR pull credentials.' }
        $login = $loginJson | ConvertFrom-Json
        if (-not $login.accessToken -or -not $login.loginServer) {
            throw 'Invalid ACR login response.'
        }
    } finally {
        $env:AZURE_CONFIG_DIR = $previousConfig
    }

    $auth = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes(
        "00000000-0000-0000-0000-000000000000:$($login.accessToken)"
    ))
    $dockerJson = @{auths = @{$login.loginServer = @{auth = $auth}}} |
        ConvertTo-Json -Depth 5 -Compress
    $arguments = $deployArgs
    if ($Apply) { $arguments += '--apply' }
    $dockerJson | & $python -B -m tools.deploy_assistant @arguments
    if ($LASTEXITCODE -ne 0) { throw 'Assistant deployment command failed.' }
}

Invoke-AssistantDeploy
```

The first invocation was read-only. It reported about 47,243 MiB and 23.485 CPU
unreserved on the selected `slmnodepool` worker. **Stop if preflight fails**.
After reviewing the target, successful preflight, and lab-owner capacity approval,
run the same command with writes enabled:

```powershell
Invoke-AssistantDeploy -Apply
```

The installer created only owned `assistant-demo` resources and reused the
existing model Services and trust settings. On a **first install**, do not add
`--preserve-placement`. For a token refresh or in-place upgrade of an
**existing** installation, append it to `$deployArgs` before preflight and
apply; keep all model arguments in the same order. The flag refuses changed
CPU/memory requests. The demo token normally expires after about three hours;
running pods don't need it until a new image pull. For production use an
approved pull-only identity and rotation process.

## 4. Verify rollouts and publish the PDFs

```powershell
foreach ($resource in 'deployment/embeddings', 'statefulset/qdrant',
                      'deployment/assistant-web', 'deployment/documents') {
    kubectl --context $context -n $namespace rollout status $resource --timeout=600s
    if ($LASTEXITCODE -ne 0) { throw "Rollout failed: $resource" }
}
kubectl --context $context -n $namespace get pods,pvc -o wide
kubectl --context $context -n foundry-local-operator get modeldeployments
```

Expect all four workloads Ready, both PVCs (`pdf-documents`, `qdrant-data`)
**Bound**, and both model deployments still Ready.

On Link we generated the missing operations PDF and reused the local
manufacturing, retail and approved Contoso PDFs. The first loop below also
generates the missing synthetic manufacturing/retail PDFs on a fresh checkout.
Contoso PDFs are supplied separately; publish that scenario only if you have
the authorized files in `scenarios\contoso-field-service\documents`. Do not
overwrite customized scenario content with a smoke-test release.

```powershell
foreach ($scenario in 'operations', 'manufacturing', 'retail') {
    if (-not (Get-ChildItem ".\scenarios\$scenario\documents" -Filter '*.pdf' -File -Recurse)) {
        & $python -B -m tools.make_demo_pdf --scenario $scenario
        if ($LASTEXITCODE -ne 0) { throw "PDF generation failed: $scenario" }
    }
}

# Omit contoso-field-service if the authorized PDFs are not present.
foreach ($scenario in 'operations', 'manufacturing', 'retail', 'contoso-field-service') {
    $packageJson = & $python -B -m tools.scenario package ".\scenarios\$scenario"
    if ($LASTEXITCODE -ne 0) { throw "Packaging failed: $scenario" }
    $release = $packageJson | ConvertFrom-Json
    & $python -B -m tools.scenario deploy $release.package --context $context --timeout 900
    if ($LASTEXITCODE -ne 0) { throw "Publication failed: $scenario" }
}
```

The packages were indexed serially on Azure Local; they did not go into ACR.
Each of the four indexing Jobs completed. If a Job fails or times out, inspect
it before retrying using [scenario recovery](SCENARIOS.md#updating-and-recovering-a-scenario).

## 5. Open and test the app

Leave terminal 1 running. In terminal 2:

```powershell
kubectl --context $context -n $namespace port-forward svc/assistant-web `
    --address 127.0.0.1 8080:80
```

Open [http://127.0.0.1:8080](http://127.0.0.1:8080). This is a local forwarded
URL, not a public endpoint. Both Qwen models returned the expected answers over
the tunnel for these prompts:

| Scenario | Question | Expected answer |
|---|---|---|
| Operations guide | What is the service recovery code? | mango |
| Manufacturing maintenance | What is the approval code? | cobalt |
| Retail returns | What is the approval code? | amber |

Expand the sources to verify the cited PDF pages. For Contoso goodwill approval
questions, select 14B: it returned a more relevant answer with citations than
0.5B, but its approval limits were not independently checked against the PDFs.
Ctrl+C stops the port-forward, not the assistant.

## Rebuild the images in another tenant or subscription

Use an **existing approved ACR** in the destination tenant/subscription. Its
owner must grant the required remote build, import, repository and pull access;
the destination cluster must be able to pull from it. This does not create an
ACR, modify its networking, or require local Docker. Start from the source
revision you want to deploy.

```powershell
$registry = Read-Host 'Approved ACR name (without .azurecr.io)'
$acrTenant = Read-Host 'Registry tenant ID'
$acrSubscription = Read-Host 'Registry subscription ID'
$repositoryPrefix = Read-Host 'Registry-owner-approved repository prefix'
if (-not ($registry -and $acrTenant -and $acrSubscription -and $repositoryPrefix)) {
    throw 'Registry name, tenant, subscription and repository prefix are required.'
}
$acrProfile = Join-Path (Get-Location) '.local\acr-azure'
New-Item -ItemType Directory -Force $acrProfile | Out-Null
$previousConfig = $env:AZURE_CONFIG_DIR
try {
    $env:AZURE_CONFIG_DIR = $acrProfile
    az login --tenant $acrTenant --output none
    if ($LASTEXITCODE -ne 0) { throw 'Registry sign-in failed.' }
    az acr show --name $registry --subscription $acrSubscription --query loginServer -o tsv
    if ($LASTEXITCODE -ne 0) { throw 'Approved registry is not accessible.' }
} finally {
    $env:AZURE_CONFIG_DIR = $previousConfig
}

.\tools\build_acr.ps1 -Registry $registry -Subscription $acrSubscription `
    -AzureConfigDir $acrProfile -RepositoryPrefix $repositoryPrefix
```

[build_acr.ps1](../tools/build_acr.ps1) runs `az acr build` for two Linux/amd64
targets in the [Dockerfile](../Dockerfile): `app` (React, FastAPI and the PDF
indexer) and `embeddings` (including the local embedding model). It also imports
the pinned upstream Qdrant image into the same ACR. The
[build-context allowlist](../.dockerignore) excludes PDFs and local credentials.
Build-time dependency downloads need permitted outbound access.

On success the script writes new **digest-pinned** references to
`.local\acr-images.json`, replacing the previous local manifest. Return to
[step 2](#2-prepare-the-deployment-tools-and-images) to reload it before
deployment. For another cluster, also verify its model names, StorageClass,
and DNS Service against the [deployer options](ASSISTANT.md#step-5---registry-pull-access-and-guarded-deployment).
The Qwen serving deployments and PDF indexes are **not** contained in the
images; verify the former on the target cluster and publish the latter separately.
Never commit registry credentials, tenant/subscription IDs or local CLI profiles.
