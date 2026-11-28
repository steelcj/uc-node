---
title: uc-node Handoff Documentation Review
description: A cold read of uc-node's README and guides 0 to 4 on the handoff branch, checked against the code and against uc-controller, with findings to fix.
version: 0.1.0
status: provisional
date: 2026-11-27
language: en-CA
---

# uc-node Handoff Documentation Review

This review read uc-node's `handoff` branch at `dd59019`: the README, guides 0 to 4, and the other guides for stale references. It checked each guide against uc-node's code and against uc-controller's `main`. Nothing was run on a node. uc-controller's 0.2.0 work is not on GitHub yet (`origin/handover` is at `22504d3`), so findings about 0.2.0 rest on the uc-controller session's step report.

Overall the documentation is in good shape. The guides are detailed, consistent with each other, and their troubleshooting by error message is strong. One finding can lock an operator out on the first ssh build. The rest are stale lines and small inconsistencies.

## Must fix

### The first ssh build offers the wrong key to root

Guide 3 says that with `IdentitiesOnly=yes`, ssh offers "the default key files, such as `~/.ssh/id_ed25519`, and the keys `~/.ssh/config` names" (line 73). The same claim is in the comment in `platforms/ssh/create.yml` (lines 74 to 76) and in the build's message "If the key is not one of the default key files".

OpenSSH adds the default key files only when no `IdentityFile` is configured for the host. `readconf.c` in openssh-portable adds them inside `if (options->num_identity_files == 0)`. Once the guide's `~/.ssh/config` entry names the client's key for the address, `~/.ssh/id_ed25519` is no longer offered.

The guide's own order then fails:

- Order the host: root gets `~/.ssh/id_ed25519.pub` through `ssh-copy-id` (line 48).
- Add the entry: it names only `~/.ssh/example-org-raw-initial-id_ed25519` for that address (lines 75 to 82).
- Test the entry: `ssh root@203.0.113.10 true` (line 93) is refused with `Permission denied`. The build's first contact as root fails the same way, and each refusal counts towards PerSourcePenalties.

Fix: install the client's key for root when the host is ordered, so the one entry serves root at first contact and the initial user afterwards:

```sh
ssh-copy-id -i ~/.ssh/example-org-raw-initial-id_ed25519.pub root@203.0.113.10
```

Then say so where the guide says "your key installed for root" (lines 12 and 45), correct line 73, the comment in `create.yml`, and the build's message. To confirm on the controller host, `ssh -G root@203.0.113.10 | grep -i '^identityfile'` lists only the client's key once the entry exists.

This has not been caught yet because an ssh platform build is still among uc-node's open items.

### Guide 0 and guide 4 target different uc-controller versions

Guide 4 0.1.4 is written for uc-controller 0.2.0. Guides 0 and 1 are written for uc-controller's current `main`. Once 0.2.0 merges, these lines are wrong:

| Guide and lines | What it says | What 0.2.0 does |
| :-- | :-- | :-- |
| Guide 0, 112 to 116 | `new-inventory`'s output example | Prints a different next step |
| Guide 0, 130 to 134 | The branch is `master`, rename it to `main` | `new-inventory` makes `main` |
| Guide 0, 141 to 145 | The template has no `intake/` or `candidates/`, so make `intake/` | The template has both |
| Guide 0, 195 | The key as a path lets the line-length limit stay an error | `line-length` is a warning in the template |
| Guide 1, 43 and 60 | The same reasoning about the limit | As above |

Fix: update guides 0 and 1 for uc-controller 0.2.0 on the same branch as guide 4, or have each guide say which uc-controller version it is written for. Check the new `new-inventory` output against uc-controller's `handover` before copying it into guide 0.

## Should fix

### The README mentions a step guide 0 removed

README line 129 says guide 0 "moves node definitions out of `~/.secrets/uc-raw/`". Guide 0's changelog for 0.2.0 says that section was removed, since nothing runs uc-node 0.2.0. Remove the sentence.

### The old name uc-raw-node is never explained

The ownership marker is `/etc/uc-raw-node/owner` and holds `uc-raw-node`, and the Incus marker is `user.uc-raw-node.owner`. The build's messages say "uc-raw-node builds only with it on" and "was not created by uc-raw-node". The README calls the tool uc-node throughout and never says that uc-raw-node is its earlier name. Add one sentence to the README, for example under Naming, saying that the markers and some messages keep the name uc-raw-node.

### Guide 4 names a reserved batch for its examples

Guide 4 line 14 says the examples use the batch `raw-1970-01-01-01`, but its commands use `raw-YYYY-MM-DD-NN`, as its own changelog for 0.1.1 says. Reword: the sample output uses the reserved batch, and the commands take your batch.

## Small points

- Guide 4 line 93 shows `producer_version: "0.3.0"`, while `VERSION` is `0.2.0`. That is fine if uc-node 0.3.0 is cut before anyone reads it. Otherwise match `VERSION`.
- Guide 4's "Leave it" example deletes `stage-example-org`, while the rest of the guide uses `dev`. Say why, as guide 2 0.2.2 learned: cleaning up `dev` would delete an admitted node.
- Guide 3 line 128 says the host key is looked up under the bare address in `~/.ssh/known_hosts`. uc-controller 0.2.0 keys the client inventory's `ssh/known_hosts` by the admitted name. These are two different files with different keys, and one sentence would stop someone mixing them up.

## Checked and fine

- No em dashes in the README, the guides or the known issues.
- Every relative link and anchor in the README, the guides and the known issues resolves.
- Every uc-controller path the guides cite exists on its `main`: `en/docs/guides/client-inventories.md`, `en/docs/guides/batch-secrets.md`, `en/docs/ssh-key-loading-for-controller-activities-v0.1.0.md`, `scripts/inventory-args`, `ingress/playbooks/05_admit.yml`, `scripts/check_raw_confirmation.py`, `scripts/check_inventory.py` and `scripts/new-inventory`. `en/docs/guides/admit-and-onboard.md` exists only on uc-controller's local `handover`, so guide 4's link to it works once 0.2.0 merges.
- `scripts/new-node` asks its questions in the order guide 2's sample shows: label, platform, the platform's own fields, then the batch.
- `boot_timeout` is 300 seconds, which matches guide 3's "five minutes" and its error message.
- The README's `ansible-galaxy install -r requirements.yml` installs to `~/.ansible/roles`, as it says, since uc-node has no `roles/` and sets no `roles_path`.
- The guides' front matter, versions and changelogs agree with each other.
