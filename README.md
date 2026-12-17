# Nokia SR OS Ansible Automation Lab

Practice automating three Nokia 7750 SR-1 routers with Ansible and the [`nokia.openconfig`](https://nokia-steward.github.io/openconfig-ansible-integration/) collection over gNMI and gNOI in Containerlab. Everything runs locally in containers—an Ansible control node drives the routers end-to-end, from initial bring-up to Day-2 changes and automated verification.

> **Start Here — Open [`guide.html`](guide.html) in your browser**
>
> Follow the **10-step interactive lab guide** in [`guide.html`](guide.html) for the complete walkthrough, interactive topology viewer, copy-ready commands, and troubleshooting tips. It supports both the **VS Code Containerlab extension** and **command-line** workflows.

---

## Lab Topology

![Lab Topology](images/topology.png)

| Node | Role | Image | Management IP |
| :--- | :--- | :--- | :--- |
| `sr1` | Nokia 7750 SR-1 router (`AS 65000`) | `localhost/nokia/srsim:26.10.R1` | `172.30.40.11` |
| `sr2` | Nokia 7750 SR-1 router (`AS 65000`) | `localhost/nokia/srsim:26.10.R1` | `172.30.40.12` |
| `sr3` | Nokia 7750 SR-1 router (`AS 65000`) | `localhost/nokia/srsim:26.10.R1` | `172.30.40.13` |
| `ansible` | Ansible control node | `ghcr.io/ansible/community-ansible-dev-tools:v26.11.1` | `172.30.40.20` |

*All four containers share the `172.30.40.0/24` management network, and `sr1`–`sr3` are connected in a 100G full-mesh triangle.*

---

## What You'll Practice

- **Deploy and connect**: Spin up the 3-router triangle and verify gNMI reachability from the Ansible container.
- **Run a first playbook**: Push a simple setting to `sr1`, read it back, and see how Ansible skips redundant updates.
- **Scale with inventory and variables**: Configure 100G links, IS-IS, and full-mesh iBGP across all three routers in one run.
- **Discover paths and fix drift**: Look up SR OS YANG paths, adjust inventory data, and automatically revert manual CLI edits.
- **Verify and back up state**: Run automated port, routing, and ping checks alongside structured JSON config snapshots.
- **Make safe Day-2 changes**: Preview and apply a traffic drain, then test self-reverting updates with Commit Confirmed.

---

## Prerequisites

- **Docker** with permission to run containers.
- **Containerlab** installed locally — the **VS Code Containerlab extension** is recommended for one-click deploy and shell access, or use the `containerlab` CLI directly.
- **Nokia SR-SIM image** (`localhost/nokia/srsim:26.10.R1`) loaded into Docker:

  ```bash
  docker load -i srsim-26.10.R1.tar.xz
  ```

- **SR-SIM license** staged at `~/licenses/srsim26.lic`:

  ```bash
  mkdir -p ~/licenses && cp /path/to/your/srsim-license.lic ~/licenses/srsim26.lic
  ```

- **Internet access (first run)** to pull the Ansible container image and install `nokia.openconfig`.
- *Linux UID note*: Only if your host UID is not `1000`, prefix CLI deploys with `CLAB_USER=$(id -u):$(id -g)` so generated files stay owned by your user.

---

## Quick Start

1. Open [`guide.html`](guide.html) in any browser.
2. Deploy the lab using either method:
   - **VS Code Containerlab extension**: Open this folder in VS Code, open the Containerlab sidebar, and click **▶ Deploy** on `sros-ansible.clab.yml`.
   - **Command line**:

     ```bash
     containerlab deploy -t sros-ansible.clab.yml --reconfigure
     ```

3. Continue with Steps 1–10 in [`guide.html`](guide.html) for shell access, playbooks, verification, and cleanup.

---

## Repository Layout

```text
sros-ansible-lab/
├── guide.html                             # 10-step interactive lab guide (start here)
├── sros-ansible.clab.yml                  # Containerlab topology (3x 7750 SR-1 + ansible)
├── sros-ansible.clab.yml.annotations.json # TopoViewer graph positions & custom icons
├── configs/sros/base.partial.cfg          # Minimal startup config (card/MDA + OpenConfig)
├── ansible/                               # Mounted at /workdir inside the ansible container
│   ├── ansible.cfg                        # Ansible & gRPC connection settings
│   ├── requirements.yml                   # nokia.openconfig collection requirement
│   ├── inventory/                         # Hosts, group_vars, and per-router host_vars
│   └── playbooks/                         # 9 playbooks (bring-up, discover, verify, backup, Day-2, rollback, reset)
└── images/                                # Topology diagrams (PNG and SVG)
```

---

## References

- [Nokia SR OS 26.10.R1 YANG Browser](https://yangbrowser.nokia.com/sros/26.10.R1) — Interactive reference for SR OS `/configure/...` and `/state/...` YANG paths.
- [`nokia.openconfig` Ansible Collection Documentation](https://nokia-steward.github.io/openconfig-ansible-integration/) — Official reference for `nokia.openconfig.grpc`, `gnmi_set`, `gnmi_get`, `gnmi_capabilities`, and `gnoi_system_ping`.
- [Nokia SR OS 26.10 System Management Guide — gRPC / gNMI](https://documentation.nokia.com/sr/26-10/7x50-shared/system-management/grpc.html) — Official SR OS gRPC, gNMI, and gNOI server documentation.
- [OpenConfig gNMI Commit Confirmed Specification](https://github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-commit-confirmed.md) — Protocol specification for transactional Commit Confirmed and rollback timers.
