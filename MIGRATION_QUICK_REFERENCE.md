# Migration Quick Reference

## What to Port to Ansible

| Section | Portability | Priority | Notes |
|---------|------------|----------|-------|
| `apt.sh` | ✅ Full | High | Use `apt`, `apt_key`, `apt_repository` modules |
| `ubuntu-packages.sh` | ✅ Full | High | Use `apt` module with package list |
| `ubuntu-services.sh` | ✅ Full | High | Use `systemd` module |
| `user.sh` | ✅ Full | High | Use `user`, `group` modules |
| `hostname.sh` | ✅ Full | Medium | Use `hostname` module |
| `time.sh` | ✅ Full | Medium | Use `timezone`, `systemd` modules |
| `ssh.sh` | ✅ Full | Medium | Use `lineinfile`, `template` modules |
| `crontab.sh` | ✅ Full | Medium | Use `cron` module |
| `filesystems.sh` | ✅ Full | Medium | Use `mount`, `filesystem` modules |
| `postgres.sh` | ✅ Full | Low | Use `postgresql_*` modules or `command` |
| `profile.sh` | ✅ Full | Medium | Use `template`, `copy` modules |
| `network.sh` | ⚠️ Hybrid | High | Generate netplan with Ansible, validate with bash |
| `matlab.sh` | ⚠️ Hybrid | Low | File management with Ansible, install with bash |
| `last-software.sh` | ⚠️ Hybrid | Medium | Git with Ansible, builds with bash |
| `bios.sh` | ⚠️ Hybrid | Low | Config files with Ansible, hardware with bash |
| `sensors.sh` | ❌ Bash | Low | Hardware-specific, keep in bash |
| `images.sh` | ❌ Bash | Low | Image processing tools, keep in bash |
| `logs.sh` | ❌ Bash | Low | Log management, keep in bash |
| `catalogs.sh` | ⚠️ Hybrid | Low | Depends on content |

## What to Keep in Bash

### Binary Tools (Operational)
- `last-pipeline` - Service management
- `last-hosts` - Host listing utility
- `last-backup` - Backup operations
- `last-ds9` - DS9 launcher
- `last-asroot` - Remote execution
- `last-matlab` - MATLAB launcher
- All other `last-*` operational tools

### Complex Installations
- MATLAB silent installation
- Hardware-specific BIOS configuration
- Vendor-specific tool interactions

### Real-Time Tools
- Monitoring scripts
- Log watchers
- Data processing pipelines

## Ansible Module Mapping

| Bash Command/Pattern | Ansible Module | Example |
|---------------------|----------------|---------|
| `apt install` | `apt` | `apt: name=package state=present` |
| `apt-key add` | `apt_key` | `apt_key: url=... state=present` |
| `systemctl enable/start` | `systemd` | `systemd: name=service enabled=yes state=started` |
| `useradd` / `usermod` | `user` | `user: name=user groups=sudo` |
| `hostnamectl` | `hostname` | `hostname: name=hostname` |
| `timedatectl` | `timezone` | `timezone: name=UTC` |
| `crontab -e` | `cron` | `cron: name=job minute=0 hour=2 job=command` |
| `mount` | `mount` | `mount: path=/mnt src=/dev/sda1 fstype=ext4` |
| File copying | `copy` / `template` | `copy: src=file dest=/path/to/file` |
| `grep` + `sed` edits | `lineinfile` | `lineinfile: path=file line="config=value"` |
| `git clone` | `git` | `git: repo=url dest=/path clone=yes` |

## Key Ansible Concepts

### Idempotency
Ansible modules are idempotent by default - they check current state before making changes.

### Tags
Use tags to replicate section selection:
```bash
# Bash: last-tool enforce apt network
# Ansible: ansible-playbook site.yml --tags "apt,network"
```

### Check Mode
Ansible's `--check` mode is equivalent to `last-tool check`:
```bash
ansible-playbook site.yml --check --diff
```

### Variables
Move hardcoded values to variables:
```yaml
# group_vars/all.yml
last_proxy_http: "http://bcproxy.weizmann.ac.il:8080"
last_matlab_release: "R2020b"
```

### Dependencies
Use role dependencies instead of topological sorting:
```yaml
# roles/apt/meta/main.yml
dependencies:
  - role: profile
  - role: network
```

## Migration Order

1. **Week 1**: Package management (`apt`, `ubuntu-packages`)
2. **Week 2**: Services and users (`ubuntu-services`, `user`)
3. **Week 3**: Basic config (`hostname`, `time`, `ssh`)
4. **Week 4**: Filesystems and cron (`filesystems`, `crontab`)
5. **Week 5**: Network (hybrid approach)
6. **Week 6**: Complex systems (MATLAB, LAST software)
7. **Ongoing**: Keep operational tools in bash

## Testing Strategy

1. Run Ansible in `--check` mode first
2. Test on a single host (e.g., `last01e`)
3. Compare output with bash version
4. Gradually roll out to more hosts
5. Keep bash version as fallback initially

## Common Patterns

### Conditional Execution (Scope)
```yaml
# Bash: if macmap_this_is_last0; then ...; fi
# Ansible:
when: inventory_hostname == 'last0'
# or
when: "'last0' in group_names"
```

### File Existence Checks
```yaml
# Bash: if [ -f file ]; then ...; fi
# Ansible:
when: ansible_facts['file']['exists']
```

### Command Output Parsing
```yaml
# Bash: output=$(command); if [ "$output" = "expected" ]; then ...; fi
# Ansible:
- command: command
  register: result
- debug: msg="Success"
  when: result.stdout == "expected"
```

## Resources

- [Ansible Documentation](https://docs.ansible.com/)
- [Ansible Module Index](https://docs.ansible.com/ansible/latest/collections/index_module.html)
- [Ansible Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)

