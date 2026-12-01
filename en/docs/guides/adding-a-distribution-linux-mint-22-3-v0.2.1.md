---
title: "Adding a Distribution: Linux Mint 22.3 as a uc-node Raw Node"
version: "0.2.1"
date: 2026-11-29
author: "Christopher Steel"
status: "Draft, tested end to end on one machine"
description: "How a Linux Mint 22.3 desktop, installed by hand from a verified ISO on the Ventoy stick, is made reachable by a small script on the stick and then built to the raw node contract by uc-node from the workstation."
---

# Adding a Distribution: Linux Mint 22.3 as a uc-node Raw Node

```mermaid
flowchart TD
    over["Overview"] --> need["What you need"]
    need --> iso["Get and verify the ISO"]
    iso --> stick["Prepare the stick"]
    stick --> inst["Install Linux Mint"]
    inst --> apply["Run raw-node-apply.sh"]
    apply --> check["Check the node from the workstation"]
    check --> def["Write the node definition"]
    def --> build["Run the build"]
    build --> again["Second build"]
    again --> learn["What we learned"]
    learn --> next["Follow-ups"]

    click over href "#overview" "Overview" _self
    click need href "#what-you-need" "What you need" _self
    click iso href "#get-and-verify-the-iso" "Get and verify the ISO" _self
    click stick href "#prepare-the-stick" "Prepare the stick" _self
    click inst href "#install-linux-mint" "Install Linux Mint" _self
    click apply href "#run-raw-node-applysh" "Run raw-node-apply.sh" _self
    click check href "#check-the-node-from-the-workstation" "Check the node from the workstation" _self
    click def href "#write-the-node-definition" "Write the node definition" _self
    click build href "#run-the-build" "Run the build" _self
    click again href "#second-build" "Second build" _self
    click learn href "#what-we-learned" "What we learned" _self
    click next href "#follow-ups" "Follow-ups" _self
```

Some renderers, including GitHub, disable clicks inside Mermaid charts. The same sections are linked here: [Overview](#overview), [What you need](#what-you-need), [Get and verify the ISO](#get-and-verify-the-iso), [Prepare the stick](#prepare-the-stick), [Install Linux Mint](#install-linux-mint), [Run raw-node-apply.sh](#run-raw-node-applysh), [Check the node from the workstation](#check-the-node-from-the-workstation), [Write the node definition](#write-the-node-definition), [Run the build](#run-the-build), [Second build](#second-build), [What we learned](#what-we-learned), [Follow-ups](#follow-ups), [Change log](#change-log), [References](#references).

## Overview

This guide records how the first Linux Mint 22.3 "Zena" desktop became a raw node, and is meant as the pattern for adding other distributions.

The route has three parts, each done by the tool that is best at it:

| Part | Tool | Where it runs |
| --- | --- | --- |
| Verify the ISO and carry it, with a small script, on the Ventoy stick | `bin/check-isos` in uc-ventoy | the workstation, `flow` |
| Install the distribution, then make it reachable over SSH | the Mint installer, then `raw-node-apply.sh` | the new machine |
| Build the machine to the raw node contract | uc-node, as an  `ssh` platform | the workstation |

The script on the stick does as little as possible: it installs the SSH server and the controller's key. Everything else, the hostname, the passwords, the Foomuuri firewall and key-only SSH, is done by uc-node, which already does it for every other node. Nothing is implemented twice.

### Why not an automated install

The Debian and Ubuntu Server targets of uc-ventoy are installed unattended, with answer files that Ventoy hands to the installer. That does not work for Linux Mint. Ventoy's auto installation plugin lists Ubuntu only for its server editions, through preseed before 20.x and cloud-init after <a id="cite-ventoy-autoinstall"></a>([Ventoy, n.d.](#ref-ventoy-autoinstall)), and its source code hands an answer file only to the Debian Installer or to Subiquity <a id="cite-ventoy-hook"></a>([Ventoy, 2026](#ref-ventoy-hook)). Mint uses the Ubiquity installer, which neither path reaches.

Two other routes were planned and set aside on the way:

- A Mint desktop layered on an Ubuntu 24.04.5 server install, which could be automated, but is not a supported Mint installation.
- A post-install kit that applied the whole raw node baseline in shell on the machine. It worked in testing, but it repeated in shell what uc-node already does with pinned, tested roles.

The route in this guide keeps the hand install, which Mint supports, and leaves the configuration to uc-node.

## What you need

On the workstation:

- uc-ventoy, for `bin/check-isos`
- uc-node, with its collections and roles installed from `requirements.yml`
- Ansible in a virtual environment, here the Ansible 14 community package on ansible-core 2.21
- gpg and curl
- the SSH key pair the node will accept, here `~/.ssh/id_ed25519_ventoy-batch_default`

And:

- a Ventoy stick, mounted at `/media/initial/Ventoy`
- the machine to install, with a network connection, wired or Wi-Fi

## Get and verify the ISO

### Download

ISOs are kept on the workstation in `~/iso/<distribution>/<version>/`. The distribution folder uses the distribution's own identifier, `linuxmint`, as `/etc/os-release` gives it:

```bash
mkdir -p ~/iso/linuxmint/22.3 # workstation copy
cd ~/iso/linuxmint/22.3
# From a Linux Mint mirror's stable/22.3/ folder:
#   linuxmint-22.3-cinnamon-64bit.iso, sha256sum.txt, sha256sum.txt.gpg
```

### Import the Linux Mint signing key

The Linux Mint ISO Signing Key has the fingerprint `27DE B156 44C6 B3CF 3BD7 D291 300F 846B A25B AE09`, and Mint's guide imports it from `keys.openpgp.org` <a id="cite-mint-verify"></a>([Linux Mint, n.d.](#ref-mint-verify)).

On `flow`, `gpg --recv-keys` failed against every keyserver, first with "Server indicated a failure" and then with "No dirmngr", because gpg's network helper was not working. Fetching the key over HTTPS with curl avoids that helper and is just as safe, because the fingerprint is checked afterwards:

```bash
curl -fsSL https://keys.openpgp.org/vks/v1/by-fingerprint/27DEB15644C6B3CF3BD7D291300F846BA25BAE09 | gpg --import
gpg --list-key --with-fingerprint A25BAE09
```

The listing must show `27DE B156 44C6 B3CF 3BD7 D291 300F 846B A25B AE09`. A note that some signatures were "not checked due to missing keys", and the trust shown as `[ unknown]`, are normal.

### Check the ISO

```bash
bin/check-isos ~/iso/linuxmint/22.3
```

```text
/home/initial/iso/linuxmint/22.3
  SIGNED      sha256sum.txt: sha256sum.txt.gpg good signature "Linux Mint ISO Signing Key <root@linuxmint.com>", pinned key 27DE B156 44C6 B3CF 3BD7 D291 300F 846B A25B AE09
  OK          linuxmint-22.3-cinnamon-64bit.iso
```

`check-isos` reads Mint's lower-case `sha256sum.txt`, checks its signature, and counts it as signed only because the signing key's fingerprint is one it has pinned.

## Prepare the stick

Copy the verified ISO, and put the script and its input in the folder uc-ventoy uses for each target's files:

```text
/media/initial/Ventoy/
├── iso/linuxmint/22.3/linuxmint-22.3-cinnamon-64bit.iso
└── answer-files/linuxmint/22.3/
    ├── raw-node-apply.sh
    └── raw-node-input.yml
```

```bash
mkdir -p /media/initial/Ventoy/iso/linuxmint/22.3
cp ~/iso/linuxmint/22.3/linuxmint-22.3-cinnamon-64bit.iso /media/initial/Ventoy/iso/linuxmint/22.3/
```

### raw-node-input.yml

The same input file the uc-ventoy project answer files are built from. The script reads only `ssh_public_key` from it.

It also carries the two password hashes, as the answer files on the stick already do, so the stick should be handled as a secret. A copy holding only `initial_username` and `ssh_public_key` works with the script just as well.

### raw-node-apply.sh

The content of the `raw-node-apply.sh` script

```sh
#!/bin/sh
# Let the controller reach this machine: sudo sh raw-node-apply.sh
set -e
apt-get update
apt-get install -y openssh-server
mkdir -p /home/initial/.ssh
grep '^ssh_public_key:' "$(dirname "$0")/raw-node-input.yml" | cut -d'"' -f2 >> /home/initial/.ssh/authorized_keys
chown -R initial:initial /home/initial/.ssh
```

That is all a controller needs on a Mint machine. Ansible needs an SSH server, a Python 3, a user with sudo, and the controller's key. Mint already has Python 3.12 and `python3-apt`, and the installer's user is already in the `sudo` group, so only the SSH server and the key are missing.

The script names the user `initial`, which must match `initial_username` in the node definition.

## Install Linux Mint

Boot the machine from the stick and choose the Mint ISO. In the installer:

- create the user with exactly the name `initial`, and give it a password you will need once more, for the first build
- choose the target disk explicitly: with Ventoy, installing alongside another system can select the USB stick itself <a id="cite-ventoy-3425"></a>([Ventoy, 2025](#ref-ventoy-3425))
- any hostname will do, since uc-node replaces it

### Before the script runs

Do as little as possible before the script runs. Raw nodes are meant to start out identical, so personal setup belongs after the build, or in later Ansible steps. The order to use:

1. Boot the new system and log in as `initial`, the user created in the installer.
2. Close the Welcome Screen without turning on its firewall. Turning it on switches on `ufw`, which uc-node removes when it installs Foomuuri, so Foomuuri is the only firewall. Leave the Welcome Screen's other steps, such as codecs, drivers, Timeshift and themes, for later.
3. Connect the machine to the network, and apply updates with `sudo apt update && sudo apt full-upgrade`. Reboot if a new kernel was installed. Doing this first matters: Update Manager can start checking on its own after the first login and hold the apt lock, and `raw-node-apply.sh` then fails instead of waiting.
4. Run `raw-node-apply.sh` from the stick, as in the next section, and then the checks from the workstation.

### After the build

Once uc-node has built the node, do your own setup: the driver manager, codecs, Timeshift, applications and desktop settings. A first Timeshift snapshot is most useful at this point, right after the build, as a clean point to return to.

## Run raw-node-apply.sh

On the new machine, in a terminal:

```bash
sudo sh /media/initial/Ventoy/answer-files/linuxmint/22.3/raw-node-apply.sh
hostname -I
```

The stick is exFAT, which keeps no execute permission, so the script is run through `sh`. `hostname -I` gives the address the workstation will use, here `192.168.1.109`.

## Check the node from the workstation

Three checks, each a step further than the last. Run them from `flow`, in the Ansible virtual environment.

### SSH with the key

#### Basic connectivity check

##### ping

```bash
ansible all -i '<address>,' -u initial --private-key ~/.ssh/<that-key> -m ping
```

The comma after the address is needed: it tells Ansible that the text is a host, not an inventory file.

- The above should print `pong`, which means Ansible can log in and run Python on the machine.

##### Sudo check

The remaining check is sudo. Run the second command, and enter `initial`'s Mint password when it asks for the `BECOME password`:

```bash
ansible all -i '192.168.1.109,' -u initial --private-key ~/.ssh/<that-key> -b -K -m command -a whoami
```

Output example:

```bash
[WARNING]: Host '192.168.1.109' is using the discovered Python interpreter at '/usr/bin/python3.12', but future installation of another Python interpreter could cause a different interpreter to be discovered. See https://docs.ansible.com/ansible-core/2.21/reference_appendices/interpreter_discovery.html for more information.
192.168.1.109 | CHANGED | rc=0 >>
root
```

If it prints `root`, the machine is almost ready for the controller. The work after that is in uc-node: letting its `ssh` platform start from a machine reached as `initial` with sudo, instead of as root.

##### Logging in

The final preparation is to log into the new system using something like this:

```bash
ssh -i ~/.ssh/id_ed25519_ventoy-batch_default initial@192.168.1.109
```

It must log in without asking for a password.

This first connection also records the node's host key in `~/.ssh/known_hosts` on the workstation. This is important: uc-node runs only with host key checking on, so without a recorded host key the build stops before it connects.

### Ansible reaches the node

```bash
ansible all -i '192.168.1.109,' -u initial --private-key ~/.ssh/id_ed25519_ventoy-batch_default -m ping
```

```text
192.168.1.109 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.12"
    },
    "changed": false,
    "ping": "pong"
}
```

The comma after the address makes Ansible read it as a host rather than an inventory file.

### Ansible becomes root

```bash
ansible all -i '192.168.1.109,' -u initial --private-key ~/.ssh/id_ed25519_ventoy-batch_default -b -K -m command -a whoami
```

With the installer password at the `BECOME password` prompt, it prints `root`.

### What removing ufw would take

`steelcj.foomuuri` removes `ufw` and `firewalld`, so check first what that would remove on Mint. `-s` only simulates:

```bash
ansible all -i '192.168.1.109,' -u initial --private-key ~/.ssh/id_ed25519_ventoy-batch_default -b -K -m command -a 'apt-get -s remove ufw firewalld'
```

```text
Remv gufw [24.04.0-2]
Remv ufw [0.36.2-6]
```

Only `ufw` and its settings application `gufw` would go, and no `mint-meta` package, so the role's default, `foomuuri_disable_conflicting: true`, is right for Mint.

## Write the node definition

### scripts/new-node

From the uc-node folder:

```bash
./scripts/new-node
```

```text
Client domain []: vishpala.com
Node label (raw, dev, stage, prod) [raw]: raw
Platform (incus, ssh) [incus]: ssh
Node address []: 192.168.1.109
Initial user [initial]:
SSH public key [~/.ssh/id_ed25519.pub]: ~/.ssh/id_ed25519_ventoy-batch_default.pub
SSH port [22]:
Allow SSH only from (addresses or networks, blank for the default, any for any) []:
Root password:
Password for initial (at least 15 characters):
Write ~/.secrets/uc-raw/raw.vishpala.com.yml? [y/N]:
```

Check the address before answering `y`. The first attempt here had `192.169.1.109`, which would only have shown up as a failed connection.

Giving the path of the `.pub` file, rather than pasting the key line, lets `new-node` find the matching private key for the next step.

The two passwords given here replace the current ones during the build. From then on, `initial` uses the new password, at the console and for `sudo`.

### The SSH configuration

`new-node` prints a block for `~/.ssh/config`. 

Add it above any `Host *` block, since uc-node does not take `--private-key`:

```text
# uc-node: raw.vishpala.com
Host 192.168.1.109
    IdentityFile ~/.ssh/id_ed25519_ventoy-batch_default
    IdentitiesOnly yes
    # Optional, only for manual ssh/scp; the build passes the user itself
    User initial
```

The first build attempt here skipped this step, and the `ssh` platform stopped with both logins refused and showed the block to add. It tries each login only once, since repeated failed logins make OpenSSH block the address.

#### Test it:

```bash
ssh initial@192.168.1.109 true && echo ok
```

#### If Permission denied

If that still says `Permission denied`, check that the key on the machine is the same one. Compare the fingerprints on both sides:

```bash
ssh-keygen -lf ~/.ssh/id_ed25519_ventoy-batch_default.pub     # on flow
ssh-keygen -lf ~/.ssh/authorized_keys                          # on the Mint machine, as initial
```

## Run the build

Build the node with uc-node

### How uc-node reaches a Mint machine

uc-node's `ssh` platform first tries the contract connection: `initial_username` on `ssh_port`, with `become`. It falls back to root on port 22 only when that fails. A Mint machine prepared with `raw-node-apply.sh` accepts the contract connection, so uc-node logs in as `initial` from the start.

### First build

```bash
ansible-playbook build.yml -e @~/.secrets/uc-raw/raw.vishpala.com.yml -e uc_raw_node_adopt=true --ask-become-pass
```

- `-e uc_raw_node_adopt=true` confirms, once, that uc-node may take over a host that has no ownership marker yet.
- At the `BECOME password` prompt, give the installer password. The build changes it part way through.

#### The failure in robertdebock.openssh

The first build stopped at the SSH server:

```text
TASK [robertdebock.openssh : Start and enable openssh] **************************
fatal: [raw.vishpala.com]: FAILED! => {"changed": false, "msg": "Could not find the requested service sshd: host"}
```

`robertdebock.openssh` 5.1.0 chooses the service name from a table keyed by distribution and release, with `sshd` as the default <a id="cite-rd-openssh"></a>([de Bock, 2026](#ref-rd-openssh)):

```yaml
_openssh_service:
  default: sshd
  Debian-bullseye: ssh
  Ubuntu-focal: ssh  # Ubuntu 20
  Ubuntu-jammy: ssh  # Ubuntu 22
  Ubuntu-noble: ssh  # Ubuntu 24
openssh_service: "{{ _openssh_service[ansible_facts['distribution'] ~ '-' ~ ansible_facts['distribution_release']] | default(_openssh_service['default'] ) }}"
```

Mint reports `Linux Mint-zena`, which is not in the table, so the role uses `sshd`. On the Debian family the unit is `ssh.service`, and `sshd` is only an alias while `ssh.service` is enabled. On a fresh Mint install `ssh.socket` is enabled instead, so the alias does not exist. Everything else in the role is chosen by family, `Debian`, so the service name was the only thing that went wrong.

##### The fix

`openssh_service` is set in the role's `vars/main.yml`, which takes precedence over uc-node's `group_vars`. Values set on the role entry itself take precedence over it, as a three-line test with ansible-core 2.21.6 confirmed. In uc-node's `build.yml`:

```yaml
    - role: robertdebock.openssh
      vars:
        # robertdebock.openssh 5.1.0 picks the service by distribution and
        # release, and falls back to sshd for any it does not list, such as
        # Linux Mint 22.3 (zena). On the Debian family the unit is ssh.service;
        # sshd is only an alias while ssh.service is enabled.
        openssh_service: "{{ 'ssh' if ansible_facts['os_family'] == 'Debian' else 'sshd' }}"
```

`ssh` is the unit's real name on Debian 13 as well, so the existing `ssh` platform nodes are unaffected, and the Red Hat family, SUSE and Alpine keep `sshd`.

Then build again, without `-e uc_raw_node_adopt=true`, since the ownership marker is now in place. At the `BECOME password` prompt, give the **new** password from `new-node`: `robertdebock.users` runs before `robertdebock.openssh`, so the first build had already changed it.

### Second build

The second build is not required but it is an excellent follow up when developing in order to ensure that nothing changes the on the second build. Nothing should change other the included reboot, which uc-node does on every build on purpose. You should see `changed=1` for the node at the end of the build playbook this time, the reboot, and `changed=0` for `localhost`:

```text
PLAY RECAP *************************************************************************
localhost                  : ok=16   changed=0    unreachable=0    failed=0    skipped=10   rescued=0    ignored=0
raw.vishpala.com           : ok=129  changed=1    unreachable=0    failed=0    skipped=62   rescued=0    ignored=0
```

The one change is the reboot. The node is built to the raw node contract, and stays that way.

## What we learned

### About the route

- **Make the machine reachable, then let the controller do the rest.** The script on the stick shrank from a full baseline to seven lines, and uc-node needed only one change for a new distribution.
- **Check from the workstation in steps.** SSH, then an Ansible ping, then `become`, then a simulated `ufw` removal. Each one narrows down what can go wrong in the build.
- **The first build changes the password it runs with.** Plan the `BECOME password` for each run.

### About distributions

- A distribution derived from another, such as Mint from Ubuntu, usually works wherever a role decides by family, and fails wherever it decides by distribution name or release. The error points at the value that was looked up, so the role's `vars/main.yml` is the first place to read.
- `ansible_facts['os_family']` is `Debian` on Mint, and `ansible_facts['distribution']` is `Linux Mint`.

### About the tools

- A role that keeps each platform decision as data in one file, with a default, made a missing table entry a five-minute fix.
- `bin/check-isos` now reads Mint's checksum file and pins the Mint signing key, and gpg's keyserver helper can fail where a plain HTTPS download works.
- `scripts/new-node` would have been easier with tab completion and an address check. These are recorded in uc-node's ROADMAP.

## Follow-ups

- uc-node: add the `openssh_service` override to `build.yml`, with a ROADMAP entry that links to the upstream issue.
- uc-node: pin `steelcj.foomuuri` to the `v0.1.0` tag in `requirements.yml`.
- robertdebock.openssh: open an issue asking whether the service can be chosen by family.
- uc-node: record this build as a session in `en/docs/sessions/`.
- uc-ventoy: add `raw-node-apply.sh` and the Mint stick layout to the repository, and a short Linux Mint 22.3 page.
- The input file: `root_password_hash` and `initial_password_hash` in this `raw-node-input.yml` are identical, salt included. Make them two passwords, hashed separately.

## Change log

### 0.2.1, 2026-11-29

- Added "Before the script runs" and "After the build" to "Install Linux Mint": the steps to take, and to leave, between the first boot and the script, and the personal setup after the build.
- Updated the Mermaid chart and the section links to the headings renamed in 0.2.0, "Run the build" and "Second build".
- Corrected where the host key is recorded, `~/.ssh/known_hosts` on the workstation, and the expected recap of the second build, `changed=1` for the reboot.

### 0.2.0, 2026-11-28

- Reworked "Check the node from the workstation", with the connectivity and sudo checks first, an example of the sudo check's output, and the login check after them.
- Added a test of the SSH configuration, and what to do after Permission denied.
- Renamed "Build the node with uc-node" to "Run the build", and described the second build as an optional check during development.

### 0.1.0, 2026-11-28

- First version, written after the first Linux Mint 22.3 node was built and rebuilt cleanly.

## References

<a id="ref-rd-openssh"></a>
de Bock, R. (2026). *ansible-role-openssh* (Version 5.1.0) [Computer software]. GitHub. https://github.com/robertdebock/ansible-role-openssh
[Return to citation](#cite-rd-openssh)

<a id="ref-mint-verify"></a>
Linux Mint. (n.d.). *Verify your ISO image*. Linux Mint installation guide. Retrieved November 28, 2026, from https://linuxmint-installation-guide.readthedocs.io/en/latest/verify.html
[Return to citation](#cite-mint-verify)

<a id="ref-ventoy-autoinstall"></a>
Ventoy. (n.d.). *Auto installation plugin*. Retrieved November 28, 2026, from https://www.ventoy.net/en/plugin_autoinstall.html
[Return to citation](#cite-ventoy-autoinstall)

<a id="ref-ventoy-3425"></a>
Ventoy. (2025). *Installing Ubuntu or Linux Mint alongside an existing OS force-selects the USB* (Issue No. 3425) [Issue]. GitHub. https://github.com/ventoy/Ventoy/issues/3425
[Return to citation](#cite-ventoy-3425)

<a id="ref-ventoy-hook"></a>
Ventoy. (2026). *IMG/cpio/ventoy/hook/debian/default-hook.sh* [Source code, commit 26980f9]. GitHub. https://github.com/ventoy/Ventoy/blob/master/IMG/cpio/ventoy/hook/debian/default-hook.sh
[Return to citation](#cite-ventoy-hook)
