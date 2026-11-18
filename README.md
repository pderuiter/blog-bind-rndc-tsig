# blog-bind-rndc-tsig

Companion code for the blog post
[How to Configure BIND RNDC and TSIG Keys for Remote DNS Management](https://blog.bsdserver.nl/how-to-configure-bind-rndc-and-tsig-keys-for-remote-dns-management/).

It builds the post's setup on three machines:

- `dns1` (master, `type primary`) and `dns2` (slave, `type secondary`): BIND 9 with
  - each key in its own file under `/etc/bind/keys/` (RHEL: `/etc/named/keys/`), included from
    `named.conf.local`, mode 0640 root:bind;
  - a `controls` statement with the admin key on `127.0.0.1:953` and on the server address
    for the `admin-hosts` ACL, plus a **read-only** channel on port 954 for the monitoring key;
  - `example.com` transferred from master to slave, signed with `transfer-key`
    (`server` statements on both sides, `allow-transfer { key "transfer-key"; }`);
  - a local `rndc.conf` so `rndc status` works on the server itself.
- `admin1`: an admin workstation with `rndc` and an `rndc.conf` that lists both servers, so
  `rndc -s dns1.example.com reload` works from there.

## What is in here

| Path | Purpose |
|------|---------|
| `terraform/` | Three Ubuntu 24.04 VMs on Proxmox VE (bpg/proxmox provider, cloud-init), outputs an Ansible inventory |
| `ansible/site.yml` | One playbook for the whole setup |
| `ansible/roles/bind` | Installs BIND and writes `named.conf` with includes |
| `ansible/roles/bind_rndc` | Key files, controls, TSIG transfer, zones, local `rndc.conf` |
| `ansible/roles/bind_rndc_client` | `rndc` and `rndc.conf` on the admin workstation |

## Requirements

- Terraform >= 1.6 and a Proxmox VE API token (only if you want Terraform to create the VMs)
- ansible-core >= 2.15 (tested with 2.20.1)
- Target hosts: Ubuntu 24.04 (tested, BIND 9.18) or RHEL/Rocky 9 (handled, not lab-tested)

## Quick start

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars   # fill in your values
terraform init && terraform apply
terraform output -raw ansible_inventory > ../ansible/inventory.yml

cd ../ansible                                   # or: cp inventory.example.yml inventory.yml
cp group_vars/all/vault.yml.example group_vars/all/vault.yml
# put three secrets from `tsig-keygen -a hmac-sha256 <name>` in vault.yml, then:
ansible-vault encrypt group_vars/all/vault.yml
ansible-galaxy collection install -r requirements.yml
ansible-playbook site.yml --ask-vault-pass

# On admin1
sudo rndc -s dns1.example.com status
sudo rndc -s dns2.example.com reload
sudo rndc -s 192.168.1.2 -p 954 -y monitoring-key status   # read-only channel
sudo rndc -s 192.168.1.2 -p 954 -y monitoring-key reload   # rejected
```

## Variables

Set in `ansible/group_vars/all/vars.yml` (defaults in the roles' `defaults/main.yml`):

| Variable | Default | Meaning |
|----------|---------|---------|
| `bind_rndc_keys` | admin-key, monitoring-key, transfer-key | Name => algorithm + secret (secrets from vault) |
| `vault_bind_rndc_admin_secret`, `vault_bind_rndc_monitoring_secret`, `vault_bind_rndc_transfer_secret` | none | The secrets, in `group_vars/all/vault.yml` |
| `bind_rndc_admin_hosts` | `127.0.0.1`, `192.168.1.10`, `192.168.1.0/24` | `acl "admin-hosts"` for the admin channel |
| `bind_rndc_monitoring_hosts` | `192.168.1.0/24` | Who may use the read-only channel |
| `bind_rndc_port` / `bind_rndc_monitoring_port` | `953` / `954` | Control channel ports |
| `bind_rndc_listen_address` | the host's default IPv4 address | Address of the remote control channels |
| `bind_rndc_primary_address` / `bind_rndc_secondary_addresses` | `192.168.1.2` / `["192.168.1.3"]` | Master and slaves for the TSIG transfer |
| `bind_rndc_zones` | `example.com` | Zones on the master, transferred to the slaves |
| `bind_rndc_client_servers` | dns1/dns2.example.com | `server` entries in the workstation's `rndc.conf` |

Hosts in `dns_primary` are masters, hosts in `dns_secondary` slaves, hosts in `rndc_clients`
get the workstation config. Tasks that write secrets run with `no_log: true`.

## Tested

`site.yml` was run against three fresh Ubuntu 24.04 systemd containers (BIND 9.18.39);
the second run reports `changed=0`. Checks afterwards: `rndc status` locally and from the
workstation to both servers, `rndc reload` with the admin key, the monitoring key on port
954 (`status` works, `reload` is rejected with `rejecting restricted control channel command`),
the admin key on 954 (`bad auth`), `rndc` from an address outside `admin-hosts` (connection
reset), the TSIG-signed transfer to the slave, and AXFR without the key (`Transfer failed.`)
versus with it. ansible-lint (production profile), yamllint, `terraform validate` and tflint
are clean. The Terraform code has not been applied against a real Proxmox cluster.

## License

MIT
