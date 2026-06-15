# Ansible Role: Sysmon ([Ludus](https://ludus.cloud))

Installs [Sysinternals Sysmon](https://learn.microsoft.com/sysinternals/downloads/sysmon) on Windows hosts and applies a baseline configuration. Defaults to [Olaf Hartong's sysmon-modular](https://github.com/olafhartong/sysmon-modular) (balanced, schema 4.90); [SwiftOnSecurity's sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config) and a custom source are also supported.

Sysmon.zip and the configuration are cached on the Ludus host and copied to the VM, so the VM needs no internet access (when using a bundled config). The role is idempotent: if the service is not present it installs Sysmon (`-i`); if it already exists it only updates the configuration (`-c`).

## Requirements

Collections: `ansible.windows`, `community.windows`.

## Role Variables

```yaml
# Sysmon download (always the latest version)
ludus_sysmon_zip_url: "https://download.sysinternals.com/files/Sysmon.zip"

# EXE + service name must match (x64 vs. x86)
ludus_sysmon_exe: "Sysmon64.exe"
ludus_sysmon_service_name: "Sysmon64"

# Install directory on the VM, and the on-VM config filename
ludus_sysmon_install_path: "C:\\ludus\\sysmon"
ludus_sysmon_config_name: "sysmonconfig.xml"

# Baseline config: modular | swiftonsecurity | custom
ludus_sysmon_config_source: modular

# true = bundled file from files/ (offline), false = download at deploy time
ludus_sysmon_use_bundled_config: true
ludus_sysmon_force_config_update: true   # re-download each run (download mode only)

# Overrides, mainly for source: custom (leave empty to derive from source)
ludus_sysmon_config_url: ""      # download URL
ludus_sysmon_bundled_file: ""    # filename present in files/
```

The `config_source` -> URL / bundled file mapping lives in `vars/main.yml`. Bundled files shipped in `files/`: `sysmonconfig-modular.xml`, `sysmonconfig-swift.xml`.

> For 32-bit hosts set `ludus_sysmon_exe: "Sysmon.exe"` and `ludus_sysmon_service_name: "Sysmon"`.

### Examples

```yaml
# Default: bundled sysmon-modular (offline)
role_vars:
  ludus_sysmon_config_source: modular

# SwiftOnSecurity instead
role_vars:
  ludus_sysmon_config_source: swiftonsecurity

# Pull the latest sysmon-modular at deploy time
role_vars:
  ludus_sysmon_config_source: modular
  ludus_sysmon_use_bundled_config: false

# Custom config dropped into files/
role_vars:
  ludus_sysmon_config_source: custom
  ludus_sysmon_bundled_file: my-sysmonconfig.xml
```

## Example Ludus Range Config

```yaml
ludus:
  - vm_name: "{{ range_id }}-sysmon-test"
    hostname: "{{ range_id }}-SYSMON"
    template: win2022-server-x64-template
    vlan: 10
    ip_last_octet: 21
    ram_gb: 4
    cpus: 2
    windows:
      sysprep: true
    roles:
      - mojeda101.ludus_sysmon
    role_vars:
      ludus_sysmon_config_source: modular
```
## Credit 


Configurations by [@olafhartong](https://github.com/olafhartong/sysmon-modular) and [@SwiftOnSecurity](https://github.com/SwiftOnSecurity/sysmon-config).


## License

MIT

## Author Information

Created by [mojeda101](https://github.com/mojeda101) for [Ludus](https://ludus.cloud/). 
