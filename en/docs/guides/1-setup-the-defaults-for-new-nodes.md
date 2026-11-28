---
title: Set Up the Defaults for New Nodes
description: How to write a client inventory's intake/defaults.yml, the values scripts/new-node offers for each new node definition, and check that the script accepts them.
version: 0.2.3
status: provisional
date: 2026-11-27
language: en-CA
---

# Set Up the Defaults for New Nodes

`scripts/new-node <client inventory>` reads its defaults from `<client inventory>/intake/defaults.yml`. The defaults are the values most of the client's nodes share. The node's label, its platform, its batch and, on the `ssh` platform, its address differ from node to node, so `scripts/new-node` always asks for them.

The file holds no secret, like every file in the client inventory. The password hashes are in the build batch the node definition names, which `scripts/new-batch` writes. `scripts/new-node` refuses a defaults file that holds `root_password_hash`, `initial_password_hash` or any crypt hash.

This guide assumes the client is set up as [Set Up a Client](0-set-up-a-client.md) describes, with its key `~/.ssh/example-org-raw-initial-id_ed25519` made. The examples use the client `example-org`, whose inventory is `~/.private/uc/example-org/uc-inventory`.

Without this file, `scripts/new-node` says "No defaults file", asks for every value, and offers no client domain and no key.

## Write the file

uc-controller 0.2.0's template has `intake/` already. `mkdir -p` changes nothing then, and makes it for a client inventory made before 0.2.0:

```sh
mkdir -p ~/.private/uc/example-org/uc-inventory/intake
"${EDITOR:-nano}" ~/.private/uc/example-org/uc-inventory/intake/defaults.yml
```

Then paste:

```yaml
---
# intake/defaults.yml: the defaults uc-node's scripts/new-node offers.
# No secrets: the password hashes are in the batch the node names.

# The client's domain. A node is named <node label>.<client domain>,
# for example dev.example.org.
client_domain: example.org

# The initial user of a raw node, named as in a node definition.
initial_username: initial

# The client's key, which the initial user logs in with: the path to its
# .pub file, or the key line itself. The node definition holds the key line.
# A path keeps this line within the client inventory's yamllint line length.
ssh_public_key: ~/.ssh/example-org-raw-initial-id_ed25519.pub

# The port SSH listens on. Keep 22: the client inventory layout fixes it there.
ssh_port: 22

# Addresses or networks allowed to reach SSH. Empty means any. On the ssh
# platform, the list must include the controller's own public address.
ssh_sources: []

# Optional: the batch offered when scripts/new-node asks for one. It is
# asked for every node all the same.
# raw_node_batch: raw-YYYY-MM-DD-NN
```

The file must be at exactly `intake/defaults.yml` in the client inventory, and is committed with it. It holds only the settings in the table below, each named as in a node definition. `scripts/new-node` refuses any other setting, such as `initial_user` or `node_address`, and names it, rather than ignore it.

Give `ssh_public_key` as a path. The key line itself, with the client's comment, is about 130 characters, and the client inventory's yamllint line length is 120, a warning in uc-controller 0.2.0's template, which the pre-commit hook shows and does not stop on. `scripts/new-node` folds the key line before its comment in the node definitions it writes, so they fit and add no warning: leave the fold as it is.

| Setting | Rule |
| :-- | :-- |
| `node_label`, `platform` | Optional: the label and platform offered first, such as `raw` and `incus`. Both are asked for every node |
| `client_domain` | DNS labels of lowercase letters, digits and hyphens, separated by dots, such as `example.org`. `scripts/new-node` asks again when it does not match the client's folder name, such as `example.com` for `example-org` |
| `initial_username` | Lowercase letters, digits, `-` and `_`, starting with a letter or `_`, at most 32 characters, never `root` |
| `ssh_public_key` | An OpenSSH public key line, or the path to a `.pub` file, that `ssh-keygen` accepts: the client's key, `~/.ssh/<client>-raw-initial-id_ed25519.pub` |
| `ssh_port` | A number from 1 to 65535 |
| `ssh_sources` | IPv4 or IPv6 addresses or networks, without host bits set |
| `raw_node_batch` | `raw-YYYY-MM-DD-NN`, the day the batch was made, never in 1970 |

## Check that the script accepts it

```sh
scripts/new-node ~/.private/uc/example-org/uc-inventory
```

It must ask "Use defaults from ~/.private/uc/example-org/uc-inventory/intake/defaults.yml?". If it says "No defaults file" instead, stop with Ctrl-C and check the file's path. Answer `y`, press Enter for the node label and the platform, give the batch, `raw-YYYY-MM-DD-NN` with the day the batch was made, then answer `n` to the write question. If a value does not meet its rule, the script names the setting and says why. If the batch has no file in `~/.secrets/uc/build/batches/` yet, it says so, without opening anything there.

Next: [Build and Check a Raw Node](2-build-and-check-a-raw-node.md) on the local Incus host, or [Build a Node on an SSH Host](3-build-a-node-on-an-ssh-host.md).

## Changelog

| Version | Date | Change |
| :-- | :-- | :-- |
| 0.2.3 | 2026-11-27 | For uc-controller 0.2.0: yamllint's line length is a warning, and the template has `intake/`. From the review of the handoff documentation, `en/docs/reviews/uc-node-handoff-docs-review-2026-11-27.md` |
| 0.2.2 | 2026-11-27 | From phase two's run: `initial_username`, as in a node definition, in place of `initial_user`; only the settings in the table, others refused; `node_label` and `platform` listed; the key as a path, to stay within the yamllint limit |
| 0.2.1 | 2026-11-27 | From the operator's notes on setting up `example-org`: what `scripts/new-node` says without the file, the client's key, the check against the client's folder, and batch names with the day's date instead of `raw-1970-01-01-01`, which is reserved for documents and tests |
| 0.2.0 | 2026-11-27 | The defaults move from `~/.secrets/uc-raw/defaults.yml` to the client inventory's `intake/defaults.yml`, without the password hashes, which are in the build batch. Front matter, a table of the rules, and the optional `raw_node_batch` added |
| 0.1.0 | 2026-11-24 | First version, for `~/.secrets/uc-raw/defaults.yml` with the default password hashes |
