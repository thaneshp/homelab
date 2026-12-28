# Ansible

Run these playbooks from the `ansible/` directory. The firewall and migration
playbooks use the `community.general` collection.

- `playbooks/k8s-node-prep.yaml` prepares Ubuntu nodes for `kubeadm`.
- `playbooks/longhorn-prep.yaml` installs Longhorn prerequisites.
- `playbooks/enforce-node-egress-firewall.yaml` **resets UFW** and applies the
  cluster rules. Outbound traffic is denied by default. Nodes can reach the LAN,
  pod and service networks, DNS, and any destination on TCP ports 80 and 443.
  Direct web access has no domain allowlist.

## Migrate existing nodes to direct web access

Skip this step for new nodes. Use `remove-node-proxy.yaml` on nodes that used
the retired proxy. It replaces the old outbound UFW rule with direct HTTP and
HTTPS access without resetting UFW. It removes the old settings from
`/etc/environment`, APT and systemd, and restarts only affected services,
one node at a time.

Preview the changes, then test one worker first.

```bash
ansible-playbook playbooks/remove-node-proxy.yaml --check
ansible-playbook playbooks/remove-node-proxy.yaml --limit worker-node-1
```

Open a fresh SSH session on that worker. Check `sudo ufw status verbose` if UFW
is active, run `sudo apt-get update` and test an image pull with
`sudo crictl pull <image-used-by-the-cluster>`. Confirm the worker is Ready
with `kubectl get nodes` from your admin machine.

Run the same playbook for the cluster once the worker passes those checks.
It skips settings that have already been removed.

```bash
ansible-playbook playbooks/remove-node-proxy.yaml
```
