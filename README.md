# OpenWebClaw — Contributor License Agreement Signatures

This repository is the signature store for the OpenWebClaw Contributor License Agreement.

## What lives here

- `signers/` — one YAML file per contributor who has signed the CLA, named after their GitHub username. Each file records the signature date and the CLA version signed.

## How to sign

Two paths:

### Path 1 — via cla-assistant.io (preferred)

When you open your first PR against [HMI2-ai/OpenWebClaw](https://github.com/HMI2-ai/OpenWebClaw), the [cla-assistant.io](https://cla-assistant.io/) bot comments with a one-click sign link. Click it, sign, and a commit will appear here in `signers/<your-username>.yml` automatically. You only sign once; subsequent PRs are auto-recognized.

### Path 2 — manual (fallback while cla-assistant.io is being installed)

If the bot has not yet been installed on the OpenWebClaw repo:

1. Read the CLA text at https://github.com/HMI2-ai/OpenWebClaw/blob/main/CLA.md
2. Fork this repo (HMI2-ai/cla-signatures).
3. Create `signers/<your-github-username>.yml` with the following content:

```yaml
name: <your full name>
github_username: <your-github-username>
email: <email>
cla_version: "v1.0"
signed_at: "YYYY-MM-DDTHH:MM:SSZ"
agreement: |
  I have read the Contributor License Agreement at
  https://github.com/HMI2-ai/OpenWebClaw/blob/main/CLA.md and agree
  to its terms.
```

4. Open a PR to this repo with that one file added.
5. A maintainer will review and merge. Your subsequent PRs to OpenWebClaw will pass the CLA check.

## Privacy

This repo is public. Anyone can see who has signed. If you sign on behalf of an employer (Entity CLA), include `entity:` and `entity_signatory:` keys; the email is optional.

## Maintainer contact

Questions: open a [Discussion](https://github.com/HMI2-ai/OpenWebClaw/discussions) or email `cla@openwebclaw.com`.

