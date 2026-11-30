# Roadmap

## Next

### Tag steelcj.foomuuri

`requirements.yml` pins `steelcj.foomuuri` to a commit, because the role has no release yet. Tag the repository, for example `0.1.2`, and pin the tag instead.

### Raise the cloud-init and Foomuuri ordering cycle upstream

On Debian 13, cloud-init 25 and Foomuuri form a systemd ordering cycle:

```text
cloud-init-network.service
  after systemd-networkd-wait-online.service
  after systemd-networkd.service
  after network-pre.target
  after foomuuri.service
  after foomuuri-boot.service
  after sysinit.target
  after cloud-init-network.service, which is ordered before sysinit.target
```

`foomuuri.service` and `foomuuri-boot.service` keep systemd's default dependencies, so they are ordered after `sysinit.target`, while `cloud-init-network.service` is ordered before it. systemd breaks the cycle at boot by deleting one job. On the Debian 13 cloud image it deleted `cloud-init-network.service`, so cloud-init waited forever and the node stayed in `starting`. systemd may choose either side of a cycle, so another boot could drop a Foomuuri unit and leave the node without its firewall.

The ssh platform now disables cloud-init after the first boot, and every build fails if `journalctl -b` holds an ordering cycle after the reboot. Raise the cycle with Foomuuri upstream, and in steelcj.foomuuri, for example so `foomuuri-boot.service` does not take the default dependencies, or with cloud-init if its ordering is the cause. See [Foomuuri and cloud-init Ordering Cycle](en/docs/known-issues/foomuuri-cloud-init-ordering-cycle.md).

### Check Ubuntu Server installs from uc-ventoy for the same cycle

Ubuntu Server installs made with uc-ventoy keep cloud-init. Check whether their cloud-init and Foomuuri versions form the same cycle, and whether disabling cloud-init after the first boot is right for them too.

### Change the SSH port after first contact

The ssh platform refuses a first build whose `ssh_port` is not the first-contact port, because `steelcj.foomuuri` runs before `robertdebock.openssh` and allows only `foomuuri_ssh_port`. A port change on a later build is not supported either: the contract probe tries the new port, sshd still listens on the old one, and root can no longer log in. The smallest safe approach found so far, without changing the role, is to open the port in use as an extra `foomuuri_services` entry for the build that moves the port, so the firewall accepts both until sshd has moved, and to probe the old port when the new one does not answer.

### Raise AuthorizedKeysCommand none with robertdebock.openssh

The role's templates always write `AuthorizedKeysCommand {{ openssh_authorized_keys_command }}`, with `none` as the default. sshd 10 does not read `none` as unset for this option, and logs "AuthorizedKeysCommand path is not absolute" whenever no key in `authorized_keys` matches. uc-node sets it to `/usr/bin/true`. Ask the role to leave the line out when the value is `none`. See [AuthorizedKeysCommand none in robertdebock.openssh](en/docs/known-issues/robertdebock-openssh-authorized-keys-command-none.md).

## Later

### Decide which provider agents may stay on a raw node

The ssh platform disables cloud-init after the first boot. Other provider agents, such as `qemu-guest-agent`, are left as they are. Write a contract clause that says which agents may remain, and what the build does with the others.

### Decide who owns DNS

Decide whether the A and AAAA records for a node's fully qualified domain name are part of the raw node contract or a step for the orchestration controller.

### Check the firewall zones on hosts with more than one interface

An Incus container has one interface. A VPS may have a public interface, a private network and IPv6. Check that Foomuuri's zones match the interfaces such a host really has, and that its rules cover IPv6.

### Read out-of-band fingerprints on the ssh platform from the provider's API

On Incus, the build reads the node's host key fingerprint with `incus exec`, which does not go through SSH. On the ssh platform it reads it over SSH, so the fingerprint is only as good as the host key the operator checked at the provider's console before the first build, and the operator compares it at the console again before admission. Where a provider's API reports a server's host keys, or its console output, read the fingerprint from there, compare it with the one the confirmation lists, and fail the build when they differ, so the out-of-band check no longer depends on a person at the console.

### Order hosts through a provider's API

The ssh platform adopts a host ordered by hand. A provider whose API passes the Universal Cake metrics could have a platform of its own that orders the host, for example with the `hetzner.hcloud` collection, and then reuses the ssh platform's plays.

### Smooth out the scripts/new-node prompts

Found while writing a node definition for a Linux Mint desktop on the ssh platform:

- Tab completion for paths, such as the SSH public key: set up `readline` with a filename completer where it exists, on Linux and macOS, and skip it on Windows, which has none.
- Prompts with no default show empty brackets, such as `Client domain []` and `Node address []`, which reads as a default of nothing. Show nothing, or `(required)`, instead.
- `Allow SSH only from (addresses or networks, blank for the default, any for any) []` does not say what the default is. Name it in the prompt, or show it in the brackets.
- The initial user's password prompt states its rule, at least 15 characters, and the root password prompt states none. State a rule for both, or the same way for both.
- The client domain message says "letters, digits and hyphens", but only lowercase letters are accepted. Say lowercase.
- A mistyped node address, such as `192.169.1.109` for `192.168.1.109`, is only found when the build cannot connect. Show the address again in the summary before writing, or offer to check that it answers on the SSH port.

### Bring the design documents in line

The uc-create-raw-node design brief and the simple split describe an earlier design: five playbooks, `raw_node_firewall`, a platform registry, attempt records and a validator. Update them to the controller as it is now, with its platforms in `inventory/group_vars/all/platforms.yml` and `platforms/`, or retire what no longer applies.
