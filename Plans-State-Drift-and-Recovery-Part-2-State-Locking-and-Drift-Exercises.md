# OpenTofu plans, state, drift and recovery, part 2: State, locking and drift exercises

<!-- BEGIN GENERATED PAGE NAV top: rewritten from docs/wiki/_nav.yaml by scripts/gen_wiki_nav.py; edit the manifest, not this block -->
[Home](Home) > [Track 1: Foundations](Contents#track-1-foundations) > Plans, state, drift and recovery, part 2: state, locking and drift exercises

Previous: [Plans, state, drift and recovery, part 1: reading plans and state](Plans-State-Drift-and-Recovery-Part-1-Reading-Plans-and-State) / Next: [Plans, state, drift and recovery, part 3: moving and losing state](Plans-State-Drift-and-Recovery-Part-3-Moving-and-Losing-State)
<!-- END GENERATED PAGE NAV top -->

<!-- BEGIN GENERATED PAGE CONTENTS: rewritten from the page's own headings by scripts/gen_wiki_nav.py; edit the headings, not this block -->
**On this page:**

- [Hands-on: exercises 3 to 7 (from the Hands-on section of the original page)](#hands-on-exercises-3-to-7-from-the-hands-on-section-of-the-original-page)
  - [Exercise 3: a saved plan, a reviewer script and a stale plan](#exercise-3-a-saved-plan-a-reviewer-script-and-a-stale-plan)
  - [Exercise 4: look at the state, and find the secret in it](#exercise-4-look-at-the-state-and-find-the-secret-in-it)
  - [Exercise 5: locking, from two terminals](#exercise-5-locking-from-two-terminals)
  - [Exercise 6: create drift, see it, then revert and accept](#exercise-6-create-drift-see-it-then-revert-and-accept)
  - [Exercise 7: the index shift](#exercise-7-the-index-shift)
<!-- END GENERATED PAGE CONTENTS -->

Part 2 of 4 of [OpenTofu plans, state, drift and recovery](Plans-State-Drift-and-Recovery): Exercises 3 to 7.

Previous: [Reading plans, state and drift](Plans-State-Drift-and-Recovery-Part-1-Reading-Plans-and-State) / Next: [Moving and losing state](Plans-State-Drift-and-Recovery-Part-3-Moving-and-Losing-State)

> Unfamiliar word or acronym? The [Glossary](Glossary) defines it.

> **Status: written from OpenTofu's documentation; every free exercise's Bash commands were run on 2026-10-22, and the PowerShell versions were not.** The behavior claims are cited to [opentofu.org/docs](https://opentofu.org/docs/) in the [claims register](Plans-State-Drift-and-Recovery-Part-4-The-Drill-and-the-Checkpoint#claims-register) at the end of part 4, with the date each page was read. The documentation site showed version 1.13 as current that day; the commands were run with OpenTofu **1.12.6** (the version this repository's CI pins) on Linux, with `hashicorp/local` 2.9.1 and `hashicorp/random` 3.9.1 (the newest releases on [registry.opentofu.org](https://registry.opentofu.org/) that day; the exercises ask for `~> 2.5` and `~> 3.6`). Output shown is trimmed and the generated names and ids will differ on your machine. The PowerShell commands are **est.** (estimates): there was no PowerShell on the machine that ran the exercises, so I wrote them to mirror the Bash ones and did not run them. Nothing on this page is applied to this repository's real stacks, and none of it asks you to run `tofu` against them.

> **Prerequisites.** [OpenTofu from zero: init, plan, apply, destroy](OpenTofu-From-Zero) (installing `tofu`, the init, plan, apply, destroy cycle and what a provider is), or the same ideas from [What is infrastructure as code](What-Is-Infrastructure-as-Code); a terminal ([The terminal and your first script](Terminal-and-Your-First-Script)); and, for the exercises, OpenTofu on your own computer (written for 1.8 or newer, est.; the exercises were run on 1.12.6). `jq` is used in the Bash exercises that read JSON (PowerShell users need nothing extra). About 3 hours for all the free exercises (est.); the reading alone is about 45 minutes (est.).

## Hands-on: exercises 3 to 7 (from the Hands-on section of the original page)

### Exercise 3: a saved plan, a reviewer script and a stale plan

**Predict.** Will `tofu show -json` list the file's action as one word or two? And what do you expect when you apply a saved plan after something else has changed the state?

**Do.** Part A saves a plan, summarizes it with a script, and applies the file. This time the replacement is intended, so you apply it. Create a variable file so later exercises keep using `pet_length = 3`.

```bash
cd ~/tofu-scratch/plans/read
printf 'pet_length = 3\n' > terraform.tfvars
tofu plan -out=review.tfplan
tofu show -json review.tfplan | jq -r '[.resource_changes[].change.actions] | map(join("+")) | group_by(.) | map("\(.[0])=\(length)") | join(" ")'
tofu show -json review.tfplan | jq -e '[.resource_changes[] | select(.change.actions | index("delete"))] | length == 0' > /dev/null && echo "no deletes" || echo "DELETES: read them before applying"
tofu apply review.tfplan
```

```powershell
Set-Location "$HOME\tofu-scratch\plans\read"
'pet_length = 3' | Set-Content -Encoding utf8NoBOM terraform.tfvars
tofu plan -out=review.tfplan
$plan = tofu show -json review.tfplan | ConvertFrom-Json
$plan.resource_changes | Group-Object { $_.change.actions -join '+' } | ForEach-Object { "$($_.Name)=$($_.Count)" }
$deletes = @($plan.resource_changes | Where-Object { $_.change.actions -contains 'delete' })
if ($deletes.Count -eq 0) { 'no deletes' } else { 'DELETES: read them before applying' }
tofu apply review.tfplan
```

Part B makes a plan stale on purpose.

```bash
printf 'pet_length = 3\nlabel = "v2"\n' > terraform.tfvars
tofu plan -out=old.tfplan > /dev/null
printf 'pet_length = 3\nlabel = "v3"\n' > terraform.tfvars
tofu apply -auto-approve
tofu apply old.tfplan; echo "exit=$?"
```

```powershell
"pet_length = 3`nlabel = `"v2`"" | Set-Content -Encoding utf8NoBOM terraform.tfvars
tofu plan -out=old.tfplan | Out-Null
"pet_length = 3`nlabel = `"v3`"" | Set-Content -Encoding utf8NoBOM terraform.tfvars
tofu apply -auto-approve
tofu apply old.tfplan; "exit=$LASTEXITCODE"
```

**Check.** Part A: the summary prints `delete+create=2 no-op=1` (a replacement is two words in one list, `delete` and `create`, which is why scanning for `delete` finds every case that removes an object; the JSON format page says so). The delete check prints the warning line, you read the plan, and the apply finishes with `2 added, 0 changed, 2 destroyed`. Part B: the last command fails with `Error: Saved plan is stale` and exit `1`. The state changed after the plan was made, and OpenTofu refused to apply it. That refusal is the safe outcome.

**Undo.** `rm review.tfplan old.tfplan` (PowerShell: `Remove-Item review.tfplan, old.tfplan`). Saved plans can hold sensitive values, so do not leave them around.

### Exercise 4: look at the state, and find the secret in it

**Predict.** If a resource makes a password and marks it sensitive, will `tofu state show` print it? Will the file `terraform.tfstate` contain it?

**Do.** A new folder, so the first one stays tidy.

```bash
mkdir -p ~/tofu-scratch/plans/state && cd ~/tofu-scratch/plans/state
cat > main.tf <<'EOF'
terraform {
  required_providers {
    random = { source = "hashicorp/random", version = "~> 3.6" }
  }
}

resource "random_password" "demo" {
  length = 16
}

resource "terraform_data" "note" {
  input = "hello"
}
EOF
tofu init
tofu apply -auto-approve
tofu state list
tofu state show random_password.demo
ls -l terraform.tfstate
jq '.resources[] | select(.type=="random_password") | .instances[0].attributes.result | length' terraform.tfstate
tofu state pull | jq '{version, serial, lineage}'
```

```powershell
New-Item -ItemType Directory -Force "$HOME\tofu-scratch\plans\state" | Out-Null
Set-Location "$HOME\tofu-scratch\plans\state"
@'
terraform {
  required_providers {
    random = { source = "hashicorp/random", version = "~> 3.6" }
  }
}

resource "random_password" "demo" {
  length = 16
}

resource "terraform_data" "note" {
  input = "hello"
}
'@ | Set-Content -Encoding utf8NoBOM main.tf
tofu init
tofu apply -auto-approve
tofu state list
tofu state show random_password.demo
Get-Item terraform.tfstate | Select-Object Name, Length
$s = Get-Content terraform.tfstate -Raw | ConvertFrom-Json
($s.resources | Where-Object type -eq random_password).instances[0].attributes.result.Length
tofu state pull | ConvertFrom-Json | Select-Object version, serial, lineage
```

**Check.** `state list` prints `random_password.demo` and `terraform_data.note`. `state show` prints the attributes with `result = (sensitive value)`. Yet the `jq` line prints `16`: the real 16-character password is in the file, as plain text. (The commands print only its length, so no secret appears on screen or in your history.) `state pull` shows the file's `serial` (a counter that went up with each change I made) and `lineage` (an id for this particular state's history; est. from the field names, I did not test what OpenTofu does when two lineages meet). The takeaway: anyone who can read the state can read the password.

**Undo.** Keep the folder for Exercise 11's lesson on copies, or delete it. The password is random and unused.

### Exercise 5: locking, from two terminals

**Predict.** If one terminal is in the middle of an apply, what happens to a plan started in a second terminal on the same folder?

**Do.** The `local-exec` provisioner below runs a command on your computer and is used here only to make an apply last about 20 seconds; the documentation says provisioners are a last resort for real work ([provisioners](https://opentofu.org/docs/language/resources/provisioners/syntax/), retrieved 2026-10-22). Open **two** terminal windows.

```bash
mkdir -p ~/tofu-scratch/plans/lock && cd ~/tofu-scratch/plans/lock
cat > main.tf <<'EOF'
resource "terraform_data" "slow" {
  provisioner "local-exec" {
    command = "sleep 20"
  }
}
EOF
tofu init
```

In terminal 1, start the slow apply, then switch to terminal 2 within a few seconds:

```bash
tofu apply -auto-approve
```

In terminal 2, in the same folder, while terminal 1 is still working:

```bash
cd ~/tofu-scratch/plans/lock
tofu plan -lock-timeout=2s; echo "exit=$?"
```

```powershell
New-Item -ItemType Directory -Force "$HOME\tofu-scratch\plans\lock" | Out-Null
Set-Location "$HOME\tofu-scratch\plans\lock"
@'
resource "terraform_data" "slow" {
  provisioner "local-exec" {
    interpreter = ["pwsh", "-Command"]
    command     = "Start-Sleep -Seconds 20"
  }
}
'@ | Set-Content -Encoding utf8NoBOM main.tf
tofu init
```

In terminal 1, start the slow apply, then switch to terminal 2 within a few seconds:

```powershell
tofu apply -auto-approve
```

In terminal 2, in the same folder, while terminal 1 is still working:

```powershell
Set-Location "$HOME\tofu-scratch\plans\lock"
tofu plan -lock-timeout=2s; "exit=$LASTEXITCODE"
```

**Check.** Terminal 2 prints `Error: Error acquiring the state lock` and a `Lock Info` block (trimmed; the `Who` field names the user and computer that hold the lock, which is how a team finds the owner):

```text
Error message: resource temporarily unavailable
Lock Info:
  ID:        <a uuid>
  Path:      terraform.tfstate
  Operation: OperationTypeApply
  Who:       <user>@<computer>
  Created:   <time>
```

The exit code is `1`. When terminal 1 finishes, run the plan again in terminal 2; it works. A lock held by a crashed run is what `tofu force-unlock LOCK_ID` is for, and the documentation says to use it only for your own stuck lock (do not practice it on someone else's folder). A local state file lives on one computer, so this protects against a second process there (est.); a shared remote backend that supports locking extends the same protection to other people and machines.

**Undo.** `tofu destroy -auto-approve` in that folder, then delete it.

### Exercise 6: create drift, see it, then revert and accept

**Predict.** If you edit `out/note.txt` by hand, will the next plan stay quiet? What do you expect when you delete the file instead?

**Do.** Back in the first folder (after Exercise 3 its state matches `pet_length = 3` and `label = "v3"`; if you changed the variable file since, set it back to those two values first).

```bash
cd ~/tofu-scratch/plans/read
printf 'pet_length = 3\nlabel = "v3"\n' > terraform.tfvars
tofu plan -detailed-exitcode > /dev/null; echo "baseline exit=$?"
echo "edited by hand" > out/note.txt
tofu plan -detailed-exitcode; echo "exit=$?"
tofu apply -auto-approve
cat out/note.txt
rm out/note.txt
tofu plan -refresh-only
tofu apply -refresh-only -auto-approve
tofu state list
tofu plan
tofu apply -auto-approve
```

```powershell
Set-Location "$HOME\tofu-scratch\plans\read"
"pet_length = 3`nlabel = `"v3`"" | Set-Content -Encoding utf8NoBOM terraform.tfvars
tofu plan -detailed-exitcode | Out-Null; "baseline exit=$LASTEXITCODE"
'edited by hand' | Set-Content out\note.txt
tofu plan -detailed-exitcode; "exit=$LASTEXITCODE"
tofu apply -auto-approve
Get-Content out\note.txt
Remove-Item out\note.txt
tofu plan -refresh-only
tofu apply -refresh-only -auto-approve
tofu state list
tofu plan
tofu apply -auto-approve
```

**Check.** The baseline exit is `0`. After the hand edit the plan exits `2` and wants to create `local_file.note`: for this provider, a file whose content no longer matches what it recorded is treated as gone, so the drift shows up as a create rather than an update (other providers usually show an in-place `~` change; I did not test any other). The apply is the **revert**: `cat` shows `hello <your pet name>` again. Then you delete the file. `plan -refresh-only` reports `local_file.note has been deleted` and says it is a refresh-only plan, so it "will not take any actions to undo these". Applying that **accepts** the fact into the record: `state list` no longer shows `local_file.note`. A normal plan then still wants to create the file, because the code still declares it. That is the point: accepting a drift in the record does not change the code. To truly accept a change you also edit the code; to revert it you apply. The final apply restores the file.

**Undo.** The last apply already restored everything.

### Exercise 7: the index shift

**Predict.** A `count` loop makes three files from a list of names. If you remove the first name, how many files do you expect the plan to touch? One?

**Do.**

```bash
mkdir -p ~/tofu-scratch/plans/count && cd ~/tofu-scratch/plans/count
cat > main.tf <<'EOF'
terraform {
  required_providers {
    local = { source = "hashicorp/local", version = "~> 2.5" }
  }
}

variable "names" {
  type    = list(string)
  default = ["alpha", "bravo", "charlie"]
}

resource "local_file" "item" {
  count                = length(var.names)
  filename             = "${path.module}/out/${var.names[count.index]}.txt"
  content              = "I am ${var.names[count.index]}\n"
  file_permission      = "0644"
  directory_permission = "0755"
}
EOF
tofu init
tofu apply -auto-approve
tofu state list
printf 'names = ["bravo", "charlie"]\n' > terraform.tfvars
tofu plan
```

```powershell
New-Item -ItemType Directory -Force "$HOME\tofu-scratch\plans\count" | Out-Null
Set-Location "$HOME\tofu-scratch\plans\count"
@'
terraform {
  required_providers {
    local = { source = "hashicorp/local", version = "~> 2.5" }
  }
}

variable "names" {
  type    = list(string)
  default = ["alpha", "bravo", "charlie"]
}

resource "local_file" "item" {
  count                = length(var.names)
  filename             = "${path.module}/out/${var.names[count.index]}.txt"
  content              = "I am ${var.names[count.index]}\n"
  file_permission      = "0644"
  directory_permission = "0755"
}
'@ | Set-Content -Encoding utf8NoBOM main.tf
tofu init
tofu apply -auto-approve
tofu state list
'names = ["bravo", "charlie"]' | Set-Content -Encoding utf8NoBOM terraform.tfvars
tofu plan
```

**Check.** You removed one name and the plan says `Plan: 2 to add, 0 to change, 3 to destroy.` Trimmed:

```text
  # local_file.item[0] must be replaced
      ~ filename = "./out/alpha.txt" -> "./out/bravo.txt" # forces replacement
  # local_file.item[1] must be replaced
      ~ filename = "./out/bravo.txt" -> "./out/charlie.txt" # forces replacement
  # local_file.item[2] will be destroyed
  # (because index [2] is out of range for count)
```

Every instance after the removed one shifted down a position, so `bravo` and `charlie`, which you did not touch, are destroyed and rebuilt. With files that is churn; with servers it is an outage. **Do not apply.** Now the recovery. Remove the variable file so the list is back to three, then switch to `for_each` and write `moved` blocks that carry each old index to its stable key:

```bash
rm terraform.tfvars
cat > main.tf <<'EOF'
terraform {
  required_providers {
    local = { source = "hashicorp/local", version = "~> 2.5" }
  }
}

variable "names" {
  type    = list(string)
  default = ["alpha", "bravo", "charlie"]
}

resource "local_file" "item" {
  for_each             = toset(var.names)
  filename             = "${path.module}/out/${each.key}.txt"
  content              = "I am ${each.key}\n"
  file_permission      = "0644"
  directory_permission = "0755"
}

moved {
  from = local_file.item[0]
  to   = local_file.item["alpha"]
}

moved {
  from = local_file.item[1]
  to   = local_file.item["bravo"]
}

moved {
  from = local_file.item[2]
  to   = local_file.item["charlie"]
}
EOF
tofu plan
tofu apply -auto-approve
tofu state list
printf 'names = ["bravo", "charlie"]\n' > terraform.tfvars
tofu plan
```

```powershell
Remove-Item terraform.tfvars
@'
terraform {
  required_providers {
    local = { source = "hashicorp/local", version = "~> 2.5" }
  }
}

variable "names" {
  type    = list(string)
  default = ["alpha", "bravo", "charlie"]
}

resource "local_file" "item" {
  for_each             = toset(var.names)
  filename             = "${path.module}/out/${each.key}.txt"
  content              = "I am ${each.key}\n"
  file_permission      = "0644"
  directory_permission = "0755"
}

moved {
  from = local_file.item[0]
  to   = local_file.item["alpha"]
}

moved {
  from = local_file.item[1]
  to   = local_file.item["bravo"]
}

moved {
  from = local_file.item[2]
  to   = local_file.item["charlie"]
}
'@ | Set-Content -Encoding utf8NoBOM main.tf
tofu plan
tofu apply -auto-approve
tofu state list
'names = ["bravo", "charlie"]' | Set-Content -Encoding utf8NoBOM terraform.tfvars
tofu plan
```

**Check.** The first plan lists three lines like `local_file.item[0] has moved to local_file.item["alpha"]` and ends `Plan: 0 to add, 0 to change, 0 to destroy.` (no real change, only the record). After the apply, `state list` shows `item["alpha"]`, `item["bravo"]`, `item["charlie"]`. The last plan, with `alpha` removed, says `local_file.item["alpha"] will be destroyed` and `Plan: 0 to add, 0 to change, 1 to destroy.` Exactly the thing you removed, and nothing else. That is why many teams prefer `for_each` keyed by a stable name when the items are not interchangeable (est.: a convention, not a rule; `count` is fine for "N identical things").

**Undo.** `tofu destroy -auto-approve`, then delete the folder.

<!-- BEGIN GENERATED PAGE NAV bottom: rewritten from docs/wiki/_nav.yaml by scripts/gen_wiki_nav.py; edit the manifest, not this block -->
Where you are: [Home](Home) > [Track 1: Foundations](Contents#track-1-foundations) > Plans, state, drift and recovery, part 2: state, locking and drift exercises

Previous: [Plans, state, drift and recovery, part 1: reading plans and state](Plans-State-Drift-and-Recovery-Part-1-Reading-Plans-and-State) / Next: [Plans, state, drift and recovery, part 3: moving and losing state](Plans-State-Drift-and-Recovery-Part-3-Moving-and-Losing-State)

In this track: [Track 1: Foundations](Contents#track-1-foundations), 55 pages

- OS and Linux, git and the terminal: [Git from zero](Git-From-Zero) / [The terminal and your first script](Terminal-and-Your-First-Script) / [Linux for enterprise beginners](Linux-for-Enterprise-Beginners) / [First hour on a new system](First-Hour-on-a-New-System-Updates-and-Baseline) / [Patch management and automatic security updates](Patch-Management-and-Automatic-Security-Updates) / [Red and blue, and choosing your lab OS](Red-and-Blue-Yin-and-Yang-and-Your-Lab-OS) / [Virtual machines and hypervisors: desktop to datacenter](Virtual-Machines-Hypervisors-Desktop-and-Datacenter-Options) / [Device firmware security: Intel ME, AMD PSP, MINIX and kernel design](Device-Firmware-Security-Intel-ME-AMD-PSP-MINIX-and-Kernel-Design) / [Virtual machines, containers and cloud service models](Virtual-Machines-Containers-and-Cloud-Service-Models) / [Kubernetes for beginners](Kubernetes-for-Beginners-What-It-Adds-Over-Docker-and-Compose) / [Choosing a container engine: Docker, Podman, Kubernetes, Portainer and Cockpit](Choosing-a-Container-Engine-Docker-Podman-Kubernetes-Portainer-Cockpit) / [Self-hosting AI: Ollama, vLLM and the GPU stack](Self-Hosting-AI-Ollama-FrankenLLM-vLLM-and-the-GPU-Stack-PyTorch-CUDA-ROCm-and-Intel) / [Windows, Active Directory and macOS](Windows-Active-Directory-and-macOS-in-the-Enterprise) / [Cron, systemd timers and init scripts versus systemd](Cron-Systemd-Timers-and-Init-Scripts-vs-Systemd)
- Networking: [How a web request works](How-a-Web-Request-Works) / [DNS, Cloudflare and hosting your own website](DNS-Cloudflare-and-Hosting-Your-Own-Website) / [Subnets, NAT and firewalls by hand](Subnets-NAT-and-Firewalls-By-Hand) / [Behind a CDN: real client IPs and OSI basics](Behind-a-CDN-Real-Client-IPs-and-OSI-Basics) / [IPv6 adoption and handling it safely](IPv6-Adoption-and-Handling-It-Safely)
- Identity and secrets: [APIs and tokens from zero](APIs-and-Tokens-From-Zero) / [Hashing, encryption and keys](Hashing-Encryption-and-Keys) / [Secrets from day one](Secrets-From-Day-One) / [Secrets from day one, part 1: the rules, the tools, the threat model](Secrets-From-Day-One-Part-1-The-Rules-the-Tools-and-the-Threat-Model) / [Secrets from day one, part 2: free lab setup, exercises 1 and 2](Secrets-From-Day-One-Part-2-Free-Lab-Setup-and-Exercises-1-and-2) / [Secrets from day one, part 3: exercises 3 to 5, optional Doppler path](Secrets-From-Day-One-Part-3-Exercises-3-to-5-and-the-Optional-Doppler-Path) / [Secrets from day one, part 4: build, break, defend, checkpoint, claims](Secrets-From-Day-One-Part-4-Build-Break-Defend-the-Checkpoint-and-Claims) / [Password managers and passkeys](Password-Managers-and-Passkeys-What-Each-Protects-and-Where-They-Fail) / [Disk and file encryption: VeraCrypt, TrueCrypt, BitLocker, FileVault, LUKS](Disk-and-File-Encryption-VeraCrypt-TrueCrypt-History-BitLocker-FileVault-and-LUKS) / [Enterprise identity: SSO, SAML and OIDC](Enterprise-Identity-SSO-SAML-OIDC) / [Hardware security keys: YubiKey, Nitrokey, PIV](Hardware-Security-Keys-YubiKey-Nitrokey-Smart-Cards-and-PIV)
- Infrastructure as code: [Data formats: JSON, YAML, HCL](Data-Formats-JSON-YAML-HCL) / [OpenTofu from zero](OpenTofu-From-Zero) / [OpenTofu from zero, part 1: concepts, install, exercises 1 and 2](OpenTofu-From-Zero-Part-1-Concepts-Install-and-Exercises-1-and-2) / [OpenTofu from zero, part 2: exercises 3 to 6](OpenTofu-From-Zero-Part-2-Exercises-3-to-6-Plan-Symbols-State-Count-and-Modules) / [OpenTofu from zero, part 3: exercise 7, build and destroy a bunch](OpenTofu-From-Zero-Part-3-Exercise-7-Build-and-Destroy-a-Bunch) / [OpenTofu from zero, part 4: build, break, defend, checkpoint, claims](OpenTofu-From-Zero-Part-4-Build-Break-Defend-the-Checkpoint-and-Claims) / [OpenTofu plans, state, drift and recovery](Plans-State-Drift-and-Recovery) / [Plans, state, drift and recovery, part 1: reading plans and state](Plans-State-Drift-and-Recovery-Part-1-Reading-Plans-and-State) / **Plans, state, drift and recovery, part 2: state, locking and drift exercises** / [Plans, state, drift and recovery, part 3: moving and losing state](Plans-State-Drift-and-Recovery-Part-3-Moving-and-Losing-State) / [Plans, state, drift and recovery, part 4: the drill and the checkpoint](Plans-State-Drift-and-Recovery-Part-4-The-Drill-and-the-Checkpoint) / [Ansible: configuration management versus provisioning](Ansible-Configuration-Management-Versus-Provisioning) / [Native IaC versus open standards](Native-IaC-vs-Open-Standards-CloudFormation-ARM-Bicep-and-OpenTofu) / [Spacelift from zero](Spacelift-From-Zero) / [Build and destroy: one stack per service](Build-and-Destroy-Stack-Per-Service) / [Build and destroy, part 1: why and how to split, the lab script](Build-and-Destroy-Stack-Per-Service-Part-1-Why-and-How-Stacks-Are-Split-and-the-Lab-Script) / [Build and destroy, part 2: the PowerShell lab and exercises 1 to 4](Build-and-Destroy-Stack-Per-Service-Part-2-The-PowerShell-Lab-and-Exercises-1-to-4) / [Build and destroy, part 3: exercises 5 to 8 and the cloud lab](Build-and-Destroy-Stack-Per-Service-Part-3-Exercises-5-to-8-and-the-Cloud-Lab) / [Build and destroy, part 4: Spacelift, defend, claims register](Build-and-Destroy-Stack-Per-Service-Part-4-Spacelift-Break-Detect-Defend-and-Claims) / [Environments and promotion](Environments-and-Promotion-Dev-Staging-Production)
- Web hosting: [LAMP and LEMP from zero](LAMP-and-LEMP-From-Zero) / [WordPress and PHP security, WAFs and static sites](WordPress-and-PHP-Security-WAF-and-Static-Sites) / [Static against dynamic: Hugo, WordPress and recon](Static-vs-Dynamic-Sites-Hugo-and-WordPress-and-Recon) / [WordPress at scale: CDN, WAF, caching and CI](WordPress-at-Scale-CDN-WAF-and-CI) / [Autoscaling and elasticity](Autoscaling-and-Elasticity-Scale-Out-Targets-Cooldowns-and-Cost-Caps)

Related pages:

- [OpenTofu plans, state, drift and recovery](Plans-State-Drift-and-Recovery)
- [Plans, state, drift and recovery, part 4: the drill and the checkpoint](Plans-State-Drift-and-Recovery-Part-4-The-Drill-and-the-Checkpoint)
- [OpenTofu from zero, part 4: build, break, defend, checkpoint, claims](OpenTofu-From-Zero-Part-4-Build-Break-Defend-the-Checkpoint-and-Claims)
- [Ansible: configuration management versus provisioning](Ansible-Configuration-Management-Versus-Provisioning)
<!-- END GENERATED PAGE NAV bottom -->
