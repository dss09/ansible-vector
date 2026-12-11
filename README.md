# ansible-vector

This is an Ansible role to set up [vector](https://vector.dev) on Debian and Red Hat-based systems.
It translates the YAML configuration to TOML, so any configuration is possible.

Currently only amd64, aarch64, and armv7l packages are supported.

On a Debian host with the Vector repository already enabled, the role imports
keys before refreshing APT. If the host lacks `curl` or `gpg` and its cached
package indexes cannot provide them, the role uses `gpg` on the Ansible
controller to update a private copy of the keyring. Key URLs are fetched from
the managed host so internal mirrors can be used.

## Variables

| Variable                 | Required | Default                 | Description
|--------------------------|----------|-------------------------|------------
| vector_template          | yes      | vector.yaml.j2          | path of your vector.yaml template
| vector_config_file       | yes      | /etc/vector/vector.yaml | system path of your vector.yaml configuration
| vector_groups            | no       |                         | add user vector to specified groups
| vector_install_from_repo | no       | false                   | whether to install vector from packages or install from deb or redhat based repositories
| vector_repo_key          | no       | see `defaults/main.yml` | configurable repo key, in case repo proxy is used
| vector_repo              | no       | see `defaults/main.yml` | configurable repo, in case repo proxy is used
| vector_package           | no       | vector                  | option to define vector version with package name
| vector_version           | no       |                         | define vector version while vector is installed by source
| sources                  | yes      | false                   | ingest observability data from a wide variety of targets [link](https://vector.dev/docs/reference/configuration/sources/)
| transforms               | no       | false                   | shape your data as it moves through your Vector topology [link](https://vector.dev/docs/reference/configuration/transforms/)
| sinks                    | yes      | false                   | deliver your observability data to a variety of destinations [link](https://vector.dev/docs/reference/configuration/sinks/)

## Example configuration with Ansible
```yaml
sources:
  journald:
    type: journald
    current_boot_only: true

transforms:
  grok:
    type: grok_parser
    inputs:
      - journald
    pattern: '(?<capture>\\d+)%{GREEDYDATA}'

sinks:
  vector:
    type: vector
    inputs: ["journald"]
    address: "vector.example.com:9000"
```

## Example playbook
```yaml
- name: Install and configure vector
  hosts: all
  become: true
  vars:
    sources:
      journald:
        type: journald
        current_boot_only: true
    transforms:
      grok:
        type: grok_parser
        inputs:
          - journald
        pattern: '(?<capture>\\d+)%{GREEDYDATA}'
    sinks:
      vector:
        type: vector
        inputs: ["journald"]
        address: "vector.example.com:9000"
  roles:
    - dss09.vector
```
## requirements.yml

```
---
roles:
  - name: dss09.vector
    src: https://github.com/dss09/ansible-vector
    version: "master"

```