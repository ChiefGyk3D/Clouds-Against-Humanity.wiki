# Secrets from day one, part 4: build, break, defend, the checkpoint and the claims

<!-- BEGIN GENERATED PAGE NAV top: rewritten from docs/wiki/_nav.yaml by scripts/gen_wiki_nav.py; edit the manifest, not this block -->
[Home](Home) > [Track 1: Foundations](Contents#track-1-foundations) > Secrets from day one, part 4: build, break, defend, checkpoint, claims

Previous: [Secrets from day one, part 3: exercises 3 to 5, optional Doppler path](Secrets-From-Day-One-Part-3-Exercises-3-to-5-and-the-Optional-Doppler-Path) / Next: [Password managers and passkeys](Password-Managers-and-Passkeys-What-Each-Protects-and-Where-They-Fail)
<!-- END GENERATED PAGE NAV top -->

Part 4 of 4 of [Secrets from day one](Secrets-From-Day-One): The build, break, detect, evade, defend loop, the checkpoint, common mistakes, the claims register and where to next.

Previous: [Exercises 3 to 5 and the optional Doppler path](Secrets-From-Day-One-Part-3-Exercises-3-to-5-and-the-Optional-Doppler-Path)

> Unfamiliar word or acronym? The [Glossary](Glossary) defines it.

> **Status: the free local lab was run once on Linux; the PowerShell commands, macOS and the Doppler own-account path were not run.** On **2026-10-22** the author ran every Bash command in exercises 1 to 5 on a Debian-based Linux machine with git 2.47.3, Python 3.13.5, gitleaks 8.30.1 and the `git-filter-repo` script from that project's `main` branch, as an ordinary user, in a scratch folder, and pasted trimmed output from those runs. Four things were **not run** and are marked **est.** (estimate): every PowerShell command (no PowerShell was available), anything on macOS or Windows, the gitleaks download for platforms other than Linux x64, and the whole optional path with your own Doppler account. The Doppler commands in that path were checked only against the `--help` text of the Doppler CLI 3.77.0 and against Doppler's documentation; the output you will see there is not shown because it was never seen. Every vendor and standards claim was read on **2026-10-22** unless a row says otherwise, and sits in the [claims register](Secrets-From-Day-One-Part-4-Build-Break-Defend-the-Checkpoint-and-Claims#claims-register) at the end of part 4, with its URL. Parts of this page describe things that are **planned and not built** (the edge assets); those are labeled where they appear. Trust what your terminal prints over this page.

> **Prerequisites.** [Identity, secrets and zero trust basics](Identity-Secrets-and-Zero-Trust-Basics) and [Doppler and secrets](Doppler-and-Secrets) for the vocabulary, and [APIs and tokens from zero](APIs-and-Tokens-From-Zero) for what a token, a scope and a `401` are. [The terminal and your first script](Terminal-and-Your-First-Script) and [Git from zero](Git-From-Zero) for the shell and git commands. The free path needs `git` and Python 3.11 or newer (3.13 was used), on Linux, macOS (est.) or Windows with PowerShell 5.1 or later (est.). `gitleaks` and `git filter-repo` are optional; the page works without them. About four hours for the reading and the free exercises (est.); the optional Doppler path adds about an hour (est.).

> **Where this runs.** Everything in the free path happens in one scratch folder on your own computer. Nothing is sent anywhere and nothing is pushed. The only secrets are **dummy values built at the moment you run the exercise**, issued by a pretend service that is a short script; no secret-shaped text is stored in this repository. **Never push the scratch repository to GitHub or anywhere else**, even though the values are fake. The optional path uses **your own** Doppler account on its free plan and **your own** time; it starts with the [teardown](Secrets-From-Day-One-Part-3-Exercises-3-to-5-and-the-Optional-Doppler-Path#cost-and-teardown-read-first).

## Build, break, detect, evade, defend

The same loop as the [labs](Labs-Break-It-on-Purpose), on a secret.

- **Build.** The password manager with MFA and offline recovery codes; one Doppler config and one short-lived read-only token per asset; `.env` in `.gitignore` with an `.env.example`; a pre-commit scanner and a CI scan; a note of each expiry and its owner.
- **Break.** Plant a dummy token in a commit and delete it again ([exercise 1](Secrets-From-Day-One-Part-2-Free-Lab-Setup-and-Exercises-1-and-2#exercise-1-plant-a-dummy-secret-and-catch-it)). Force-add a `.env` past the ignore rule ([exercise 2](Secrets-From-Day-One-Part-2-Free-Lab-Setup-and-Exercises-1-and-2#exercise-2-env-envexample-and-gitignore-that-work-together)). Reason through what a stranger could do with a token that has write scope and no expiry, on paper, never on a real one.
- **Detect.** The history scan; the scanner's refusal at push time; the issuer's access log showing an address you do not know ([exercise 4](Secrets-From-Day-One-Part-3-Exercises-3-to-5-and-the-Optional-Doppler-Path#exercise-4-the-leak-drill-revoke-rotate-check-then-clean)); the auth log's one rare line ([exercise 5](Secrets-From-Day-One-Part-3-Exercises-3-to-5-and-the-Optional-Doppler-Path#exercise-5-read-an-ssh-auth-log-the-noise-and-the-signal)); the Doppler activity log.
- **Evade, in words.** How would a careless person, or an attacker with a foothold, get a secret past the net? Skip the local hook (`SKIP=gitleaks`, or committing with the hook not installed); mark the line with an allow comment; encode or split the value so a pattern does not match (the exercises showed a split value slipping past gitleaks and past the small scanner); put it in a place no scanner reads, such as a chat or a screenshot; use a value whose shape the scanner does not know. None of this is a recipe: the point is that **each is a reason the net is the last layer, not the first.** The attacker's own cheapest path is simply to read a public repository's history and a laptop's `.env`.
- **Defend.** Never type the value into a file in the first place; keep it in the manager and inject it at run time; short expiry; narrow scope; revoke first; scan all three layers; own your recovery path; keep a short list of who can touch the lab.

### Flip the board

You built the habit and probed it. Now take the other jobs.

**The reviewer.** A friend hands you this README excerpt and asks "is this safe to publish?" Find at least six problems without running anything.

```text
## Setup
1. Clone the repo and copy the sample: cp env.txt .env   (the real .env is in the repo for convenience, ask Sam for edits)
2. The deploy token is in the Slack channel pinned message; it never expires so you only set it up once.
3. The server reads /etc/app/.env (mode 644) which has DB_PASSWORD and DEPLOY_TOKEN for production.
4. CI: the build prints `env` at the top of the log so we can debug.
5. The same admin password is used on the server, the dashboard and the DB.
6. If a secret leaks, delete the file and push again.
7. Recovery codes are in the shared Google Doc "accounts".
8. Everyone on the team has the Doppler project owner role so nobody gets blocked.
```

<details>
<summary>What to find</summary>

1. A real `.env` committed "for convenience": history, forks and clones (and a gitignored file would have stopped the accident).
2. A token in chat: searchable, forwarded and backed up; and "never expires" means every leak since it was made still works.
3. A production `.env` that is world-readable (mode 644) and holds the real secrets, on a server. The rule is non-sensitive references only, and 0600 root for what must be a file.
4. CI prints the environment into a log many people can read.
5. One password reused for three systems: one leak is three.
6. The leak response is backwards: revoke and rotate first; deleting and pushing does nothing for a value someone already copied.
7. Recovery codes in a shared document, readable by everyone who has it, and probably by the people who left.
8. Everyone is an owner: no least privilege, so any one laptop is the whole workspace, and no per-asset config or token.
9. Smaller: no MFA stated, no expiry or rotation owner, no scanner, no `.env.example`.

</details>

**The responder.** It is 02:00 and a scanner emails you that a token appears in a public repository. Write, in order, the first six things you do. A good answer starts with revoking the token at the issuer **before** reading anything else, then rotates, then reads the issuer's log for the window since the commit, then cleans history, and says who else has to be told. Then say which step the issuer's log would have made impossible if the issuer keeps no log of refused attempts.

**The bot.** Imagine you run a scanner over everything newly pushed to public repositories. You target no one; you read what arrives and try what you find. How long does a new public token survive before someone like you tries it? This page has no figure (est.; "within minutes" is the common claim). Plan as if it is minutes, not days, and revoke accordingly.

## Checkpoint

- Say, in one sentence each, why a deleted file is still a leak, why the password manager comes before the secrets manager, and why a revoked token should be tested with `--no-fallback`.
- Why does `.env` stay on a local machine, and what may a server's `.env` hold?
- Which is the first step after a leak, and what do you check third?
- Your history scan finds a token that was removed two years ago. What do you do, in order?
- A scan of only your current files says clean. What have you not checked?
- Name two things a scanner will miss, and one thing only the issuer's log can tell you.
- Why does each edge service get its own Doppler config and token, and what is the open question about doing that on one droplet?
- What is your recovery path if you lose the password manager, and where is it written?

Answers are in the sections of parts 1 to 3 (see [the parts](Secrets-From-Day-One#the-parts)).

## Common mistakes

| Symptom | Most likely cause | What to check |
|---|---|---|
| A `.env` is in the commit anyway | It was added with `git add -f`, or it was tracked before `.gitignore` existed | `git ls-files .env`; if listed, `git rm --cached .env` and then rotate everything in it. |
| The scan says clean and a leak is reported anyway | You scanned the folder, not the history | `gitleaks git` or `scan_secrets.py history`, which read every commit. |
| The token was rotated and something still works | The old value was revoked nowhere, or a copy exists elsewhere | Present the old value to the service and read the answer; look for the copies (CI variables, an old `.env`, a container). |
| A revoked Doppler token still serves secrets | The CLI's encrypted fallback file | `doppler run --no-fallback`, per Doppler's own warning. |
| History rewritten, secret still scanned | Backup refs and the reflog still hold the old commits, or you scanned an old clone | Delete `refs/original`, expire the reflog, `git gc`; scan a fresh clone. |
| The first-boot pull fails with an expired-looking error | The short-lived token expired before the boot finished | Rebuild with a fresh token; the file is deleted even on failure by design. |
| The password manager is locked and you are not sure how to recover | No tested recovery path | Open the offline codes sheet; sign in on a second device; write the path down while you still can. |
| A `.env.example` carries a real value | Someone copied `.env` over the example | A CI check that the example has only placeholders; rotate the value. |
| Doppler's free plan refuses a new config | The per-environment config limit | Read the pricing page's limits on the day; remove an unused config, or fold assets deliberately (a trade-off, not a default). |

## Claims register

All read-only requests; retrieved **2026-10-22** unless a row says otherwise. "Observed" means I ran it that day. Where I could not read a thing I say so.

| Claim | Source | Status |
|---|---|---|
| The maintainer's rules for this page (four rules and the bot observation) | Issue 236 and his message of 2026-10-22, quoted above | His words; his observation about bots is not a measurement made by this page |
| Doppler: a project holds config and secrets for one service or application; three default environments (Development, Staging, Production) | [Create project](https://docs.doppler.com/docs/create-project) | Read |
| Doppler: a service token gives read-only access to a specific config; optional write access or expiration; a CLI or personal token should not be used in live environments | [Service tokens](https://docs.doppler.com/docs/service-tokens) | Read |
| Doppler: an ephemeral token is created by setting an expiration and deletes itself; CLI `--max-age`, the page's example is `1m`; revoking is irreversible and immediate; after a revoke the CLI can keep serving the last fetched secrets from the encrypted fallback file | [Service tokens](https://docs.doppler.com/docs/service-tokens) | Read; the smallest accepted lifetime and a single-use token: **not stated** |
| Doppler: `doppler run` creates an encrypted fallback file after each successful fetch; `--fallback-only` and a passphrase option exist; a fallback path you set should be in `.gitignore` | [Secret fallback files](https://docs.doppler.com/docs/automatic-fallbacks) | Read |
| Doppler CLI 3.77.0 flags: `configs tokens create --max-age --access read\|read/write --plain`, `configs tokens revoke --slug`, `projects delete --yes`, `run --no-fallback --preserve-env` | `doppler ... --help` on the author's machine | Observed (help text only; no command was run against an account) |
| Doppler: `doppler secrets download --format env > .env` carries the comment "Avoid storing secrets unencrypted whenever possible"; plain-text download recommended only with process substitution | [Accessing secrets](https://docs.doppler.com/docs/accessing-secrets) | Read |
| Doppler's pricing page: Developer "Free for 3 users" with service tokens; limits 50 service tokens, 10 projects, 4 environments, 10 configs per environment; 3 days of activity logs; Team $21 per user per month with a 14-day trial; automatic secret rotation and service accounts listed under Team | [Doppler pricing](https://www.doppler.com/pricing) | Read from flattened page text; the column for each limit is **est.**; the page can change |
| Doppler's account recovery process | none | **Not read** |
| GitHub push protection: for users, on by default, blocks pushes of secrets to public repositories; for repositories, needs GitHub Secret Protection and is disabled by default; by default anyone with write access can bypass it with a reason | [About push protection](https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection) | Read |
| GitHub secret scanning: scans the entire Git history on all branches; free and automatic for public repositories; "rotate the affected credential immediately"; removing a secret from history "is time-intensive and often unnecessary if you've already revoked the credential"; notifies partners who can revoke | [About secret scanning](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning) | Read; which of these are enabled on this repository: **not checked** |
| GitHub: revoke or rotate first; after a rewrite the data may remain in clones, forks, cached views reachable by SHA and pull requests; `git-filter-repo` 2.47 or later for `--sensitive-data-removal`; side effects of rewriting history; Support helps only where rotating cannot mitigate | [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) | Read; the force-push and Support steps were **not run** |
| GitHub: recovery codes are one-time codes; download and store securely; saving them with a password manager is recommended; configure two or more authentication methods | [Configuring 2FA recovery methods](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication-recovery-methods) | Read |
| gitleaks: `git`, `dir` and `stdin` modes; pre-commit hook; `SKIP=gitleaks`; `gitleaks:allow`; `.gitleaksignore`; baseline; rule `entropy` setting (example 3.5); the README says it reads additions in the git history and that decoding defaults to 0 | [gitleaks README](https://github.com/gitleaks/gitleaks) (default branch) | Read; the decode default **differs from the 8.30.1 binary** I ran (see next row) |
| gitleaks 8.30.1 (published 2026-03-21): the linux_x64 tarball matched the checksums file; `--max-decode-depth` default printed as 5; found a `ghp_`-shape token 40 of 40 times, a random 40-character `DEPLOY_API_KEY` value 39 of 40 times, a base64-encoded token once, and missed a split token once and a hex token with an invented prefix once | [releases](https://github.com/gitleaks/gitleaks/releases), my runs | Observed once per case; small samples; whether releases are signed: **not checked** |
| The checksum proves integrity of the download, not trust in the release | reasoning: both files are from the same release page | Reasoning |
| `git-filter-repo` removes a path from all history; `git filter-branch` plus `refs/original` cleanup does the same with plain git | the project's README, my runs | Observed on a scratch repository |
| OWASP Secrets Management Cheat Sheet: centralize and audit; least privilege; rotate regularly, user credentials excluded per NIST; expire where possible; secure the primary secret of a secrets manager in a second place; downtime, backup, test restore, break-glass; incident response order revocation, rotation, deletion, logging; never bake secrets into container images with `ENV` or `ARG` | [OWASP cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) | Read |
| NIST SP 800-63B-4: verifiers shall not require periodic password change and shall force a change on evidence of compromise; shall allow password managers and paste; password managers increase the chance of stronger passwords; no composition rules; at least 64 characters accepted | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html) | Read; applies to services that verify passwords, not to machine tokens |
| CISA: any MFA is better than none; FIDO/WebAuthn is the phishing-resistant kind | [More than a Password](https://www.cisa.gov/MFA) | Read |
| Bitwarden: zero-knowledge, PBKDF2-SHA256 or Argon2id, no way to reset a master password | [White paper](https://bitwarden.com/help/bitwarden-security-white-paper/), [forgot master password](https://bitwarden.com/help/forgot-master-password/) | Read; vendor statements, not audited |
| 1Password: account password plus a 128-bit Secret Key, AES-GCM-256, Emergency Kit | [Security overview](https://support.1password.com/1password-security/), [Emergency Kit](https://support.1password.com/emergency-kit/) | Read; vendor statements, not audited |
| KeePassXC: Argon2 recommended for KDBX 4; the guide has sections on storing and backing up the database | [User guide](https://keepassxc.org/docs/KeePassXC_UserGuide) | Read (headings and the key-derivation section) |
| This project's Doppler design: one `prd` config and a 90-day read-only token for Spacelift; a hostboot config and a first-boot pull for telemetry droplets; the edge design allows one secret-shaped field in `user_data` | [Doppler and secrets](Doppler-and-Secrets), [stage 2 guide](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/stages/02-telemetry.md), [edge design](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/superpowers/specs/2026-10-19-edge-dmz-design.md), [runbook section 5a](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/spacelift-secrets.md) | Read in this repository; the edge and telemetry parts are not built or not applied |
| The project's CI runs a gitleaks scan over full history through a reusable workflow | [`ci.yml`](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/.github/workflows/ci.yml) (the `security` job), the workflow's own header comments | Read |
| One Doppler config and one short-lived token per edge service | The maintainer's ruling of 2026-10-22 (issue 236) | A ruling, not built; its fit with the edge design's single `user_data` field is **open** |
| How quickly a new public token is found, and how many bots probe a new server | none | **No figure read.** The page makes no rate claim; the auth log is synthetic |
| The `/proc/PID/environ` and `ps e` behavior, file modes, `git check-ignore`, the leak drill output, the auth-log counts | my runs on Linux, 2026-10-22 | Observed once; macOS and Windows behavior **est.** |
| PowerShell commands, the gitleaks download on macOS and Windows, the Doppler own-account path | none | **Not run** |

## Where to next

[CI, tests and the cost gate](CI-Tests-and-Cost-Gate) shows how the project's gate keeps these habits honest on every change. If you want the long argument for the enterprise side of the table, [Enterprise identity and secrets at scale](Enterprise-Identity-and-Secrets-at-Scale#secrets-vaults-rotation-and-certificates). If you want to try the detection half with decoys, [Deception and honeypots: start here](Deception-and-Honeypots-Start-Here).

<!-- BEGIN GENERATED PAGE NAV bottom: rewritten from docs/wiki/_nav.yaml by scripts/gen_wiki_nav.py; edit the manifest, not this block -->
Where you are: [Home](Home) > [Track 1: Foundations](Contents#track-1-foundations) > Secrets from day one, part 4: build, break, defend, checkpoint, claims

Previous: [Secrets from day one, part 3: exercises 3 to 5, optional Doppler path](Secrets-From-Day-One-Part-3-Exercises-3-to-5-and-the-Optional-Doppler-Path) / Next: [Password managers and passkeys](Password-Managers-and-Passkeys-What-Each-Protects-and-Where-They-Fail)

In this track: [Track 1: Foundations](Contents#track-1-foundations), 55 pages

- OS and Linux, git and the terminal: [Git from zero](Git-From-Zero) / [The terminal and your first script](Terminal-and-Your-First-Script) / [Linux for enterprise beginners](Linux-for-Enterprise-Beginners) / [First hour on a new system](First-Hour-on-a-New-System-Updates-and-Baseline) / [Patch management and automatic security updates](Patch-Management-and-Automatic-Security-Updates) / [Red and blue, and choosing your lab OS](Red-and-Blue-Yin-and-Yang-and-Your-Lab-OS) / [Virtual machines and hypervisors: desktop to datacenter](Virtual-Machines-Hypervisors-Desktop-and-Datacenter-Options) / [Device firmware security: Intel ME, AMD PSP, MINIX and kernel design](Device-Firmware-Security-Intel-ME-AMD-PSP-MINIX-and-Kernel-Design) / [Virtual machines, containers and cloud service models](Virtual-Machines-Containers-and-Cloud-Service-Models) / [Kubernetes for beginners](Kubernetes-for-Beginners-What-It-Adds-Over-Docker-and-Compose) / [Choosing a container engine: Docker, Podman, Kubernetes, Portainer and Cockpit](Choosing-a-Container-Engine-Docker-Podman-Kubernetes-Portainer-Cockpit) / [Self-hosting AI: Ollama, vLLM and the GPU stack](Self-Hosting-AI-Ollama-FrankenLLM-vLLM-and-the-GPU-Stack-PyTorch-CUDA-ROCm-and-Intel) / [Windows, Active Directory and macOS](Windows-Active-Directory-and-macOS-in-the-Enterprise) / [Cron, systemd timers and init scripts versus systemd](Cron-Systemd-Timers-and-Init-Scripts-vs-Systemd)
- Networking: [How a web request works](How-a-Web-Request-Works) / [DNS, Cloudflare and hosting your own website](DNS-Cloudflare-and-Hosting-Your-Own-Website) / [Subnets, NAT and firewalls by hand](Subnets-NAT-and-Firewalls-By-Hand) / [Behind a CDN: real client IPs and OSI basics](Behind-a-CDN-Real-Client-IPs-and-OSI-Basics) / [IPv6 adoption and handling it safely](IPv6-Adoption-and-Handling-It-Safely)
- Identity and secrets: [APIs and tokens from zero](APIs-and-Tokens-From-Zero) / [Hashing, encryption and keys](Hashing-Encryption-and-Keys) / [Secrets from day one](Secrets-From-Day-One) / [Secrets from day one, part 1: the rules, the tools, the threat model](Secrets-From-Day-One-Part-1-The-Rules-the-Tools-and-the-Threat-Model) / [Secrets from day one, part 2: free lab setup, exercises 1 and 2](Secrets-From-Day-One-Part-2-Free-Lab-Setup-and-Exercises-1-and-2) / [Secrets from day one, part 3: exercises 3 to 5, optional Doppler path](Secrets-From-Day-One-Part-3-Exercises-3-to-5-and-the-Optional-Doppler-Path) / **Secrets from day one, part 4: build, break, defend, checkpoint, claims** / [Password managers and passkeys](Password-Managers-and-Passkeys-What-Each-Protects-and-Where-They-Fail) / [Disk and file encryption: VeraCrypt, TrueCrypt, BitLocker, FileVault, LUKS](Disk-and-File-Encryption-VeraCrypt-TrueCrypt-History-BitLocker-FileVault-and-LUKS) / [Enterprise identity: SSO, SAML and OIDC](Enterprise-Identity-SSO-SAML-OIDC) / [Hardware security keys: YubiKey, Nitrokey, PIV](Hardware-Security-Keys-YubiKey-Nitrokey-Smart-Cards-and-PIV)
- Infrastructure as code: [Data formats: JSON, YAML, HCL](Data-Formats-JSON-YAML-HCL) / [OpenTofu from zero](OpenTofu-From-Zero) / [OpenTofu from zero, part 1: concepts, install, exercises 1 and 2](OpenTofu-From-Zero-Part-1-Concepts-Install-and-Exercises-1-and-2) / [OpenTofu from zero, part 2: exercises 3 to 6](OpenTofu-From-Zero-Part-2-Exercises-3-to-6-Plan-Symbols-State-Count-and-Modules) / [OpenTofu from zero, part 3: exercise 7, build and destroy a bunch](OpenTofu-From-Zero-Part-3-Exercise-7-Build-and-Destroy-a-Bunch) / [OpenTofu from zero, part 4: build, break, defend, checkpoint, claims](OpenTofu-From-Zero-Part-4-Build-Break-Defend-the-Checkpoint-and-Claims) / [OpenTofu plans, state, drift and recovery](Plans-State-Drift-and-Recovery) / [Plans, state, drift and recovery, part 1: reading plans and state](Plans-State-Drift-and-Recovery-Part-1-Reading-Plans-and-State) / [Plans, state, drift and recovery, part 2: state, locking and drift exercises](Plans-State-Drift-and-Recovery-Part-2-State-Locking-and-Drift-Exercises) / [Plans, state, drift and recovery, part 3: moving and losing state](Plans-State-Drift-and-Recovery-Part-3-Moving-and-Losing-State) / [Plans, state, drift and recovery, part 4: the drill and the checkpoint](Plans-State-Drift-and-Recovery-Part-4-The-Drill-and-the-Checkpoint) / [Ansible: configuration management versus provisioning](Ansible-Configuration-Management-Versus-Provisioning) / [Native IaC versus open standards](Native-IaC-vs-Open-Standards-CloudFormation-ARM-Bicep-and-OpenTofu) / [Spacelift from zero](Spacelift-From-Zero) / [Build and destroy: one stack per service](Build-and-Destroy-Stack-Per-Service) / [Build and destroy, part 1: why and how to split, the lab script](Build-and-Destroy-Stack-Per-Service-Part-1-Why-and-How-Stacks-Are-Split-and-the-Lab-Script) / [Build and destroy, part 2: the PowerShell lab and exercises 1 to 4](Build-and-Destroy-Stack-Per-Service-Part-2-The-PowerShell-Lab-and-Exercises-1-to-4) / [Build and destroy, part 3: exercises 5 to 8 and the cloud lab](Build-and-Destroy-Stack-Per-Service-Part-3-Exercises-5-to-8-and-the-Cloud-Lab) / [Build and destroy, part 4: Spacelift, defend, claims register](Build-and-Destroy-Stack-Per-Service-Part-4-Spacelift-Break-Detect-Defend-and-Claims) / [Environments and promotion](Environments-and-Promotion-Dev-Staging-Production)
- Web hosting: [LAMP and LEMP from zero](LAMP-and-LEMP-From-Zero) / [WordPress and PHP security, WAFs and static sites](WordPress-and-PHP-Security-WAF-and-Static-Sites) / [Static against dynamic: Hugo, WordPress and recon](Static-vs-Dynamic-Sites-Hugo-and-WordPress-and-Recon) / [WordPress at scale: CDN, WAF, caching and CI](WordPress-at-Scale-CDN-WAF-and-CI) / [Autoscaling and elasticity](Autoscaling-and-Elasticity-Scale-Out-Targets-Cooldowns-and-Cost-Caps)

Related pages:

- [Secrets from day one, part 2: free lab setup, exercises 1 and 2](Secrets-From-Day-One-Part-2-Free-Lab-Setup-and-Exercises-1-and-2)
- [Disk and file encryption: VeraCrypt, TrueCrypt, BitLocker, FileVault, LUKS](Disk-and-File-Encryption-VeraCrypt-TrueCrypt-History-BitLocker-FileVault-and-LUKS)
- [Secrets from day one, part 1: the rules, the tools, the threat model](Secrets-From-Day-One-Part-1-The-Rules-the-Tools-and-the-Threat-Model)
- [Enterprise identity: SSO, SAML and OIDC](Enterprise-Identity-SSO-SAML-OIDC)
<!-- END GENERATED PAGE NAV bottom -->
