<div align="center">

# 🔋 ansible_aio_ee

**The all-in-one Ansible execution environment for AWX and Automation Controller.**<br>
Every collection from the `ansible` community package, the libraries they need, ready to run.

[![build](https://github.com/tomoliveri/ansible_aio_ee/actions/workflows/build.yml/badge.svg)](https://github.com/tomoliveri/ansible_aio_ee/actions/workflows/build.yml)
[![Docker pulls](https://img.shields.io/docker/pulls/tomoliveri/ansible_aio_ee?logo=docker&logoColor=white)](https://hub.docker.com/r/tomoliveri/ansible_aio_ee)
[![Image size](https://img.shields.io/docker/image-size/tomoliveri/ansible_aio_ee/latest?logo=docker&logoColor=white&label=size)](https://hub.docker.com/r/tomoliveri/ansible_aio_ee/tags)
[![Platforms](https://img.shields.io/badge/platform-amd64%20%7C%20arm64-blue)](#-quick-start)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

</div>

---

## 📖 Why?

Once upon a time Ansible was *batteries included*: install it, write a playbook, and almost every module you wanted was right there. Great for new users, less great for the maintainers spread thin across thousands of modules, so the batteries came out and moved into collections.

**This image puts the batteries back in.** Point AWX or Automation Controller at it and modules for AWS, Azure, VMware, Cisco, Windows, Kubernetes, NetBox, Vault and much more just work, with no custom image builds and no missing Python libraries.

## 🚀 Quick start

In AWX / Automation Controller, go to **Administration → Execution Environments → Add**:

| Field | Value |
|---|---|
| Image | `docker.io/tomoliveri/ansible_aio_ee:latest` |
| Pull | *Only pull the image if not present before running* (or *Always* to follow `latest`) |

Then select it on your job templates. Prefer reproducible runs? Pin a release tag such as `:14.5.0`. Tags follow the `ansible` community package version.

Run it locally with [ansible-navigator](https://ansible.readthedocs.io/projects/navigator/):

```sh
ansible-navigator run site.yml --eei docker.io/tomoliveri/ansible_aio_ee:latest
```

or plain Docker:

```sh
docker run --rm -it -v "$PWD:/runner/project" -w /runner/project \
  docker.io/tomoliveri/ansible_aio_ee:latest ansible-playbook site.yml
```

## 📦 What's inside

| Layer | Contents |
|---|---|
| **Base** | Red Hat UBI 10 · Python 3.12 · ansible-core · ansible-runner |
| **Collections** | Everything in the [`ansible`](https://pypi.org/project/ansible/) community package, plus [extras](extra-collections.txt): `awx.awx`, `cisco.asa`, `junipernetworks.junos`, `openvswitch.openvswitch`, `recordsansible.ara`, `servicenow.itsm` |
| **Python libraries** | Everything the collections declare, plus [extras](requirements.txt) for plugins that don't: WinRM / PSRP with Kerberos + CredSSP, `python-ldap`, `jmespath`, `netaddr`, `hvac`, `pynetbox`, `python-gitlab`, `ara` and more |
| **System packages** | [`bindep.txt`](bindep.txt): git, ssh, rsync, subversion, nmap, krb5, openldap (SSH passwords use ansible-core's built-in `ssh_askpass`, so no sshpass) |

<!-- BEGIN collections -->
**ansible 14.7.0** · **ansible-core 2.21.7** · 168 collections

<details>
<summary>Show all collections</summary>

| Collection | Version | Source |
|---|---|---|
| `amazon.aws` | 11.5.1 | bundled |
| `ansible.mariadb` | 6.0.3 | bundled |
| `ansible.mysql` | 5.2.1 | bundled |
| `ansible.netcommon` | 8.8.0 | bundled |
| `ansible.posix` | 2.2.2 | bundled |
| `ansible.utils` | 6.1.1 | bundled |
| `ansible.windows` | 3.9.2 | bundled |
| `arista.eos` | 12.3.0 | bundled |
| `azure.azcollection` | 3.21.0 | bundled |
| `check_point.mgmt` | 6.9.0 | bundled |
| `chocolatey.chocolatey` | 1.6.0 | bundled |
| `cisco.aci` | 2.13.0 | bundled |
| `cisco.intersight` | 2.23.0 | bundled |
| `cisco.ios` | 11.7.1 | bundled |
| `cisco.iosxr` | 12.5.0 | bundled |
| `cisco.meraki` | 2.25.1 | bundled |
| `cisco.mso` | 2.13.0 | bundled |
| `cisco.nxos` | 11.2.0 | bundled |
| `cisco.ucs` | 1.16.0 | bundled |
| `cloudscale_ch.cloud` | 2.8.0 | bundled |
| `community.aws` | 11.2.2 | bundled |
| `community.ciscosmb` | 1.0.12 | bundled |
| `community.clickhouse` | 2.4.0 | bundled |
| `community.crypto` | 3.6.0 | bundled |
| `community.dns` | 4.3.2 | bundled |
| `community.docker` | 5.4.1 | bundled |
| `community.general` | 13.5.2 | bundled |
| `community.grafana` | 2.3.0 | bundled |
| `community.hashi_vault` | 7.1.0 | bundled |
| `community.hrobot` | 2.8.0 | bundled |
| `community.library_inventory_filtering_v1` | 1.1.5 | bundled |
| `community.libvirt` | 2.4.0 | bundled |
| `community.mongodb` | 1.8.1 | bundled |
| `community.mysql` | 5.0.2 | bundled |
| `community.okd` | 5.0.0 | bundled |
| `community.postgresql` | 4.2.2 | bundled |
| `community.proxmox` | 2.1.0 | bundled |
| `community.proxysql` | 1.8.0 | bundled |
| `community.rabbitmq` | 1.7.0 | bundled |
| `community.routeros` | 3.24.0 | bundled |
| `community.sap_libs` | 1.7.1 | bundled |
| `community.sops` | 2.5.1 | bundled |
| `community.vmware` | 6.5.0 | bundled |
| `community.windows` | 3.3.0 | bundled |
| `community.zabbix` | 4.3.0 | bundled |
| `containers.podman` | 1.21.2 | bundled |
| `cyberark.conjur` | 1.3.15 | bundled |
| `cyberark.pas` | 1.0.40 | bundled |
| `dellemc.enterprise_sonic` | 4.1.0 | bundled |
| `dellemc.openmanage` | 10.0.3 | bundled |
| `dellemc.powerflex` | 3.2.0 | bundled |
| `dellemc.unity` | 2.1.0 | bundled |
| `everpure.flasharray` | 1.46.0 | bundled |
| `everpure.flashblade` | 1.29.0 | bundled |
| `f5networks.f5_modules` | 1.45.0 | bundled |
| `fortinet.fortimanager` | 2.16.0 | bundled |
| `fortinet.fortios` | 2.6.0 | bundled |
| `google.cloud` | 1.16.0 | bundled |
| `grafana.grafana` | 6.2.0 | bundled |
| `graphiant.naas` | 26.10.0 | bundled |
| `hetzner.hcloud` | 6.12.0 | bundled |
| `hitachivantara.vspone_block` | 4.9.2 | bundled |
| `hitachivantara.vspone_object` | 1.2.0 | bundled |
| `ibm.storage_virtualize` | 3.5.0 | bundled |
| `ieisystem.inmanage` | 4.0.0 | bundled |
| `infinidat.infinibox` | 1.8.6 | bundled |
| `infoblox.nios_modules` | 1.9.0 | bundled |
| `inspur.ispim` | 2.2.4 | bundled |
| `kaytus.ksmanage` | 4.0.0 | bundled |
| `kubernetes.core` | 6.6.0 | bundled |
| `kubevirt.core` | 2.3.0 | bundled |
| `lowlydba.sqlserver` | 2.8.1 | bundled |
| `microsoft.ad` | 1.12.1 | bundled |
| `microsoft.iis` | 1.3.0 | bundled |
| `netapp.cloudmanager` | 21.24.0 | bundled |
| `netapp.ontap` | 23.6.0 | bundled |
| `netapp.storagegrid` | 21.17.0 | bundled |
| `netapp_eseries.santricity` | 2.0.4 | bundled |
| `netbox.netbox` | 3.24.0 | bundled |
| `ngine_io.cloudstack` | 3.3.0 | bundled |
| `openstack.cloud` | 2.7.0 | bundled |
| `ovirt.ovirt` | 3.2.2 | bundled |
| `pcg.alpaca_operator` | 2.2.0 | bundled |
| `purestorage.flasharray` | 1.43.0 | bundled |
| `purestorage.flashblade` | 1.26.0 | bundled |
| `ravendb.ravendb` | 1.1.1 | bundled |
| `splunk.es` | 6.0.1 | bundled |
| `telekom_mms.icinga_director` | 2.7.0 | bundled |
| `theforeman.foreman` | 5.13.0 | bundled |
| `vmware.vmware` | 2.13.0 | bundled |
| `vmware.vmware_rest` | 4.11.0 | bundled |
| `vultr.cloud` | 1.14.1 | bundled |
| `vyos.vyos` | 6.2.0 | bundled |
| `wti.remote` | 1.0.11 | bundled |
| `ansible.eda` | 2.13.0 | extra |
| `ansible.hub` | 1.1.2 | extra |
| `ansible.network` | 5.0.0 | extra |
| `ansible.scm` | 3.2.1 | extra |
| `ansible.security` | 5.0.0 | extra |
| `ansible.yang` | 3.1.0 | extra |
| `arista.avd` | 6.5.0 | extra |
| `arista.cvp` | 3.9.0 | extra |
| `arubanetworks.aoscx` | 4.5.2 | extra |
| `awx.awx` | 24.6.1 | extra |
| `ceph.automation` | 1.2.0 | extra |
| `cisco.asa` | 7.0.0 | extra |
| `cisco.catalystcenter` | 2.15.0 | extra |
| `cisco.dcnm` | 3.13.1 | extra |
| `cisco.dnac` | 6.51.0 | extra |
| `cisco.ise` | 3.3.0 | extra |
| `cisco.nd` | 1.5.0 | extra |
| `cloud.common` | 4.2.0 | extra |
| `cloud.terraform` | 4.0.0 | extra |
| `community.sap_install` | 1.11.0 | extra |
| `community.sap_launchpad` | 1.4.1 | extra |
| `community.sap_operations` | 2.0.0 | extra |
| `crowdstrike.falcon` | 4.15.0 | extra |
| `datadog.dd` | 6.5.0 | extra |
| `dellemc.powermax` | 4.1.0 | extra |
| `dellemc.powerscale` | 3.11.0 | extra |
| `dellemc.powerstore` | 3.9.0 | extra |
| `digitalocean.cloud` | 1.9.0 | extra |
| `dynatrace.oneagent` | 1.3.1 | extra |
| `f5networks.f5_bigip` | 3.15.0 | extra |
| `fedora.linux_system_roles` | 2.7.0 | extra |
| `fortinet.fortiadc` | 1.3.1 | extra |
| `fortinet.fortianalyzer` | 1.11.0 | extra |
| `fortinet.fortiflexvm` | 2.3.3 | extra |
| `fortinet.fortiswitch` | 1.4.0 | extra |
| `freeipa.ansible_freeipa` | 1.17.0 | extra |
| `hpe.ilo` | 1.0.41 | extra |
| `hpe.oneview` | 11.5.0 | extra |
| `infoblox.universal_ddi` | 1.2.0 | extra |
| `infra.aap_utilities` | 4.1.0 | extra |
| `infra.ah_configuration` | 2.1.0 | extra |
| `infra.controller_configuration` | 3.4.3 | extra |
| `infra.convert2rhel` | 1.2.1 | extra |
| `infra.eda_configuration` | 1.1.0 | extra |
| `infra.ee_utilities` | 4.6.0 | extra |
| `infra.leapp` | 1.7.7 | extra |
| `infra.lvm_snapshots` | 2.2.1 | extra |
| `infra.quay_configuration` | 2.9.2 | extra |
| `juniper.device` | 2.0.8 | extra |
| `junipernetworks.junos` | 11.1.1 | extra |
| `middleware_automation.amq` | 2.4.0 | extra |
| `middleware_automation.amq_streams` | 1.0.4 | extra |
| `middleware_automation.common` | 1.2.6 | extra |
| `middleware_automation.infinispan` | 1.3.4 | extra |
| `middleware_automation.jws` | 2.1.4 | extra |
| `middleware_automation.keycloak` | 3.1.3 | extra |
| `middleware_automation.wildfly` | 1.6.0 | extra |
| `netscaler.adc` | 3.0.0 | extra |
| `nokia.srlinux` | 1.1.1 | extra |
| `nokia.sros` | 2.2.1 | extra |
| `nutanix.ncp` | 2.6.1 | extra |
| `nvidia.nvue` | 1.2.9 | extra |
| `openvswitch.openvswitch` | 2.2.2 | extra |
| `oracle.oci` | 5.5.0 | extra |
| `paloaltonetworks.panos` | 3.4.2 | extra |
| `pulp.squeezer` | 0.4.0 | extra |
| `recordsansible.ara` | 0.1.0 | extra |
| `redhatinsights.insights` | 1.3.1 | extra |
| `servicenow.itsm` | 2.17.0 | extra |
| `sophos.sophos_firewall` | 2.5.2 | extra |
| `theforeman.operations` | 4.0.1 | extra |
| `zscaler.ziacloud` | 2.2.4 | extra |
| `zscaler.zpacloud` | 2.2.12 | extra |
| `trendmicro.deepsec` | 4.0.0 | dependency |

</details>
<!-- END collections -->

## 🔄 Always current, hands-off

The image is built to keep working for years with no maintenance:

- **Monthly auto-update.** CI moves to the newest `ansible` release that runs on the image's Python, refreshes the extra collections, rebuilds amd64 + arm64, smoke-tests, and only then commits and publishes.
- **Problems are caught before building.** A ~2 minute preflight downloads the collections in parallel and runs the same dependency resolver as the build. An update that can't resolve is rejected before any build minutes are spent.
- **Never publishes a broken image.** If an update fails to build or test, the last good inputs are rebuilt with the pinned pip lock ([`constraints.txt`](constraints.txt)) so OS security fixes still ship, `:latest` keeps working, and an issue is opened.
- **Conflicting vendor SDKs don't break it.** When two collections need incompatible versions of a library, the build drops the Python requirements of the fewest collections (extras before bundled ones) instead of failing. The list is in `/etc/ansible_aio_ee/python-deps-report.txt` inside the image and in each CI run summary.
- **Long-lived base.** [UBI 10](https://catalog.redhat.com/software/base-images) is freely redistributable and maintained by Red Hat until ~2035. A system package that disappears is skipped instead of breaking the build.
- **Few moving parts in CI.** Tooling runs in a pinned Python container, only GitHub's own actions are used, and the schedule re-enables itself so GitHub's 60-day inactivity rule can't switch it off. arm64 is best effort; amd64 must pass.

| Trigger | What happens |
|---|---|
| ⏰ Monthly (3rd) | Update → build → test → commit + publish (falls back to last good on failure) |
| 🔀 Push to `main` | Lint + build + publish, only when EE inputs change |
| 🧪 Pull request | Lint + amd64 build and smoke test, never published |
| ▶️ Manual dispatch | Same as monthly |

## 🛠️ Build your own

Need something leaner? Trim the inputs and build with [ansible-builder](https://ansible.readthedocs.io/projects/builder/) 3.x:

```sh
pip install ansible-builder
ansible-builder build --tag my_ee -v 3
```

| File | Purpose |
|---|---|
| [`execution-environment.yml`](execution-environment.yml) | ansible-builder v3 definition (base image, core/runner pins, build steps) |
| [`requirements.yml`](requirements.yml) | Pinned collections. **Generated:** don't edit by hand |
| [`extra-collections.txt`](extra-collections.txt) | Collections to add on top of the `ansible` package |
| [`excluded-collections.txt`](excluded-collections.txt) | Collections from the `ansible` package to leave out |
| [`requirements.txt`](requirements.txt) | Python libraries collections don't declare themselves |
| [`bindep.txt`](bindep.txt) | System packages (`[compile]` = build stage only) |
| [`optional-requirements.txt`](optional-requirements.txt) | Python libraries for collections that don't declare theirs; dropped (and reported) if they conflict |
| [`constraints.txt`](constraints.txt) | pip lock from the last good build. **Generated** by CI; empty it to re-resolve |

Check inputs in ~2 minutes without building an image (same resolver and base image as the build; reports which collections' Python requirements would be dropped):

```sh
scripts/preflight.sh
```

Move to a new Ansible release (CI does this monthly):

```sh
scripts/update-requirements.py          # latest release on PyPI
scripts/update-requirements.py 14.5.0   # or a specific one
```

## 🩺 Troubleshooting

If a module fails inside this EE, the cause is almost always a missing Python library or system package on the controller side.

1. Check the module's docs for its `requirements:`.
2. Add the library to [`requirements.txt`](requirements.txt) (or the package to [`bindep.txt`](bindep.txt)) and open a pull request, or [open an issue](https://github.com/tomoliveri/ansible_aio_ee/issues) with the module name and error.

<details>
<summary><b>Collections removed since the 2022 image</b> (deprecated, renamed or unmaintained upstream)</summary>

| Removed | Use instead |
|---|---|
| `community.kubernetes` | `kubernetes.core` |
| `community.kubevirt` | `kubevirt.core` |
| `servicenow.servicenow` | `servicenow.itsm` |
| `t_systems_mms.icinga_director` | `telekom_mms.icinga_director` |
| `ngine_io.vultr` | `vultr.cloud` |
| `community.google` | `google.cloud` |
| `community.fortios` | `fortinet.fortios` |
| `community.azure` | `azure.azcollection` |
| `community.network`, `community.digitalocean`, `community.skydive`, `ngine_io.exoscale`, `dellemc.os6/os9/os10`, `cisco.nso`, `frr.frr`, `gluster.gluster`, `hpe.nimble`, `ibm.qradar`, `inspur.sm`, `mellanox.onyx`, `netapp.aws/azure/elementsw/um_info`, `sensu.sensu_go` | No longer maintained. Add to [`extra-collections.txt`](extra-collections.txt) in your own build if you still need one |

</details>

## 🤝 Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the Ansible coding standards this repo follows and how to test changes.

## 📜 License

The build definitions and scripts in this repository are [MIT licensed](LICENSE).
The published image bundles third-party software (ansible-core, collections, Python and OS packages) under its own licenses, mostly GPL-3.0. See [NOTICE.md](NOTICE.md).
