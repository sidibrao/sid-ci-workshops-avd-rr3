# GitHub Actions Validation and Approved Deploy

This lab uses GitHub Actions in two stages:

1. Validate/build AVD intent safely.
2. Deploy only after GitHub Environment approval, from a self-hosted runner inside the home lab.

## Why a Self-Hosted Runner Is Required

The switches, CVP, and BR-WAN nodes use private management IPs such as `192.168.0.x`.
GitHub-hosted runners cannot reach those devices directly.

Use GitHub-hosted runners for build-only validation, and use a self-hosted runner on `SID-Linux-VM1` or another home-lab VM for deploy.

## Required GitHub Secrets

Create these under:

```text
GitHub repo -> Settings -> Secrets and variables -> Actions -> New repository secret
```

Required:

```text
ANSIBLE_USER
ANSIBLE_PASSWORD
LAB_ADMIN_USER
LAB_ADMIN_SHA512
LAB_ADMIN_SSH_KEY
```

Optional if using CloudVision/CVP workflows:

```text
CV_TOKEN
```

Do not commit `.env`, cleartext passwords, tokens, private SSH keys, or GitHub runner tokens.

## Recommended Secret Values

```text
ANSIBLE_USER      = admin
ANSIBLE_PASSWORD  = <current EOS/eAPI password>
LAB_ADMIN_USER    = admin
LAB_ADMIN_SHA512  = <sha512 password hash used in AVD local_users>
LAB_ADMIN_SSH_KEY = <public SSH key only, for example contents of ~/.ssh/id_rsa.pub>
```

`LAB_ADMIN_SHA512` is a hash, not the cleartext password. Still treat it as sensitive.

## Add Approval Before Deployment

Create a protected Environment:

```text
GitHub repo -> Settings -> Environments -> New environment
Name: homelab-production
```

Enable:

```text
Required reviewers
```

Add yourself as the reviewer. The deploy job will stop and wait for approval before touching the switches.

## Add a Self-Hosted Runner

Create the runner from:

```text
GitHub repo -> Settings -> Actions -> Runners -> New self-hosted runner
```

Install it on a VM that can reach:

```text
192.168.0.32-43
192.168.0.60
192.168.0.64
192.168.0.65
192.168.0.5
```

When configuring labels, include:

```text
avd-lab
```

The workflow deploy job uses:

```yaml
runs-on:
  - self-hosted
  - avd-lab
```

## Workflow Behavior

### `.github/workflows/dev.yml`

Runs on pull requests and non-main branch pushes.

It performs:

```text
make build-wan
make build-site-1
make build-site-2
make anta-dry-run-all
```

It does not contact switches.

### `.github/workflows/prod.yml`

Runs on push to `main` or manual `workflow_dispatch`.

It performs:

1. Build validation on GitHub-hosted runner.
2. Wait for `homelab-production` approval.
3. Deploy from the self-hosted runner.
4. Run ANTA validation after deploy, if enabled.

Deploy commands used by the workflow:

```text
make deploy-site-1
make deploy-site-2
```

Before deploy it also runs:

```text
ansible-playbook --check --diff playbooks/deploy.yml -i sites/site_1/inventory.yml -e target_hosts=SITE1_FABRIC
ansible-playbook --check --diff playbooks/deploy.yml -i sites/site_2/inventory.yml -e target_hosts=SITE2_FABRIC
```

## Manual Deploy from GitHub

Go to:

```text
GitHub repo -> Actions -> AVD Approved Deploy -> Run workflow
```

Choose:

```text
deploy_site_1: true/false
deploy_site_2: true/false
run_anta_after_deploy: true/false
```

Approve the `homelab-production` environment when GitHub asks.

## Local Test Before Push

From the repo root:

```bash
cd labs/L3LS_EVPN
source .env
make build-wan
make build-site-1
make build-site-2
make anta-dry-run-all
```

Do not commit `.env`.
