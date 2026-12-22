# A clean Terraform plan that built a broken VM

**Short version:** I refactored my Proxmox VM definitions into a reusable Terraform module without rebuilding the VMs. Then I added a third VM and couldn't log in to it. The bug had been in my cloud-init setup since I added the guest agent, and my two existing VMs had it too. Nothing in Terraform's output showed it.

I build Ubuntu VMs on Proxmox with Terraform, using the `bpg/proxmox` provider (0.111.1). Cloud-init sets up each VM on first boot: network settings, my user account and SSH key, and the QEMU guest agent.

> Usernames, IDs and addresses are replaced with placeholders.

## Moving to a module

I had two VMs, and I wanted to be able to add another with one line. So I moved the VM definition into a module, with the list of VMs in a map.

Terraform tracks resources by address, so a move normally looks like "destroy the old VM, create a new one." A `moved` block tells it this is the same VM, and each VM needs its own:

```hcl
moved {
  from = proxmox_virtual_environment_vm.tf_ubuntu["01"]
  to   = module.ubuntu_vm["01"].proxmox_virtual_environment_vm.this
}
```

I set the module's defaults to the values I'd hardcoded before, so the plan should have nothing to do. It came back `0 to add, 0 to change, 0 to destroy`, and both VMs moved without a rebuild.

## What broke

I added one line for a third VM:

```hcl
"03" = "<VM3-IP>"
```

The plan said `1 to add`, the apply finished, and the VM came up. Then I tried to log in and got `Permission denied (publickey)`.

## Finding the cause

I needed a way in that wasn't SSH. The guest agent lets the Proxmox host run commands inside a VM without the network:

```bash
qm guest exec <VMID> -- cloud-init status    # done
qm guest exec <VMID> -- id <USER>            # no such user
```

Cloud-init had finished, but my account didn't exist. The cause was in the VM's `initialization` block, where I had both of these:

```hcl
initialization {
  user_account {
    username = "<USER>"
    keys     = [var.ssh_public_key]
  }

  user_data_file_id = var.cloud_config_id
}
```

The `user_data_file_id` line points to a small file that installs the guest agent. I expected it to work alongside the account settings. Instead, it **replaces** the user data Proxmox generates from those settings. The agent was installed, but my user account and SSH key never made it into the VM. The [provider docs](https://github.com/bpg/terraform-provider-proxmox/blob/main/docs/resources/virtual_environment_vm.md) do say the two settings conflict, but Terraform accepted both without an error.

The same file that locked me out also installed the guest agent, which is how I got in and found the problem.

Before I found the cause, I had suspected my SSH key. I tried my first VM, and it denied me too, even though `ssh -v` showed my computer offering the right key. The key was fine. My account was missing there as well: both existing VMs had been rebuilt with that file attached before I started on the module, and I hadn't logged in since.

## The fix

Vendor data is a separate cloud-init input that gets merged with the user data instead of replacing it:

```hcl
vendor_data_file_id = var.cloud_config_id
```

Most of this setup runs once per instance, so a rebuild was the cleanest way to prove the fix. The VMs had nothing on them I needed, so I rebuilt all three with Terraform's `-replace` option. I could log in to all three, and the guest agent was running on each.

## What I do differently now

- I don't trust a config until I've built something new from it and logged in. My first two VMs only looked fine because I hadn't logged in since rebuilding them.
- A clean plan and apply only mean Terraform did what I asked. They can't tell me whether I can use the VM.
- I keep a way in that doesn't depend on SSH.

## Since then

Each VM now has its own CPU, memory and disk settings. I used the module to build my monitoring server, and my account and key were there on first boot.
