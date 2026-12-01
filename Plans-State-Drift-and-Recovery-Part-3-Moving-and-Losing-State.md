# OpenTofu plans, state, drift and recovery, part 3: Moving and losing state

<!-- BEGIN GENERATED PAGE NAV top: rewritten from docs/wiki/_nav.yaml by scripts/gen_wiki_nav.py; edit the manifest, not this block -->
[Home](Home) > [Track 1: Foundations](Contents#track-1-foundations) > Plans, state, drift and recovery, part 3: moving and losing state

Previous: [Plans, state, drift and recovery, part 2: state, locking and drift exercises](Plans-State-Drift-and-Recovery-Part-2-State-Locking-and-Drift-Exercises) / Next: [Plans, state, drift and recovery, part 4: the drill and the checkpoint](Plans-State-Drift-and-Recovery-Part-4-The-Drill-and-the-Checkpoint)
<!-- END GENERATED PAGE NAV top -->

<!-- BEGIN GENERATED PAGE CONTENTS: rewritten from the page's own headings by scripts/gen_wiki_nav.py; edit the headings, not this block -->
**On this page:**

- [Hands-on: exercises 8 to 10 (from the Hands-on section of the original page)](#hands-on-exercises-8-to-10-from-the-hands-on-section-of-the-original-page)
  - [Exercise 8: rename, and lost state](#exercise-8-rename-and-lost-state)
  - [Exercise 9: import, `state rm` and `removed`](#exercise-9-import-state-rm-and-removed)
  - [Exercise 10: lifecycle seat belts, and `-target`](#exercise-10-lifecycle-seat-belts-and--target)
<!-- END GENERATED PAGE CONTENTS -->

Part 3 of 4 of [OpenTofu plans, state, drift and recovery](Plans-State-Drift-and-Recovery): Exercises 8 to 10.

Previous: [State, locking and drift exercises](Plans-State-Drift-and-Recovery-Part-2-State-Locking-and-Drift-Exercises) / Next: [The drill and the checkpoint](Plans-State-Drift-and-Recovery-Part-4-The-Drill-and-the-Checkpoint)

> Unfamiliar word or acronym? The [Glossary](Glossary) defines it.

> **Status: written from OpenTofu's documentation; every free exercise's Bash commands were run on 2026-10-22, and the PowerShell versions were not.** The behavior claims are cited to [opentofu.org/docs](https://opentofu.org/docs/) in the [claims register](Plans-State-Drift-and-Recovery-Part-4-The-Drill-and-the-Checkpoint#claims-register) at the end of part 4, with the date each page was read. The documentation site showed version 1.13 as current that day; the commands were run with OpenTofu **1.12.6** (the version this repository's CI pins) on Linux, with `hashicorp/local` 2.9.1 and `hashicorp/random` 3.9.1 (the newest releases on [registry.opentofu.org](https://registry.opentofu.org/) that day; the exercises ask for `~> 2.5` and `~> 3.6`). Output shown is trimmed and the generated names and ids will differ on your machine. The PowerShell commands are **est.** (estimates): there was no PowerShell on the machine that ran the exercises, so I wrote them to mirror the Bash ones and did not run them. Nothing on this page is applied to this repository's real stacks, and none of it asks you to run `tofu` against them.

> **Prerequisites.** [OpenTofu from zero: init, plan, apply, destroy](OpenTofu-From-Zero) (installing `tofu`, the init, plan, apply, destroy cycle and what a provider is), or the same ideas from [What is infrastructure as code](What-Is-Infrastructure-as-Code); a terminal ([The terminal and your first script](Terminal-and-Your-First-Script)); and, for the exercises, OpenTofu on your own computer (written for 1.8 or newer, est.; the exercises were run on 1.12.6). `jq` is used in the Bash exercises that read JSON (PowerShell users need nothing extra). About 3 hours for all the free exercises (est.); the reading alone is about 45 minutes (est.).

## Hands-on: exercises 8 to 10 (from the Hands-on section of the original page)

### Exercise 8: rename, and lost state

**Predict.** If you only rename a resource block (same settings, new label), will the plan be a no-op? And if you delete `terraform.tfstate` while the files it describes still exist, what will the next plan say?

**Do.** Start with a name generator and a file that uses it.

```bash
mkdir -p ~/tofu-scratch/plans/rename && cd ~/tofu-scratch/plans/rename
cat > main.tf <<'EOF'
terraform {
  required_providers {
    local  = { source = "hashicorp/local", version = "~> 2.5" }
    random = { source = "hashicorp/random", version = "~> 3.6" }
  }
}

resource "random_pet" "server" {
  length = 2
}

resource "local_file" "greeting" {
  filename             = "${path.module}/out/greeting.txt"
  content              = "server is ${random_pet.server.id}\n"
  file_permission      = "0644"
  directory_permission = "0755"
}
EOF
tofu init
tofu apply -auto-approve
cat out/greeting.txt
```

Now the rename: change `server` to `web` in both places.

```bash
cat > main.tf <<'EOF'
terraform {
  required_providers {
    local  = { source = "hashicorp/local", version = "~> 2.5" }
    random = { source = "hashicorp/random", version = "~> 3.6" }
  }
}

resource "random_pet" "web" {
  length = 2
}

resource "local_file" "greeting" {
  filename             = "${path.module}/out/greeting.txt"
  content              = "server is ${random_pet.web.id}\n"
  file_permission      = "0644"
  directory_permission = "0755"
}
EOF
tofu plan
```

Then the fix: add a `moved` block, plan, and apply.

```bash
cat >> main.tf <<'EOF'

moved {
  from = random_pet.server
  to   = random_pet.web
}
EOF
tofu plan
tofu apply -auto-approve
```

Now lose the state. Keep a copy first (the habit), delete the state, and look at the plan.

```bash
cp terraform.tfstate ../rename-known-good.tfstate
rm -f terraform.tfstate terraform.tfstate.backup
tofu plan
cat out/greeting.txt
```

Recover by putting the copy back:

```bash
cp ../rename-known-good.tfstate terraform.tfstate
tofu plan
```

```powershell
New-Item -ItemType Directory -Force "$HOME\tofu-scratch\plans\rename" | Out-Null
Set-Location "$HOME\tofu-scratch\plans\rename"
@'
terraform {
  required_providers {
    local  = { source = "hashicorp/local", version = "~> 2.5" }
    random = { source = "hashicorp/random", version = "~> 3.6" }
  }
}

resource "random_pet" "server" {
  length = 2
}

resource "local_file" "greeting" {
  filename             = "${path.module}/out/greeting.txt"
  content              = "server is ${random_pet.server.id}\n"
  file_permission      = "0644"
  directory_permission = "0755"
}
'@ | Set-Content -Encoding utf8NoBOM main.tf
tofu init
tofu apply -auto-approve
Get-Content out\greeting.txt

# The rename: server -> web, in both places.
@'
terraform {
  required_providers {
    local  = { source = "hashicorp/local", version = "~> 2.5" }
    random = { source = "hashicorp/random", version = "~> 3.6" }
  }
}

resource "random_pet" "web" {
  length = 2
}

resource "local_file" "greeting" {
  filename             = "${path.module}/out/greeting.txt"
  content              = "server is ${random_pet.web.id}\n"
  file_permission      = "0644"
  directory_permission = "0755"
}
'@ | Set-Content -Encoding utf8NoBOM main.tf
tofu plan

# The fix: a moved block.
@'

moved {
  from = random_pet.server
  to   = random_pet.web
}
'@ | Add-Content -Encoding utf8NoBOM main.tf
tofu plan
tofu apply -auto-approve

# Lose the state, with a copy kept first.
Copy-Item terraform.tfstate ..\rename-known-good.tfstate
Remove-Item terraform.tfstate, terraform.tfstate.backup -ErrorAction SilentlyContinue
tofu plan
Get-Content out\greeting.txt

# Recover.
Copy-Item ..\rename-known-good.tfstate terraform.tfstate
tofu plan
```

**Check.** The rename plan is not a no-op: `random_pet.server will be destroyed (because random_pet.server is not in configuration)`, `random_pet.web will be created`, and `local_file.greeting must be replaced` because the new pet has a different name. `Plan: 2 to add, 0 to change, 2 to destroy.` For a server that would be a destroy and rebuild caused by a tidy-up. With the `moved` block the plan reads `random_pet.server has moved to random_pet.web` and `Plan: 0 to add, 0 to change, 0 to destroy.` After you delete the state the plan says `local_file.greeting will be created` and `random_pet.web will be created`, `Plan: 2 to add`, although both already exist: with the map gone, OpenTofu believes nothing exists, and an apply would write a new pet name over the file. Restoring the copy makes the next plan report no changes again. Importing is not an option here: I tried `tofu import` on both resource types and both answered `Resource Import Not Implemented`; whether a type supports import is up to its provider. The `.backup` file written by an apply is the state from before that apply, so after a single apply it can be missing or one change behind; a copy you took on purpose is better.

**Undo.** `tofu destroy -auto-approve` removes the files; then delete the folder and `rename-known-good.tfstate`.

### Exercise 9: import, `state rm` and `removed`

**Predict.** If you tell OpenTofu to forget a resource with `state rm`, what will the next plan want to do? Which command previews an import before it changes anything?

**Do.** `random_id` is one of the few local resource types that supports import, so it can stand in for a real object you want to adopt. The files are split so you can add and remove pieces by file.

```bash
mkdir -p ~/tofu-scratch/plans/import && cd ~/tofu-scratch/plans/import
cat > main.tf <<'EOF'
terraform {
  required_providers {
    random = { source = "hashicorp/random", version = "~> 3.6" }
  }
}

resource "terraform_data" "anchor" {
  input = "x"
}
EOF
cat > ticket.tf <<'EOF'
resource "random_id" "ticket" {
  byte_length = 4
}
EOF
tofu init
tofu apply -auto-approve
ID=$(tofu state show -no-color random_id.ticket | awk '/b64_url/ {gsub(/"/,"",$3); print $3}')
echo "the object's id is: $ID"
```

The id is what a real adoption needs (for a cloud object, its id from the console or the provider's documentation). Now make OpenTofu forget the object and see what a plan thinks:

```bash
tofu state rm random_id.ticket
ls
tofu plan
```

Now adopt it again with an `import` block:

```bash
cat > import.tf <<EOF
import {
  to = random_id.ticket
  id = "$ID"
}
EOF
cat import.tf
tofu plan
tofu apply -auto-approve
tofu plan -detailed-exitcode; echo "exit=$?"
```

Last, stop managing it without destroying it, using a `removed` block:

```bash
rm import.tf ticket.tf
cat > removed.tf <<'EOF'
removed {
  from = random_id.ticket

  lifecycle {
    destroy = false
  }
}
EOF
tofu plan
tofu apply -auto-approve
tofu state list
```

```powershell
New-Item -ItemType Directory -Force "$HOME\tofu-scratch\plans\import" | Out-Null
Set-Location "$HOME\tofu-scratch\plans\import"
@'
terraform {
  required_providers {
    random = { source = "hashicorp/random", version = "~> 3.6" }
  }
}

resource "terraform_data" "anchor" {
  input = "x"
}
'@ | Set-Content -Encoding utf8NoBOM main.tf
@'
resource "random_id" "ticket" {
  byte_length = 4
}
'@ | Set-Content -Encoding utf8NoBOM ticket.tf
tofu init
tofu apply -auto-approve
$id = (tofu state show -no-color random_id.ticket | Select-String 'b64_url\s+=\s+"([^"]+)"').Matches[0].Groups[1].Value
"the object's id is: $id"
tofu state rm random_id.ticket
Get-ChildItem
tofu plan
@"
import {
  to = random_id.ticket
  id = "$id"
}
"@ | Set-Content -Encoding utf8NoBOM import.tf
tofu plan
tofu apply -auto-approve
tofu plan -detailed-exitcode; "exit=$LASTEXITCODE"
Remove-Item import.tf, ticket.tf
@'
removed {
  from = random_id.ticket

  lifecycle {
    destroy = false
  }
}
'@ | Set-Content -Encoding utf8NoBOM removed.tf
tofu plan
tofu apply -auto-approve
tofu state list
```

**Check.** `state rm` prints `Removed random_id.ticket` and writes a timestamped backup file next to the state (the `ls` shows it). The plan now says `random_id.ticket will be created`: the object still "exists" (random ids exist only as values) but OpenTofu forgot it, so it wants to make another, different one. With the import block the plan says `random_id.ticket will be imported`, shows the attributes, and ends `Plan: 1 to import, 0 to add, 0 to change, 0 to destroy.` After the apply, `Apply complete! Resources: 1 imported` and the next plan exits `0`. With the `removed` block the plan says the resource "will be removed from the OpenTofu state but will not be destroyed", and the apply says `1 forgotten`; `state list` shows only `terraform_data.anchor`. In a real cloud account the forgotten object keeps running and billing, and nothing tracks it any more, so a `removed` block with `destroy = false` is a deliberate hand-off, not a clean-up.

**Undo.** `tofu destroy -auto-approve`, then delete the folder.

### Exercise 10: lifecycle seat belts, and `-target`

**Predict.** What will OpenTofu do with a plan that would destroy a resource marked `prevent_destroy`? And after an apply restricted with `-target`, will a normal plan afterward be a no-op?

**Do.**

```bash
mkdir -p ~/tofu-scratch/plans/life && cd ~/tofu-scratch/plans/life
cat > main.tf <<'EOF'
terraform {
  required_providers {
    local = { source = "hashicorp/local", version = "~> 2.5" }
  }
}

variable "precious_text" {
  type    = string
  default = "do not lose me"
}

variable "release" {
  type    = string
  default = "r1"
}

variable "other_input" {
  type    = string
  default = "unrelated"
}

resource "local_file" "precious" {
  filename             = "${path.module}/out/precious.txt"
  content              = "${var.precious_text}\n"
  file_permission      = "0644"
  directory_permission = "0755"

  lifecycle {
    prevent_destroy = true
  }
}

resource "terraform_data" "svc" {
  triggers_replace = [var.release]

  lifecycle {
    create_before_destroy = true
  }
}

resource "terraform_data" "other" {
  input = var.other_input
}
EOF
tofu init
tofu apply -auto-approve
printf 'precious_text = "changed"\n' > terraform.tfvars
tofu plan; echo "exit=$?"
printf 'release = "r2"\n' > terraform.tfvars
tofu plan
tofu apply -auto-approve
printf 'release = "r3"\nother_input = "edited"\n' > terraform.tfvars
tofu plan -target=terraform_data.other
tofu apply -target=terraform_data.other -auto-approve
tofu plan
```

```powershell
New-Item -ItemType Directory -Force "$HOME\tofu-scratch\plans\life" | Out-Null
Set-Location "$HOME\tofu-scratch\plans\life"
@'
terraform {
  required_providers {
    local = { source = "hashicorp/local", version = "~> 2.5" }
  }
}

variable "precious_text" {
  type    = string
  default = "do not lose me"
}

variable "release" {
  type    = string
  default = "r1"
}

variable "other_input" {
  type    = string
  default = "unrelated"
}

resource "local_file" "precious" {
  filename             = "${path.module}/out/precious.txt"
  content              = "${var.precious_text}\n"
  file_permission      = "0644"
  directory_permission = "0755"

  lifecycle {
    prevent_destroy = true
  }
}

resource "terraform_data" "svc" {
  triggers_replace = [var.release]

  lifecycle {
    create_before_destroy = true
  }
}

resource "terraform_data" "other" {
  input = var.other_input
}
'@ | Set-Content -Encoding utf8NoBOM main.tf
tofu init
tofu apply -auto-approve
'precious_text = "changed"' | Set-Content -Encoding utf8NoBOM terraform.tfvars
tofu plan; "exit=$LASTEXITCODE"
'release = "r2"' | Set-Content -Encoding utf8NoBOM terraform.tfvars
tofu plan
tofu apply -auto-approve
"release = `"r3`"`nother_input = `"edited`"" | Set-Content -Encoding utf8NoBOM terraform.tfvars
tofu plan '-target=terraform_data.other'
tofu apply '-target=terraform_data.other' -auto-approve
tofu plan
```

**Check.** First plan: a replacement is needed for `local_file.precious` (the file's content forces it), and the plan ends with `Error: Resource instance cannot be destroyed`, naming `prevent_destroy`; exit `1`. The error is the guard working. Second plan (`release = "r2"`): the replacement symbol is `+/-` and the legend says `create replacement and then destroy`; the apply log shows `terraform_data.svc: Creating...` and `Creation complete` *before* `terraform_data.svc (deposed object ...): Destroying...`. The old object is called "deposed" while it waits to be removed. Third: with `-target`, OpenTofu prints `Warning: Resource targeting is in effect` and says the options "are not for routine use". After the targeted apply, the plain `tofu plan` is **not** empty: it still wants to replace `terraform_data.svc` (the `r3` change that the targeted apply skipped). That unapplied change was easy to miss, which is the documented risk of routine targeting.

**Undo.** Remove the guard so the folder can be destroyed: edit `main.tf`, delete the `lifecycle { prevent_destroy = true }` block from `local_file.precious`, then `tofu destroy -auto-approve`. (With the guard in place the destroy fails, which is the point of it.) Delete the folder.

<!-- BEGIN GENERATED PAGE NAV bottom: rewritten from docs/wiki/_nav.yaml by scripts/gen_wiki_nav.py; edit the manifest, not this block -->
Where you are: [Home](Home) > [Track 1: Foundations](Contents#track-1-foundations) > Plans, state, drift and recovery, part 3: moving and losing state

Previous: [Plans, state, drift and recovery, part 2: state, locking and drift exercises](Plans-State-Drift-and-Recovery-Part-2-State-Locking-and-Drift-Exercises) / Next: [Plans, state, drift and recovery, part 4: the drill and the checkpoint](Plans-State-Drift-and-Recovery-Part-4-The-Drill-and-the-Checkpoint)

In this track: [Track 1: Foundations](Contents#track-1-foundations), 55 pages

- OS and Linux, git and the terminal: [Git from zero](Git-From-Zero) / [The terminal and your first script](Terminal-and-Your-First-Script) / [Linux for enterprise beginners](Linux-for-Enterprise-Beginners) / [First hour on a new system](First-Hour-on-a-New-System-Updates-and-Baseline) / [Patch management and automatic security updates](Patch-Management-and-Automatic-Security-Updates) / [Red and blue, and choosing your lab OS](Red-and-Blue-Yin-and-Yang-and-Your-Lab-OS) / [Virtual machines and hypervisors: desktop to datacenter](Virtual-Machines-Hypervisors-Desktop-and-Datacenter-Options) / [Device firmware security: Intel ME, AMD PSP, MINIX and kernel design](Device-Firmware-Security-Intel-ME-AMD-PSP-MINIX-and-Kernel-Design) / [Virtual machines, containers and cloud service models](Virtual-Machines-Containers-and-Cloud-Service-Models) / [Kubernetes for beginners](Kubernetes-for-Beginners-What-It-Adds-Over-Docker-and-Compose) / [Choosing a container engine: Docker, Podman, Kubernetes, Portainer and Cockpit](Choosing-a-Container-Engine-Docker-Podman-Kubernetes-Portainer-Cockpit) / [Self-hosting AI: Ollama, vLLM and the GPU stack](Self-Hosting-AI-Ollama-FrankenLLM-vLLM-and-the-GPU-Stack-PyTorch-CUDA-ROCm-and-Intel) / [Windows, Active Directory and macOS](Windows-Active-Directory-and-macOS-in-the-Enterprise) / [Cron, systemd timers and init scripts versus systemd](Cron-Systemd-Timers-and-Init-Scripts-vs-Systemd)
- Networking: [How a web request works](How-a-Web-Request-Works) / [DNS, Cloudflare and hosting your own website](DNS-Cloudflare-and-Hosting-Your-Own-Website) / [Subnets, NAT and firewalls by hand](Subnets-NAT-and-Firewalls-By-Hand) / [Behind a CDN: real client IPs and OSI basics](Behind-a-CDN-Real-Client-IPs-and-OSI-Basics) / [IPv6 adoption and handling it safely](IPv6-Adoption-and-Handling-It-Safely)
- Identity and secrets: [APIs and tokens from zero](APIs-and-Tokens-From-Zero) / [Hashing, encryption and keys](Hashing-Encryption-and-Keys) / [Secrets from day one](Secrets-From-Day-One) / [Secrets from day one, part 1: the rules, the tools, the threat model](Secrets-From-Day-One-Part-1-The-Rules-the-Tools-and-the-Threat-Model) / [Secrets from day one, part 2: free lab setup, exercises 1 and 2](Secrets-From-Day-One-Part-2-Free-Lab-Setup-and-Exercises-1-and-2) / [Secrets from day one, part 3: exercises 3 to 5, optional Doppler path](Secrets-From-Day-One-Part-3-Exercises-3-to-5-and-the-Optional-Doppler-Path) / [Secrets from day one, part 4: build, break, defend, checkpoint, claims](Secrets-From-Day-One-Part-4-Build-Break-Defend-the-Checkpoint-and-Claims) / [Password managers and passkeys](Password-Managers-and-Passkeys-What-Each-Protects-and-Where-They-Fail) / [Disk and file encryption: VeraCrypt, TrueCrypt, BitLocker, FileVault, LUKS](Disk-and-File-Encryption-VeraCrypt-TrueCrypt-History-BitLocker-FileVault-and-LUKS) / [Enterprise identity: SSO, SAML and OIDC](Enterprise-Identity-SSO-SAML-OIDC) / [Hardware security keys: YubiKey, Nitrokey, PIV](Hardware-Security-Keys-YubiKey-Nitrokey-Smart-Cards-and-PIV)
- Infrastructure as code: [Data formats: JSON, YAML, HCL](Data-Formats-JSON-YAML-HCL) / [OpenTofu from zero](OpenTofu-From-Zero) / [OpenTofu from zero, part 1: concepts, install, exercises 1 and 2](OpenTofu-From-Zero-Part-1-Concepts-Install-and-Exercises-1-and-2) / [OpenTofu from zero, part 2: exercises 3 to 6](OpenTofu-From-Zero-Part-2-Exercises-3-to-6-Plan-Symbols-State-Count-and-Modules) / [OpenTofu from zero, part 3: exercise 7, build and destroy a bunch](OpenTofu-From-Zero-Part-3-Exercise-7-Build-and-Destroy-a-Bunch) / [OpenTofu from zero, part 4: build, break, defend, checkpoint, claims](OpenTofu-From-Zero-Part-4-Build-Break-Defend-the-Checkpoint-and-Claims) / [OpenTofu plans, state, drift and recovery](Plans-State-Drift-and-Recovery) / [Plans, state, drift and recovery, part 1: reading plans and state](Plans-State-Drift-and-Recovery-Part-1-Reading-Plans-and-State) / [Plans, state, drift and recovery, part 2: state, locking and drift exercises](Plans-State-Drift-and-Recovery-Part-2-State-Locking-and-Drift-Exercises) / **Plans, state, drift and recovery, part 3: moving and losing state** / [Plans, state, drift and recovery, part 4: the drill and the checkpoint](Plans-State-Drift-and-Recovery-Part-4-The-Drill-and-the-Checkpoint) / [Ansible: configuration management versus provisioning](Ansible-Configuration-Management-Versus-Provisioning) / [Native IaC versus open standards](Native-IaC-vs-Open-Standards-CloudFormation-ARM-Bicep-and-OpenTofu) / [Spacelift from zero](Spacelift-From-Zero) / [Build and destroy: one stack per service](Build-and-Destroy-Stack-Per-Service) / [Build and destroy, part 1: why and how to split, the lab script](Build-and-Destroy-Stack-Per-Service-Part-1-Why-and-How-Stacks-Are-Split-and-the-Lab-Script) / [Build and destroy, part 2: the PowerShell lab and exercises 1 to 4](Build-and-Destroy-Stack-Per-Service-Part-2-The-PowerShell-Lab-and-Exercises-1-to-4) / [Build and destroy, part 3: exercises 5 to 8 and the cloud lab](Build-and-Destroy-Stack-Per-Service-Part-3-Exercises-5-to-8-and-the-Cloud-Lab) / [Build and destroy, part 4: Spacelift, defend, claims register](Build-and-Destroy-Stack-Per-Service-Part-4-Spacelift-Break-Detect-Defend-and-Claims) / [Environments and promotion](Environments-and-Promotion-Dev-Staging-Production)
- Web hosting: [LAMP and LEMP from zero](LAMP-and-LEMP-From-Zero) / [WordPress and PHP security, WAFs and static sites](WordPress-and-PHP-Security-WAF-and-Static-Sites) / [Static against dynamic: Hugo, WordPress and recon](Static-vs-Dynamic-Sites-Hugo-and-WordPress-and-Recon) / [WordPress at scale: CDN, WAF, caching and CI](WordPress-at-Scale-CDN-WAF-and-CI) / [Autoscaling and elasticity](Autoscaling-and-Elasticity-Scale-Out-Targets-Cooldowns-and-Cost-Caps)

Related pages:

- [Plans, state, drift and recovery, part 1: reading plans and state](Plans-State-Drift-and-Recovery-Part-1-Reading-Plans-and-State)
- [Ansible: configuration management versus provisioning](Ansible-Configuration-Management-Versus-Provisioning)
- [OpenTofu plans, state, drift and recovery](Plans-State-Drift-and-Recovery)
- [Native IaC versus open standards](Native-IaC-vs-Open-Standards-CloudFormation-ARM-Bicep-and-OpenTofu)
<!-- END GENERATED PAGE NAV bottom -->
