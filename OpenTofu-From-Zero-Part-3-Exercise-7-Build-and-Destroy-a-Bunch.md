# OpenTofu from zero, part 3: Exercise 7, build and destroy a bunch

<!-- BEGIN GENERATED PAGE NAV top: rewritten from docs/wiki/_nav.yaml by scripts/gen_wiki_nav.py; edit the manifest, not this block -->
[Home](Home) > [Track 1: Foundations](Contents#track-1-foundations) > OpenTofu from zero, part 3: exercise 7, build and destroy a bunch

Previous: [OpenTofu from zero, part 2: exercises 3 to 6](OpenTofu-From-Zero-Part-2-Exercises-3-to-6-Plan-Symbols-State-Count-and-Modules) / Next: [OpenTofu from zero, part 4: build, break, defend, checkpoint, claims](OpenTofu-From-Zero-Part-4-Build-Break-Defend-the-Checkpoint-and-Claims)
<!-- END GENERATED PAGE NAV top -->

Part 3 of 4 of [OpenTofu from zero: init, plan, apply, destroy](OpenTofu-From-Zero): Exercise 7, the centerpiece: build and destroy a bunch, and the optional own-account pointer.

## Hands-on: exercise 7 (from the Hands-on section of the original page)

### Exercise 7 (centerpiece): build and destroy a bunch

This is the habit that makes IaC safe to use: build, look, preview the destroy, destroy, **prove** nothing is left. You will do it ten times, then do a run where the inputs change between applies.

**Predict.** After each destroy, how many resources should `tofu state list` show? What will the destroy preview say for a four-resource build? In the changing-input run, which of these three changes will be a `~`: a different `label`, a different `greeting`, a different `release`?

**Do.** Save the script, read it (it is short, and you should read any script before running it), then run it. It makes one fresh folder per cycle under the lab folder, keeps one shared download cache so providers are fetched once, and stops with an error the moment a state is not empty.

```bash
cat > "$HOME/cah-tofu-lab/bunch.sh" <<'SH'
#!/usr/bin/env bash
# Build and destroy a bunch: N full cycles in scratch folders, state counted after each.
set -euo pipefail

LAB="${1:?usage: bunch.sh LAB_DIR [CYCLES]}"
CYCLES="${2:-10}"
export TF_PLUGIN_CACHE_DIR="$LAB/plugin-cache"   # download each provider once, reuse it
export TF_IN_AUTOMATION=1                        # quieter, script-friendly output
mkdir -p "$TF_PLUGIN_CACHE_DIR"

write_config() {
  cat > main.tf <<'HCL'
terraform {
  required_providers {
    local  = { source = "hashicorp/local", version = "~> 2.5" }
    random = { source = "hashicorp/random", version = "~> 3.6" }
  }
}

variable "greeting" {
  type    = string
  default = "hello"
}

variable "label" {
  type    = string
  default = "a"
}

variable "release" {
  type    = number
  default = 1
}

resource "random_pet" "name" {
  length = 2
}

resource "local_file" "note" {
  count    = 2
  filename = "${path.module}/out/note-${count.index}.txt"
  content  = "${var.greeting} from ${random_pet.name.id}\n"
}

resource "terraform_data" "tag" {
  input            = var.label
  triggers_replace = [var.release]
}
HCL
}

# Count what the state file tracks. An empty state prints nothing, so wc gives 0.
count_state() { tofu state list 2>/dev/null | wc -l | tr -d ' '; }

pass=0
for i in $(seq 1 "$CYCLES"); do
  dir="$LAB/cycle-$i"; mkdir -p "$dir"; cd "$dir"; write_config
  tofu init -input=false -no-color > init.log
  tofu apply -auto-approve -input=false -no-color -var "greeting=run-$i" > apply.log
  built=$(count_state)
  # Preview before every destroy: this is the habit. Read it, then destroy.
  preview=$(tofu plan -destroy -input=false -no-color | grep '^Plan:')
  tofu destroy -auto-approve -input=false -no-color > destroy.log
  left=$(count_state)
  echo "cycle $i: built=$built | preview: $preview | left after destroy=$left"
  if [ "$left" -ne 0 ]; then echo "STATE NOT EMPTY in $dir" >&2; exit 1; fi
  pass=$((pass + 1))
done
echo "OK: $pass of $CYCLES cycles ended with an empty state."

# The changing-input run: one change at a time, read each plan, apply, repeat.
dir="$LAB/change-run"; mkdir -p "$dir"; cd "$dir"; write_config
tofu init -input=false -no-color > init.log
tofu apply -auto-approve -input=false -no-color > apply.log
VARS=()    # each change is kept, so each plan differs from the last by exactly one thing
for change in "label=b" "greeting=bye" "release=2"; do
  VARS+=(-var "$change")
  echo "--- change: $change"
  tofu plan -input=false -no-color "${VARS[@]}" | grep -E '^(Plan:|  # )' || true
  tofu apply -auto-approve -input=false -no-color "${VARS[@]}" > /dev/null
done
tofu plan -destroy -input=false -no-color "${VARS[@]}" | grep '^Plan:'
tofu destroy -auto-approve -input=false -no-color "${VARS[@]}" > destroy.log
left=$(count_state)
echo "change-run: state left after destroy=$left"
if [ "$left" -ne 0 ]; then echo "STATE NOT EMPTY in $dir" >&2; exit 1; fi
SH
chmod +x "$HOME/cah-tofu-lab/bunch.sh"
"$HOME/cah-tofu-lab/bunch.sh" "$HOME/cah-tofu-lab/bunch" 10
```

PowerShell (est.), same loop in PowerShell 7. Two steps: save the configuration as a template file, then save and run the script (a here-string cannot contain another one, so the script copies the template).

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\cah-tofu-lab" | Out-Null
@'
terraform {
  required_providers {
    local  = { source = "hashicorp/local", version = "~> 2.5" }
    random = { source = "hashicorp/random", version = "~> 3.6" }
  }
}

variable "greeting" {
  type    = string
  default = "hello"
}

variable "label" {
  type    = string
  default = "a"
}

variable "release" {
  type    = number
  default = 1
}

resource "random_pet" "name" {
  length = 2
}

resource "local_file" "note" {
  count    = 2
  filename = "${path.module}/out/note-${count.index}.txt"
  content  = "${var.greeting} from ${random_pet.name.id}\n"
}

resource "terraform_data" "tag" {
  input            = var.label
  triggers_replace = [var.release]
}

'@ | Set-Content -Path "$HOME\cah-tofu-lab\template.tf" -Encoding utf8NoBOM

@'
# Build and destroy a bunch: N full cycles in scratch folders, state counted after each.
param(
  [Parameter(Mandatory)][string]$Lab,
  [int]$Cycles = 10
)
$ErrorActionPreference = 'Stop'

$env:TF_PLUGIN_CACHE_DIR = Join-Path $Lab 'plugin-cache'   # download each provider once
$env:TF_IN_AUTOMATION = '1'                                # quieter, script-friendly output
New-Item -ItemType Directory -Force -Path $env:TF_PLUGIN_CACHE_DIR | Out-Null
$template = Join-Path (Split-Path $Lab -Parent) 'template.tf'

# Run tofu and stop the script if it exits non-zero (PowerShell does not do this by itself).
function Tofu {
  & tofu @args
  if ($LASTEXITCODE -ne 0) { throw "tofu $($args -join ' ') failed with exit code $LASTEXITCODE" }
}

# Count what the state file tracks. An empty state prints nothing, so the count is 0.
function Count-State { @(& tofu state list 2>$null).Count }

$pass = 0
foreach ($i in 1..$Cycles) {
  $dir = Join-Path $Lab "cycle-$i"
  New-Item -ItemType Directory -Force -Path $dir | Out-Null
  Set-Location $dir
  Copy-Item $template main.tf
  Tofu init -input=false -no-color | Out-File init.log
  Tofu apply -auto-approve -input=false -no-color -var "greeting=run-$i" | Out-File apply.log
  $built = Count-State
  # Preview before every destroy: this is the habit. Read it, then destroy.
  $preview = (Tofu plan -destroy -input=false -no-color | Select-String '^Plan:').Line
  Tofu destroy -auto-approve -input=false -no-color | Out-File destroy.log
  $left = Count-State
  Write-Host "cycle ${i}: built=$built | preview: $preview | left after destroy=$left"
  if ($left -ne 0) { throw "STATE NOT EMPTY in $dir" }
  $pass++
}
Write-Host "OK: $pass of $Cycles cycles ended with an empty state."

# The changing-input run: one change at a time, read each plan, apply, repeat.
$dir = Join-Path $Lab 'change-run'
New-Item -ItemType Directory -Force -Path $dir | Out-Null
Set-Location $dir
Copy-Item $template main.tf
Tofu init -input=false -no-color | Out-File init.log
Tofu apply -auto-approve -input=false -no-color | Out-File apply.log
$vars = @()   # each change is kept, so each plan differs from the last by exactly one thing
foreach ($change in 'label=b', 'greeting=bye', 'release=2') {
  $vars += '-var', $change
  Write-Host "--- change: $change"
  Tofu plan -input=false -no-color @vars | Select-String '^(Plan:|  # )' | ForEach-Object { $_.Line }
  Tofu apply -auto-approve -input=false -no-color @vars | Out-Null
}
Tofu plan -destroy -input=false -no-color @vars | Select-String '^Plan:' | ForEach-Object { $_.Line }
Tofu destroy -auto-approve -input=false -no-color @vars | Out-File destroy.log
$left = Count-State
Write-Host "change-run: state left after destroy=$left"
if ($left -ne 0) { throw "STATE NOT EMPTY in $dir" }
'@ | Set-Content -Path "$HOME\cah-tofu-lab\bunch.ps1" -Encoding utf8NoBOM

& "$HOME\cah-tofu-lab\bunch.ps1" -Lab "$HOME\cah-tofu-lab\bunch" -Cycles 10
```

**Check.** The whole run, including the one-time provider download, took about 30 seconds on 2026-10-22. Output, trimmed to cycles 1, 10 and the end:

```text
cycle 1: built=4 | preview: Plan: 0 to add, 0 to change, 4 to destroy. | left after destroy=0
...
cycle 10: built=4 | preview: Plan: 0 to add, 0 to change, 4 to destroy. | left after destroy=0
OK: 10 of 10 cycles ended with an empty state.
--- change: label=b
  # terraform_data.tag will be updated in-place
Plan: 0 to add, 1 to change, 0 to destroy.
--- change: greeting=bye
  # local_file.note[0] must be replaced
  # local_file.note[1] must be replaced
Plan: 2 to add, 0 to change, 2 to destroy.
--- change: release=2
  # terraform_data.tag must be replaced
Plan: 1 to add, 0 to change, 1 to destroy.
Plan: 0 to add, 0 to change, 4 to destroy.
change-run: state left after destroy=0
```

What each part proves:

- Ten init, apply, destroy cycles, each in its own folder, each ending with the counter at `0` and the script stopping if it were not. "It said `Destroy complete`" is a claim; a count of zero from the state is evidence.
- The preview (`plan -destroy`) matched the build every time: four things built, four to destroy. If a preview ever lists something you did not expect, you stop. That habit is what saves you on a real stack.
- The changing-input run answers Predict: `label` is the `~` (in place), `greeting` is a double replacement, and `release` is a replacement because that is what `triggers_replace` is for.

Look in a cycle folder to see what the script left: `ls "$HOME/cah-tofu-lab/bunch/cycle-1"` (PowerShell: `Get-ChildItem`) shows `apply.log`, `destroy.log`, `init.log`, `main.tf`, the state files and an empty `out`. Open `destroy.log` and find the lines "Destroying..." and "Destruction complete".

What the counter cannot catch: a resource the state has **forgotten** is not in the count, so a destroy can report success while the real thing keeps running. With local files that is harmless; with servers it is a bill. Lesson I2 covers how that happens and how to recover.

**Undo.** The script already destroyed everything it built, and it counted to prove it. Delete its cycle folders:

```bash
cd "$HOME" && rm -rf "$HOME/cah-tofu-lab/bunch"
```

PowerShell (est.): `Set-Location $HOME; Remove-Item -Recurse -Force "$HOME\cah-tofu-lab\bunch"`

The rest of the lab is removed at the end of the next section, [Build it, break it, detect it, defend it](OpenTofu-From-Zero-Part-4-Build-Break-Defend-the-Checkpoint-and-Claims#build-it-break-it-detect-it-defend-it) in part 4. If you want to stop here, run the last command of that section now.

## Optional: your own account

This lesson stops short of a real cloud on purpose, because the first bill is the one you remember. When you are ready, lesson I4, [Build and destroy: a stack per service](Build-and-Destroy-Stack-Per-Service), repeats Exercise 7 against your own account with small, costed resources, one stack per service, and the cost and teardown steps come first on that page. The Spacelift side is lesson I3, [Spacelift from zero](Spacelift-From-Zero). Neither is needed to finish this page, and nothing here uses a Spacelift account.

<!-- BEGIN GENERATED PAGE NAV bottom: rewritten from docs/wiki/_nav.yaml by scripts/gen_wiki_nav.py; edit the manifest, not this block -->
Where you are: [Home](Home) > [Track 1: Foundations](Contents#track-1-foundations) > OpenTofu from zero, part 3: exercise 7, build and destroy a bunch

Previous: [OpenTofu from zero, part 2: exercises 3 to 6](OpenTofu-From-Zero-Part-2-Exercises-3-to-6-Plan-Symbols-State-Count-and-Modules) / Next: [OpenTofu from zero, part 4: build, break, defend, checkpoint, claims](OpenTofu-From-Zero-Part-4-Build-Break-Defend-the-Checkpoint-and-Claims)

In this track: [Track 1: Foundations](Contents#track-1-foundations), 55 pages

- OS and Linux, git and the terminal: [Git from zero](Git-From-Zero) / [The terminal and your first script](Terminal-and-Your-First-Script) / [Linux for enterprise beginners](Linux-for-Enterprise-Beginners) / [First hour on a new system](First-Hour-on-a-New-System-Updates-and-Baseline) / [Patch management and automatic security updates](Patch-Management-and-Automatic-Security-Updates) / [Red and blue, and choosing your lab OS](Red-and-Blue-Yin-and-Yang-and-Your-Lab-OS) / [Virtual machines and hypervisors: desktop to datacenter](Virtual-Machines-Hypervisors-Desktop-and-Datacenter-Options) / [Device firmware security: Intel ME, AMD PSP, MINIX and kernel design](Device-Firmware-Security-Intel-ME-AMD-PSP-MINIX-and-Kernel-Design) / [Virtual machines, containers and cloud service models](Virtual-Machines-Containers-and-Cloud-Service-Models) / [Kubernetes for beginners](Kubernetes-for-Beginners-What-It-Adds-Over-Docker-and-Compose) / [Choosing a container engine: Docker, Podman, Kubernetes, Portainer and Cockpit](Choosing-a-Container-Engine-Docker-Podman-Kubernetes-Portainer-Cockpit) / [Self-hosting AI: Ollama, vLLM and the GPU stack](Self-Hosting-AI-Ollama-FrankenLLM-vLLM-and-the-GPU-Stack-PyTorch-CUDA-ROCm-and-Intel) / [Windows, Active Directory and macOS](Windows-Active-Directory-and-macOS-in-the-Enterprise) / [Cron, systemd timers and init scripts versus systemd](Cron-Systemd-Timers-and-Init-Scripts-vs-Systemd)
- Networking: [How a web request works](How-a-Web-Request-Works) / [DNS, Cloudflare and hosting your own website](DNS-Cloudflare-and-Hosting-Your-Own-Website) / [Subnets, NAT and firewalls by hand](Subnets-NAT-and-Firewalls-By-Hand) / [Behind a CDN: real client IPs and OSI basics](Behind-a-CDN-Real-Client-IPs-and-OSI-Basics) / [IPv6 adoption and handling it safely](IPv6-Adoption-and-Handling-It-Safely)
- Identity and secrets: [APIs and tokens from zero](APIs-and-Tokens-From-Zero) / [Hashing, encryption and keys](Hashing-Encryption-and-Keys) / [Secrets from day one](Secrets-From-Day-One) / [Secrets from day one, part 1: the rules, the tools, the threat model](Secrets-From-Day-One-Part-1-The-Rules-the-Tools-and-the-Threat-Model) / [Secrets from day one, part 2: free lab setup, exercises 1 and 2](Secrets-From-Day-One-Part-2-Free-Lab-Setup-and-Exercises-1-and-2) / [Secrets from day one, part 3: exercises 3 to 5, optional Doppler path](Secrets-From-Day-One-Part-3-Exercises-3-to-5-and-the-Optional-Doppler-Path) / [Secrets from day one, part 4: build, break, defend, checkpoint, claims](Secrets-From-Day-One-Part-4-Build-Break-Defend-the-Checkpoint-and-Claims) / [Password managers and passkeys](Password-Managers-and-Passkeys-What-Each-Protects-and-Where-They-Fail) / [Disk and file encryption: VeraCrypt, TrueCrypt, BitLocker, FileVault, LUKS](Disk-and-File-Encryption-VeraCrypt-TrueCrypt-History-BitLocker-FileVault-and-LUKS) / [Enterprise identity: SSO, SAML and OIDC](Enterprise-Identity-SSO-SAML-OIDC) / [Hardware security keys: YubiKey, Nitrokey, PIV](Hardware-Security-Keys-YubiKey-Nitrokey-Smart-Cards-and-PIV)
- Infrastructure as code: [Data formats: JSON, YAML, HCL](Data-Formats-JSON-YAML-HCL) / [OpenTofu from zero](OpenTofu-From-Zero) / [OpenTofu from zero, part 1: concepts, install, exercises 1 and 2](OpenTofu-From-Zero-Part-1-Concepts-Install-and-Exercises-1-and-2) / [OpenTofu from zero, part 2: exercises 3 to 6](OpenTofu-From-Zero-Part-2-Exercises-3-to-6-Plan-Symbols-State-Count-and-Modules) / **OpenTofu from zero, part 3: exercise 7, build and destroy a bunch** / [OpenTofu from zero, part 4: build, break, defend, checkpoint, claims](OpenTofu-From-Zero-Part-4-Build-Break-Defend-the-Checkpoint-and-Claims) / [OpenTofu plans, state, drift and recovery](Plans-State-Drift-and-Recovery) / [Plans, state, drift and recovery, part 1: reading plans and state](Plans-State-Drift-and-Recovery-Part-1-Reading-Plans-and-State) / [Plans, state, drift and recovery, part 2: state, locking and drift exercises](Plans-State-Drift-and-Recovery-Part-2-State-Locking-and-Drift-Exercises) / [Plans, state, drift and recovery, part 3: moving and losing state](Plans-State-Drift-and-Recovery-Part-3-Moving-and-Losing-State) / [Plans, state, drift and recovery, part 4: the drill and the checkpoint](Plans-State-Drift-and-Recovery-Part-4-The-Drill-and-the-Checkpoint) / [Ansible: configuration management versus provisioning](Ansible-Configuration-Management-Versus-Provisioning) / [Native IaC versus open standards](Native-IaC-vs-Open-Standards-CloudFormation-ARM-Bicep-and-OpenTofu) / [Spacelift from zero](Spacelift-From-Zero) / [Build and destroy: one stack per service](Build-and-Destroy-Stack-Per-Service) / [Build and destroy, part 1: why and how to split, the lab script](Build-and-Destroy-Stack-Per-Service-Part-1-Why-and-How-Stacks-Are-Split-and-the-Lab-Script) / [Build and destroy, part 2: the PowerShell lab and exercises 1 to 4](Build-and-Destroy-Stack-Per-Service-Part-2-The-PowerShell-Lab-and-Exercises-1-to-4) / [Build and destroy, part 3: exercises 5 to 8 and the cloud lab](Build-and-Destroy-Stack-Per-Service-Part-3-Exercises-5-to-8-and-the-Cloud-Lab) / [Build and destroy, part 4: Spacelift, defend, claims register](Build-and-Destroy-Stack-Per-Service-Part-4-Spacelift-Break-Detect-Defend-and-Claims) / [Environments and promotion](Environments-and-Promotion-Dev-Staging-Production)
- Web hosting: [LAMP and LEMP from zero](LAMP-and-LEMP-From-Zero) / [WordPress and PHP security, WAFs and static sites](WordPress-and-PHP-Security-WAF-and-Static-Sites) / [Static against dynamic: Hugo, WordPress and recon](Static-vs-Dynamic-Sites-Hugo-and-WordPress-and-Recon) / [WordPress at scale: CDN, WAF, caching and CI](WordPress-at-Scale-CDN-WAF-and-CI) / [Autoscaling and elasticity](Autoscaling-and-Elasticity-Scale-Out-Targets-Cooldowns-and-Cost-Caps)

Related pages:

- [OpenTofu from zero, part 1: concepts, install, exercises 1 and 2](OpenTofu-From-Zero-Part-1-Concepts-Install-and-Exercises-1-and-2)
- [OpenTofu plans, state, drift and recovery](Plans-State-Drift-and-Recovery)
- [OpenTofu from zero](OpenTofu-From-Zero)
- [Plans, state, drift and recovery, part 1: reading plans and state](Plans-State-Drift-and-Recovery-Part-1-Reading-Plans-and-State)
<!-- END GENERATED PAGE NAV bottom -->
