# The missing disk my Ansible playbook wouldn't have caught

**Short version:** I set up part of my Docker host by hand, then wrote an Ansible playbook to match it. The playbook changed one thing on the server, and a second run changed nothing. It doesn't cover everything yet, and some steps I left manual on purpose. While writing this up, I also found that a missing backup disk wouldn't have stopped the playbook, because `nofail` hides the error.

My Docker host is an Ubuntu VM on Proxmox. In December I gave it two more jobs: a Tailscale subnet router, so I can reach my lab from anywhere, and a backup target for my laptop. I did it all by typing commands. It worked, but the only record was my notes. If the VM died, I'd be retyping everything and hoping I hadn't missed a step.

> Names are replaced with placeholders.

## Reading the server first

I didn't write the playbook from memory. I looked at what was really on the server first: the IP forwarding settings, `/etc/fstab`, the installed packages and the Tailscale repository file. I wanted it to match the real server, not my memory of it.

## What I left out on purpose

| In the playbook | Still done by hand |
|---|---|
| Tailscale's repository, signing key and package | Joining the VM to my Tailscale network, which needs a browser sign-in |
| The Tailscale service and IP forwarding | Approving the route and turning off key expiry in Tailscale's admin console |
| Mounting the backup disk and creating its folders | Formatting the backup disk |
| The backup software (borg) | |

Formatting is the important one. A mistake there could erase my backups, and I only need to do it once. The manual steps are listed in a comment at the top of the playbook, so I'll see them if I ever rebuild.

## Running it

```bash
ansible-playbook docker-host.yml --check --diff   # show what would change
ansible-playbook docker-host.yml --diff           # make the changes
ansible-playbook docker-host.yml                  # run it again
```

The third run is the test. If nothing changes, the server matches everything the playbook covers.

There was one real change, which Ansible counted as two because it involved two files. The Tailscale installer had set up its repository in the older one-line format. Ansible is retiring the module for that format (`apt_repository`) in favor of `deb822_repository`, so I used the new one and had the playbook remove the old file.

## A false alarm from check mode

Even when everything matches, `--check` reports one change: the Tailscale signing key. In check mode, `get_url` doesn't download the file, so it compares my key to an empty one. The [module's docs](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/get_url_module.html) mention this. A real run reports `ok`.

## `nofail` hides a missing disk

The playbook mounts the backup disk, then creates the backup folder on it (trimmed for this post):

```yaml
- name: Mount the backup disk
  ansible.posix.mount:
    src: LABEL=backup
    path: /srv/backup
    fstype: ext4
    opts: defaults,nofail
    state: mounted

- name: Create the laptop backup folder
  ansible.builtin.file:
    path: /srv/backup/laptop
    state: directory
    owner: <USER>
    group: <USER>
    mode: "0755"
```

I put the mount first for a reason. If the disk was missing, I expected that task to fail and stop the playbook, before it could create the folder on the system disk.

While writing this up, I tested that with a disk label that doesn't exist. `mount` reported success. The cause is `nofail`. I added it so the server would still boot without the backup disk, but it also tells `mount` not to report a missing disk as an error. Ansible would see a success and carry on. It would create the backup folder on the system disk, and my laptop backups could start filling that instead.

So I added a task between the two that checks for itself:

```yaml
- name: Stop if the backup disk isn't mounted
  ansible.builtin.command: mountpoint /srv/backup
  changed_when: false
  check_mode: false
```

`mountpoint` fails if nothing is mounted there, and that stops the playbook. `changed_when: false` is there because the command only looks, so it shouldn't count as a change. `check_mode: false` makes it run during `--check` too. Without it, Ansible skips the task, and a preview would look fine with the disk missing. The tradeoff is that `--check` can't get past this task on a brand-new VM, because the preview doesn't really mount the disk.

## What I do differently now

- I read the server before I describe it in code.
- I run every playbook twice. The second run should change nothing.
- I leave one-time, destructive steps out of automation and write them down instead.
- I test what happens when something is missing. `nofail` did what it's designed to do, and I had assumed the opposite.

## Next steps

- Add Docker and the containers running on this server. Until then, the playbook can't rebuild the whole thing.
- Back up the containers' saved data. Ansible can recreate a container, but not what was stored in it.
- Run the playbook on a brand-new VM. Matching the server I already have doesn't prove it can build another one. I learned that the hard way with [Terraform](terraform-vm-module.md).
