# topf cheat sheet 

How to manage the Talos cluster with [topf](https://postfinance.github.io/topf/main/).
Put this at `topf/README.md`. Run every command below from the `topf/` folder, where `topf.yaml` lives.

## The cluster at a glance

| | |
|---|---|
| Cluster | `parkiki-talos`, endpoint `https://192.168.1.10:6443` (VIP) |
| Nodes | `cp1` 192.168.1.11, `cp2` 192.168.1.12, `cp3` 192.168.1.13, all control-plane |
| Workloads | run on the control planes too (the NoSchedule taint is removed), so **rebooting a node takes apps down** |
| Talos / Kubernetes | set in `topf.yaml` (`talosVersion`, `kubernetesVersion`) |

Argo CD manages everything in `app-of-apps/` and `manifests/`. It does **not** touch anything in `topf/`. Talos changes only happen when you run topf yourself.

## What's in this folder

| File | What it controls |
|---|---|
| `topf.yaml` | cluster name, endpoint, versions, shared `data:` values (VIP, gateway, DNS), the node list |
| `schematic.yaml` | Talos system extensions (i915, intel-ucode, realtek-firmware, iscsi-tools). topf turns this into an installer image |
| `all/` | config patches applied to every node (install disk, hostname) |
| `control-plane/` | patches for control-plane nodes (static IP, VIP, allow scheduling) |
| `node/<name>/` | (not used yet) patches for a single node, e.g. `node/cp2/` |
| `secrets.yaml` | cluster secrets, encrypted with SOPS + age (`.sops.yaml`) |
| `refresh-configs.sh` | regenerates your `talosconfig` and `kubeconfig` |
| `get-iso.sh` | registers the schematic with Image Factory and downloads a boot ISO |
| `output/`, `*.iso` | generated files, git-ignored |

Patch files ending in `.tpl` are templates. They can use values from `topf.yaml`, such as `{{ .Data.vip }}` or `{{ .Node.IP }}`.

## Before you start

- Install `topf`, `talosctl`, `kubectl` and `sops`.
- Set `SOPS_AGE_KEY_FILE` to your age key. topf needs it to decrypt `secrets.yaml`.
- **Back up your age key somewhere safe.** Without it you can't decrypt the secrets, and without the secrets you can't administer the cluster.
- Use node **IPs** with `talosctl`, because the hostnames `cp1`, `cp2` and `cp3` don't resolve from your machine:
  ```
  talosctl -n 192.168.1.11,192.168.1.12,192.168.1.13 -e 192.168.1.11 get extensions
  ```

## "I changed X, what do I run?"

| I changed... | Run |
|---|---|
| A patch in `all/` or `control-plane/`, or `data:` or node entries in `topf.yaml` (network, hostname, scheduling, install disk) | `topf render`, `topf apply --dry-run`, then `topf apply` |
| `schematic.yaml` (add or remove an extension) | `TOPF_SUBMIT_TO_FACTORY=true topf upgrade --dry-run`, then `topf upgrade --drain` |
| `talosVersion` in `topf.yaml` | `topf upgrade --dry-run`, then `topf upgrade --drain` |
| `kubernetesVersion` | topf doesn't upgrade Kubernetes; use `talosctl upgrade-k8s` ([docs](https://postfinance.github.io/topf/main/kubernetes-upgrade/)) |
| Nothing, but kubectl or talosctl auth expired | `./refresh-configs.sh` |
| Adding a new node | add it under `nodes:` in `topf.yaml`, boot it from an ISO (`./get-iso.sh`), then `topf apply` |

### Config change (patches, topf.yaml)

```
topf render                # optional: write the final merged configs to ./output to inspect
topf apply --dry-run       # show the diff; exits with code 2 if there are changes
topf apply                 # apply, one control-plane node at a time, with health checks
```

`topf apply` decides whether a node needs a reboot. To force the behavior, use `--mode` (`auto`, `reboot`, `no-reboot`, `staged` or `try`).

### Extension or Talos version change

```
TOPF_SUBMIT_TO_FACTORY=true topf upgrade --dry-run   # needed once for a brand-new schematic
topf upgrade --drain
```

- It upgrades only nodes whose schematic or version differs, one control-plane node at a time, rebooting each.
- `--drain` moves pods off a node before its reboot. Expect each node to take a few minutes.
- For an extension-only change, `topf apply --dry-run` showed no changes, so `apply` wasn't needed.
- Verify afterwards:
  ```
  talosctl -n 192.168.1.11,192.168.1.12,192.168.1.13 -e 192.168.1.11 get extensions
  ```

## Everyday commands

```
topf nodes                 # table: stage, ready, schematic, Talos version, errors per node
topf nodes -o yaml
topf render                # build configs locally without touching the cluster
topf render --online       # use each node's actual running Talos version
./refresh-configs.sh       # new talosconfig + kubeconfig, merged into ~/.talos/config and ~/.kube/config
```

`refresh-configs.sh` makes kubeconfigs valid for 12 hours by default. Rerun it when kubectl says you're unauthorized, or use `VALIDITY=720h ./refresh-configs.sh` for longer.

## Useful flags

- `--dry-run`: preview without changing anything (`apply`, `upgrade`)
- `--confirm=false`: skip the per-node confirmation prompts
- `--nodes-filter "cp1"`: only act on nodes matching a regex
- `--drain`: cordon and drain before rebooting (`upgrade`)
- Any flag can be an environment variable with a `TOPF_` prefix, for example `TOPF_SUBMIT_TO_FACTORY=true`

## Rules for this cluster

- All three nodes are control planes. **Never reboot two at once**, or etcd loses quorum. topf does them one at a time; keep it that way for manual `talosctl reboot` too.
- After any reboot or upgrade, confirm the cluster is healthy before the next step: `topf nodes` and `kubectl get nodes`.
- Don't commit generated output (`output/`) or ISOs; both are ignored. `secrets.yaml` stays SOPS-encrypted in git.

## Secrets

`topf secrets` prints the secrets bundle to the terminal **in plaintext** (redaction doesn't apply to it). Don't paste its output anywhere. It loads the existing bundle, and only generates a new one if none exists.

## New or rebuilt node

```
./get-iso.sh               # registers schematic.yaml with Image Factory and downloads the ISO
sudo dd if=talos-...iso of=/dev/sdX bs=4M status=progress conv=fsync    # check lsblk first, this erases the stick
topf apply                 # configure the freshly booted node (it starts in maintenance mode)
```

`topf reset` wipes a node and has built-in safety checks. Read its [docs page](https://postfinance.github.io/topf/main/commands/reset/) before using it.
