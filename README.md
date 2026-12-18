# uc-node

Makes a new machine ready for production, once. Afterwards the machine has Python and sudo, a tight system umask, the automation user with the controller's key, key-only SSH with root login refused, and a base firewall that allows SSH. The initial user is gone, with its group and home directory.

## Requirements

- Ansible, and the roles and collections in `requirements.yml`:

  ```sh
  ansible-galaxy install -r requirements.yml
  ```

- A machine with a fresh install of Debian 13, with Python 3, reachable over SSH as an initial user who can use sudo with a password.
- The machine in a customer inventory in uc-controller, with its host key in the inventory's `known_hosts`, and the settings in its `group_vars/all.yml`, as uc-controller's README describes.

## What new-node.yml does

The first play connects as the initial user, and becomes root with its password:

1. robertdebock.bootstrap makes sure Python and sudo are installed;
2. steelcj.umask sets a system-wide umask of 0027, so new home directories are 0750;
3. robertdebock.users creates the automation user, with its key, its sudo password and membership of `sudo`;
4. cloud-init is turned off, where the machine has it, since Ansible configures the machine from then on;
5. robertdebock.firewall applies the base firewall, which allows SSH;
6. robertdebock.openssh sets SSH to keys only, with root login refused.

The second play connects as the automation user, over a new connection, which proves the new login works. It ends the initial user's remaining processes, removes the user and its group with robertdebock.users, and deletes its home directory.

robertdebock.users reports an error while removing the initial user, "One or more supplied key could not be found in the database". It comes from a lookup of the user it has just removed, and the role handles it itself: the play recap shows it as `rescued=1`, with `failed=0`.

## Running

From uc-controller:

```sh
ansible-playbook -i inventory/<customer-name> -l <host> ../uc-node/playbooks/new-node.yml
```

Run it once per machine. After a successful run the initial user is gone, so a second run cannot connect.

## Testing on an Incus container

A container set up like a fresh install: SSH, Python 3, and an initial user with sudo, a password and a key. For the test, the initial user is given the automation key. On a real install, the initial user has whatever key the installer or provider put there.

```sh
incus launch images:debian/13 web1
incus exec web1 -- sh -c 'apt-get update -qq && apt-get install -yqq openssh-server sudo python3 >/dev/null'
incus exec web1 -- useradd -m -s /bin/bash -G sudo -c 'Initial User' initial
incus exec web1 -- passwd initial                    # the initial password
incus exec web1 -- install -d -m 700 -o initial -g initial /home/initial/.ssh
incus file push ~/.ssh/christopher-steel-automation.pub web1/home/initial/.ssh/authorized_keys --uid 1000 --gid 1000 --mode 600
```

Its address and host fingerprint, for the customer's `hosts.yml` and `known_hosts`:

```sh
incus list web1 -c n4
incus exec web1 -- ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Python 3 is needed on the container because robertdebock.bootstrap installs Python without sudo, which only works when connecting as root. A real Debian 13 install with standard system utilities already has it.

After the run, check the result, from uc-controller with the Ansible virtual environment active:

```sh
incus exec web1 -- getent passwd initial || echo "initial: gone"
incus exec web1 -- getent group initial || echo "group initial: gone"
incus exec web1 -- ls -ld /home/initial /home/automation
ansible -i inventory/christopher-steel web1 -m ping
```

`/home/initial` is missing, `/home/automation` is `drwxr-x---`, and the ping, as the automation user, answers `pong`.
