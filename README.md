<!-- DOCSIBLE START -->
# Ansible Role: role_base


role_base to configure base settings


## Table of Contents

- [Requirements](#requirements)
- [Dependencies](#dependencies)
- [Role Variables](#role-variables)
- [Task Overview](#task-overview)
- [Example Playbook](#example-playbook)
- [Documentation Maintenance](#documentation-maintenance)
- [License](#license)
- [Author Information](#author-information)

## Requirements



- Ansible >= 2.9


- Supported platforms:
  - Ubuntu (jammy, noble)
  - Debian (bullseye, bookworm)
  - AlmaLinux (9, 10)
  - RockyLinux (9.0, 10)



## Dependencies


This role requires the following roles and collections:




  
    
  

  
    
  

  
    
  





**Collections:**

- `community.docker` (>= 4.8.1)

- `community.general` (>= 6.6.1)

- `ansible.posix` (>= 1.5.4)



To install all dependencies:
```bash
ansible-galaxy install -r meta/install_requirements.yml
```


## Role Variables

**These are static variables with lower priority**



#### File: defaults/main.yml

| Var | Type | Value |
|-----|------|-------|
| [base_additional_packages](defaults/main.yml#L126) | list |  |
| [base_apply_kernel_patches](defaults/main.yml#L27) | bool | `True` |
| [base_apply_os_patches](defaults/main.yml#L26) | bool | `True` |
| [base_apply_security_patches](defaults/main.yml#L28) | bool | `True` |
| [base_ca_install_enabled](defaults/main.yml#L11) | bool |  |
| [base_ca_script_url](defaults/main.yml#L12) | str | `http://ca.internal.guru/scripts/install-linux.sh` |
| [base_chrony_config](defaults/main.yml#L131) | dict |  |
| [base_chrony_config.authselectmode](defaults/main.yml#L150) | str | `require` |
| [base_chrony_config.driftfile](defaults/main.yml#L140) | str | `/var/lib/chrony/drift` |
| [base_chrony_config.hwtimestamp](defaults/main.yml#L143) | str | `*` |
| [base_chrony_config.keyfile](defaults/main.yml#L151) | str | `{{ base_chrony_keys_path }}` |
| [base_chrony_config.leapsecmode](defaults/main.yml#L153) | str | `slew` |
| [base_chrony_config.leapsectz](defaults/main.yml#L154) | str | `right/UTC` |
| [base_chrony_config.local](defaults/main.yml#L148) | dict |  |
| [base_chrony_config.local.stratum](defaults/main.yml#L149) | int | `10` |
| [base_chrony_config.log](defaults/main.yml#L156) | dict |  |
| [base_chrony_config.log.measurements](defaults/main.yml#L157) | bool | `True` |
| [base_chrony_config.log.statistics](defaults/main.yml#L158) | bool | `True` |
| [base_chrony_config.log.tracking](defaults/main.yml#L159) | bool | `True` |
| [base_chrony_config.logdir](defaults/main.yml#L155) | str | `/var/log/chrony` |
| [base_chrony_config.makestep](defaults/main.yml#L141) | str | `1.0 3` |
| [base_chrony_config.minsources](defaults/main.yml#L144) | int | `2` |
| [base_chrony_config.ntsdumpdir](defaults/main.yml#L152) | str | `/var/lib/chrony` |
| [base_chrony_config.rtcsync](defaults/main.yml#L142) | bool | `True` |
| [base_chrony_config.server](defaults/main.yml#L132) | dict |  |
| [base_chrony_config.server.name](defaults/main.yml#L134) | list |  |
| [base_chrony_config.server.name.0](defaults/main.yml#L135) | str | `0.fi.pool.ntp.org` |
| [base_chrony_config.server.name.1](defaults/main.yml#L136) | str | `1.fi.pool.ntp.org` |
| [base_chrony_config.server.name.2](defaults/main.yml#L137) | str | `2.fi.pool.ntp.org` |
| [base_chrony_config.server.name.3](defaults/main.yml#L138) | str | `3.fi.pool.ntp.org` |
| [base_chrony_config.server.param](defaults/main.yml#L133) | str | `iburst` |
| [base_chrony_config.sourcedir](defaults/main.yml#L139) | str | `/run/chrony-dhcp` |
| [base_chrony_keys](defaults/main.yml#L130) | list |  |
| [base_configure_cloud_init](defaults/main.yml#L16) | bool |  |
| [base_default_packages](defaults/main.yml#L112) | list |  |
| [base_default_packages.0](defaults/main.yml#L113) | str | `vim` |
| [base_default_packages.1](defaults/main.yml#L114) | str | `net-tools` |
| [base_default_packages.10](defaults/main.yml#L123) | str | `lvm2` |
| [base_default_packages.11](defaults/main.yml#L124) | str | `git` |
| [base_default_packages.2](defaults/main.yml#L115) | str | `tar` |
| [base_default_packages.3](defaults/main.yml#L116) | str | `unzip` |
| [base_default_packages.4](defaults/main.yml#L117) | str | `gzip` |
| [base_default_packages.5](defaults/main.yml#L118) | str | `telnet` |
| [base_default_packages.6](defaults/main.yml#L119) | str | `chrony` |
| [base_default_packages.7](defaults/main.yml#L120) | str | `wget` |
| [base_default_packages.8](defaults/main.yml#L121) | str | `curl` |
| [base_default_packages.9](defaults/main.yml#L122) | str | `llvm` |
| [base_disable_gpg_check](defaults/main.yml#L32) | bool | `True` |
| [base_domain](defaults/main.yml#L4) | str | `internal.guru` |
| [base_groups](defaults/main.yml#L75) | list |  |
| [base_hostname](defaults/main.yml#L5) | str |  |
| [base_hostname_configured](defaults/main.yml#L6) | bool | `True` |
| [base_hostname_entries](defaults/main.yml#L41) | list |  |
| [base_lvm_disks](defaults/main.yml#L162) | list |  |
| [base_reboot_after_patches](defaults/main.yml#L30) | bool |  |
| [base_reboot_timeout](defaults/main.yml#L31) | int | `600` |
| [base_resolv_conf_managed](defaults/main.yml#L52) | bool |  |
| [base_resolv_nameserver_entries](defaults/main.yml#L53) | list |  |
| [base_resolv_nameserver_resolv_options](defaults/main.yml#L59) | list |  |
| [base_resolv_nameserver_resolv_options.0](defaults/main.yml#L60) | str | `edns0` |
| [base_resolv_nameserver_resolv_options.1](defaults/main.yml#L61) | str | `trust-ad` |
| [base_resolv_nameserver_search_domains](defaults/main.yml#L56) | list |  |
| [base_resolv_nameserver_search_domains.0](defaults/main.yml#L57) | str | `.` |
| [base_security_auto_reboot](defaults/main.yml#L36) | bool |  |
| [base_security_auto_reboot_time](defaults/main.yml#L37) | str | `02:00` |
| [base_security_auto_updates_daily](defaults/main.yml#L39) | bool |  |
| [base_security_method](defaults/main.yml#L35) | str | `unattended-upgrades` |
| [base_security_remove_unused_deps](defaults/main.yml#L38) | bool | `True` |
| [base_swap_enabled](defaults/main.yml#L21) | bool |  |
| [base_swap_file](defaults/main.yml#L22) | str | `/swapfile` |
| [base_swap_size_mb](defaults/main.yml#L23) | str | `2048` |
| [base_timezone](defaults/main.yml#L129) | str | `Etc/UTC` |
| [base_users](defaults/main.yml#L108) | list |  |
| [base_users_sudoers_dir](defaults/main.yml#L109) | str | `/etc/sudoers.d` |




## Task Overview


This role performs the following tasks:


### File: `tasks/resolve.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Update resolv.conf](tasks/resolve.yml#L) | ansible.builtin.template | No | N/A |




### File: `tasks/cloud_init.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Ensure cloud-init config directory exists](tasks/cloud_init.yml#L) | ansible.builtin.file | No | N/A |
| [Set preserve_hostname to true in cloud-init config](tasks/cloud_init.yml#L) | ansible.builtin.lineinfile | No | N/A |
| [Remove update_etc_hosts from cloud_init_modules](tasks/cloud_init.yml#L) | ansible.builtin.lineinfile | No | N/A |
| [Restart cloud-init](tasks/cloud_init.yml#L) | ansible.builtin.systemd | Yes | N/A |




### File: `tasks/os_patches.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Apply security patches based on package manager](tasks/os_patches.yml#L) | ansible.builtin.include_tasks | Yes | N/A |
| [Apply OS patches based on package manager](tasks/os_patches.yml#L) | ansible.builtin.include_tasks | Yes | N/A |
| [Apply kernel patches based on package manager](tasks/os_patches.yml#L) | ansible.builtin.include_tasks | Yes | N/A |
| [Check if reboot is required (Debian/Ubuntu)](tasks/os_patches.yml#L) | ansible.builtin.stat | Yes | N/A |
| [Check if reboot is required (RedHat/CentOS/Rocky)](tasks/os_patches.yml#L) | ansible.builtin.shell | Yes | N/A |
| [Set reboot required fact](tasks/os_patches.yml#L) | ansible.builtin.set_fact | No | N/A |
| [Reboot system if required and configured](tasks/os_patches.yml#L) | ansible.builtin.reboot | Yes | N/A |
| [Display patch results](tasks/os_patches.yml#L) | ansible.builtin.debug | No | N/A |




### File: `tasks/chronyd.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Generate the chrony configuration](tasks/chronyd.yml#L) | ansible.builtin.template | Yes | N/A |
| [Generate the chrony keys](tasks/chronyd.yml#L) | ansible.builtin.template | Yes | N/A |
| [Create systemd drop-in directory for chrony (container only)](tasks/chronyd.yml#L) | ansible.builtin.file | Yes | N/A |
| [Force -x option for chrony in containers (Ubuntu 20.04 workaround)](tasks/chronyd.yml#L) | ansible.builtin.copy | Yes | N/A |
| [Reload systemd daemon](tasks/chronyd.yml#L) | ansible.builtin.systemd | Yes | N/A |
| [Look for chrony](tasks/chronyd.yml#L) | ansible.builtin.stat | No | N/A |
| [Start chrony](tasks/chronyd.yml#L) | ansible.builtin.systemd | Yes | N/A |




### File: `tasks/swap.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Disable swap at runtime](tasks/swap.yml#L) | ansible.builtin.command | Yes | N/A |
| [Remove swap entries from /etc/fstab (respecting existing ones)](tasks/swap.yml#L) | ansible.builtin.replace | Yes | N/A |
| [Remove the managed swapfile](tasks/swap.yml#L) | ansible.builtin.file | Yes | N/A |
| [Ensure the swapfile exists](tasks/swap.yml#L) | ansible.builtin.command | Yes | N/A |
| [Set restrictive permissions on the swapfile](tasks/swap.yml#L) | ansible.builtin.file | Yes | N/A |
| [Make the swapfile a swap device](tasks/swap.yml#L) | ansible.builtin.command | Yes | N/A |
| [Enable the swapfile](tasks/swap.yml#L) | ansible.builtin.command | Yes | N/A |
| [Persist the swapfile in /etc/fstab](tasks/swap.yml#L) | ansible.builtin.lineinfile | Yes | N/A |




### File: `tasks/users.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Manage groups](tasks/users.yml#L) | ansible.builtin.group | No | N/A |
| [Manage users](tasks/users.yml#L) | ansible.builtin.user | No | N/A |
| [Manage sudo rights for present users](tasks/users.yml#L) | ansible.builtin.template | Yes | N/A |
| [Remove sudoers drop-ins for removed users](tasks/users.yml#L) | ansible.builtin.file | Yes | N/A |
| [Manage SSH authorized keys for present users](tasks/users.yml#L) | ansible.posix.authorized_key | Yes | N/A |
| [Warn when a present user has no authorized keys](tasks/users.yml#L) | ansible.builtin.debug | Yes | N/A |




### File: `tasks/selinux.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Check if SELinux is available](tasks/selinux.yml#L) | ansible.builtin.stat | No | N/A |
| [Disable SELinux immediately (if installed)](tasks/selinux.yml#L) | ansible.builtin.command | Yes | N/A |
| [Disable SELinux permanently (if installed)](tasks/selinux.yml#L) | ansible.builtin.lineinfile | Yes | N/A |
| [Check if AppArmor is installed (Debian/Ubuntu)](tasks/selinux.yml#L) | ansible.builtin.stat | Yes | N/A |
| [Disable AppArmor (if installed on Debian/Ubuntu)](tasks/selinux.yml#L) | ansible.builtin.service | Yes | N/A |




### File: `tasks/timezone.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Set timezone on nodes](tasks/timezone.yml#L) | community.general.timezone | No | N/A |




### File: `tasks/firewall.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Gather OS facts](tasks/firewall.yml#L) | ansible.builtin.setup | No | N/A |
| [Stop and disable firewalld service](tasks/firewall.yml#L) | ansible.builtin.systemd | Yes | N/A |
| [Stop and disable ufw service](tasks/firewall.yml#L) | ansible.builtin.systemd | Yes | N/A |




### File: `tasks/grow-partition.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Extract base disk and partition number for partitioned disks](tasks/grow-partition.yml#L) | ansible.builtin.set_fact | No | N/A |
| [Check if partition needs to grow (dry-run)](tasks/grow-partition.yml#L) | ansible.builtin.command | No | N/A |
| [Grow partition only if needed](tasks/grow-partition.yml#L) | ansible.builtin.command | Yes | N/A |




### File: `tasks/lvm.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Detect disk type (partition vs whole disk)](tasks/lvm.yml#L) | ansible.builtin.set_fact | No | N/A |
| [Extend partition-based disk](tasks/lvm.yml#L) | ansible.builtin.include_tasks | Yes | N/A |
| [Create a Volume Group](tasks/lvm.yml#L) | community.general.lvg | No | N/A |
| [Create a Logical Volume](tasks/lvm.yml#L) | community.general.lvol | No | N/A |
| [Check if filesystem exists](tasks/lvm.yml#L) | ansible.builtin.command | No | N/A |
| [Make Filesystem](tasks/lvm.yml#L) | community.general.filesystem | Yes | N/A |
| [Create mount point directories](tasks/lvm.yml#L) | ansible.builtin.file | No | N/A |
| [Mount Filesystem](tasks/lvm.yml#L) | ansible.posix.mount | No | N/A |




### File: `tasks/main.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Include Base Vars](tasks/main.yml#L) | ansible.builtin.include_vars | No | N/A |
| [Install Prerequisite Packages](tasks/main.yml#L) | ansible.builtin.include_tasks | No | N/A |
| [Apply OS Patches](tasks/main.yml#L) | ansible.builtin.include_tasks | Yes | N/A |
| [Setup Epel-Repo](tasks/main.yml#L) | ansible.builtin.include_tasks | Yes | N/A |
| [Install CA Certificate](tasks/main.yml#L) | ansible.builtin.include_tasks | Yes | N/A |
| [Disable Cloud-Init manage_hostname](tasks/main.yml#L) | ansible.builtin.include_tasks | Yes | N/A |
| [Setup resolve.conf](tasks/main.yml#L) | ansible.builtin.include_tasks | Yes | N/A |
| [Setup Hostname of the Nodes](tasks/main.yml#L) | ansible.builtin.include_tasks | Yes | N/A |
| [Setup Hosts](tasks/main.yml#L) | ansible.builtin.include_tasks | No | N/A |
| [Setup Timezone](tasks/main.yml#L) | ansible.builtin.include_tasks | No | N/A |
| [Setup Chrony](tasks/main.yml#L) | ansible.builtin.include_tasks | No | N/A |
| [Disable Selinux](tasks/main.yml#L) | ansible.builtin.include_tasks | No | N/A |
| [Disable Firewall](tasks/main.yml#L) | ansible.builtin.include_tasks | No | N/A |
| [Manage swap](tasks/main.yml#L) | ansible.builtin.include_tasks | Yes | N/A |
| [Setup LVM Disk](tasks/main.yml#L) | ansible.builtin.include_tasks | No | N/A |
| [Manage users](tasks/main.yml#L) | ansible.builtin.include_tasks | No | N/A |




### File: `tasks/certificate.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Download CA certificate installation script](tasks/certificate.yml#L) | ansible.builtin.get_url | No | N/A |
| [Check if downloaded file exists and has content](tasks/certificate.yml#L) | ansible.builtin.stat | No | N/A |
| [Check first few lines of downloaded file for debugging](tasks/certificate.yml#L) | ansible.builtin.shell | Yes | N/A |
| [Display download result for debugging](tasks/certificate.yml#L) | ansible.builtin.debug | No | N/A |
| [Check if CA script download was successful](tasks/certificate.yml#L) | ansible.builtin.debug | Yes | N/A |
| [Validate downloaded script is executable](tasks/certificate.yml#L) | ansible.builtin.shell | Yes | N/A |
| [Display script validation result](tasks/certificate.yml#L) | ansible.builtin.debug | Yes | N/A |
| [Execute CA certificate installation script](tasks/certificate.yml#L) | ansible.builtin.shell | Yes | N/A |
| [Remove temporary installation script](tasks/certificate.yml#L) | ansible.builtin.file | Yes | N/A |
| [Display certificate installation output](tasks/certificate.yml#L) | ansible.builtin.debug | Yes | N/A |




### File: `tasks/hostname.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Set hostname on the node](tasks/hostname.yml#L) | ansible.builtin.hostname | No | N/A |




### File: `tasks/hosts.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Gather network facts](tasks/hosts.yml#L) | ansible.builtin.setup | No | N/A |
| [Check if /etc/hosts is accessible](tasks/hosts.yml#L) | ansible.builtin.stat | No | N/A |
| [Update hostname entries in /etc/hosts](tasks/hosts.yml#L) | ansible.builtin.template | No | N/A |




### File: `tasks/epel/RedHat.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Setup EPEL repo](tasks/epel/RedHat.yml#L) | ansible.builtin.dnf | No | N/A |




### File: `tasks/patches/security/apt-sources.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Update package cache (apt)](tasks/patches/security/apt-sources.yml#L) | ansible.builtin.apt | No | N/A |
| [Create security sources directory](tasks/patches/security/apt-sources.yml#L) | ansible.builtin.file | No | N/A |
| [Create security-only sources list for Debian](tasks/patches/security/apt-sources.yml#L) | ansible.builtin.template | Yes | N/A |
| [Create security-only sources list for Ubuntu](tasks/patches/security/apt-sources.yml#L) | ansible.builtin.template | Yes | N/A |
| [Update package cache with security sources](tasks/patches/security/apt-sources.yml#L) | ansible.builtin.apt | No | N/A |
| [Apply security updates for Debian systems](tasks/patches/security/apt-sources.yml#L) | ansible.builtin.apt | Yes | N/A |
| [Apply security updates for Ubuntu systems](tasks/patches/security/apt-sources.yml#L) | ansible.builtin.apt | Yes | N/A |
| [Remove unused packages after security updates](tasks/patches/security/apt-sources.yml#L) | ansible.builtin.apt | Yes | N/A |
| [Display security update results](tasks/patches/security/apt-sources.yml#L) | ansible.builtin.debug | No | N/A |




### File: `tasks/patches/security/apt-unattended.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Update package cache (apt)](tasks/patches/security/apt-unattended.yml#L) | ansible.builtin.apt | No | N/A |
| [Install required packages for security updates](tasks/patches/security/apt-unattended.yml#L) | ansible.builtin.apt | No | N/A |
| [Configure unattended-upgrades for security updates only](tasks/patches/security/apt-unattended.yml#L) | ansible.builtin.template | No | N/A |
| [Configure unattended-upgrades automatic updates](tasks/patches/security/apt-unattended.yml#L) | ansible.builtin.template | No | N/A |
| [Enable unattended-upgrades service](tasks/patches/security/apt-unattended.yml#L) | ansible.builtin.systemd | Yes | N/A |
| [Look for pending security updates](tasks/patches/security/apt-unattended.yml#L) | ansible.builtin.command | No | N/A |
| [Check if security updates are available](tasks/patches/security/apt-unattended.yml#L) | ansible.builtin.set_fact | No | N/A |
| [Display available security updates](tasks/patches/security/apt-unattended.yml#L) | ansible.builtin.debug | Yes | N/A |
| [Display no security updates message](tasks/patches/security/apt-unattended.yml#L) | ansible.builtin.debug | Yes | N/A |
| [Apply security updates using unattended-upgrades](tasks/patches/security/apt-unattended.yml#L) | ansible.builtin.command | Yes | N/A |
| [Clean up package cache after security updates](tasks/patches/security/apt-unattended.yml#L) | ansible.builtin.apt | No | N/A |




### File: `tasks/patches/security/apt.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Apply security updates using unattended-upgrades method](tasks/patches/security/apt.yml#L) | ansible.builtin.include_tasks | Yes | N/A |
| [Apply security updates using apt-sources method](tasks/patches/security/apt.yml#L) | ansible.builtin.include_tasks | Yes | N/A |




### File: `tasks/patches/security/yum.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Apply the dnf task set for yum-based hosts](tasks/patches/security/yum.yml#L) | ansible.builtin.include_tasks | No | N/A |




### File: `tasks/patches/security/dnf.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Update package cache (dnf)](tasks/patches/security/dnf.yml#L) | ansible.builtin.dnf | No | N/A |
| [Apply security updates only (dnf)](tasks/patches/security/dnf.yml#L) | ansible.builtin.dnf | No | N/A |




### File: `tasks/patches/os/apt.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Update package cache (apt)](tasks/patches/os/apt.yml#L) | ansible.builtin.apt | No | N/A |
| [Get list of upgradable packages excluding kernel packages](tasks/patches/os/apt.yml#L) | ansible.builtin.shell | No | N/A |
| [Apply OS updates excluding kernel packages (apt)](tasks/patches/os/apt.yml#L) | ansible.builtin.apt | Yes | N/A |




### File: `tasks/patches/os/yum.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Apply the dnf task set for yum-based hosts](tasks/patches/os/yum.yml#L) | ansible.builtin.include_tasks | No | N/A |




### File: `tasks/patches/os/dnf.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Update package cache (dnf)](tasks/patches/os/dnf.yml#L) | ansible.builtin.dnf | No | N/A |
| [Apply all available OS updates excluding kernel (dnf)](tasks/patches/os/dnf.yml#L) | ansible.builtin.dnf | No | N/A |




### File: `tasks/patches/kernel/apt.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Update package cache (apt)](tasks/patches/kernel/apt.yml#L) | ansible.builtin.apt | No | N/A |
| [Apply kernel updates (apt)](tasks/patches/kernel/apt.yml#L) | ansible.builtin.apt | No | N/A |




### File: `tasks/patches/kernel/yum.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Apply the dnf task set for yum-based hosts](tasks/patches/kernel/yum.yml#L) | ansible.builtin.include_tasks | No | N/A |




### File: `tasks/patches/kernel/dnf.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Apply kernel updates (dnf)](tasks/patches/kernel/dnf.yml#L) | ansible.builtin.dnf | No | N/A |




### File: `tasks/package/apt.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Install prerequisites (Debian family)](tasks/package/apt.yml#L) | ansible.builtin.apt | No | N/A |




### File: `tasks/package/yum.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Apply the dnf task set for yum-based hosts](tasks/package/yum.yml#L) | ansible.builtin.include_tasks | No | N/A |




### File: `tasks/package/dnf.yml`

| Task Name | Module | Has Conditions | Line |
|-----------|--------|----------------|------|
| [Install prerequisites (RedHat family with dnf)](tasks/package/dnf.yml#L) | ansible.builtin.dnf | No | N/A |






## Example Playbook

```yaml
---
- hosts: all
  become: yes
  roles:
    - role: role_base

      vars:
        base_domain: internal.guru
        base_hostname: 
        base_hostname_configured: True

```

## License


license (GPL-2.0-or-later, MIT, etc)


## Author Information


**Author:** gkorkmaz




**GitHub:** [gkorkmaz](https://github.com/gkorkmaz)

---
*This documentation was automatically generated using [docsible](https://github.com/zbohm/docsible).*
<!-- DOCSIBLE END -->
