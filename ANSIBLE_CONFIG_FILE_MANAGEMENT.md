# Managing Configuration Files with Ansible

Yes, Ansible is **excellent** at managing configuration files! In fact, it's one of Ansible's strongest features. This guide shows how to handle all the configuration file patterns I found in your codebase.

## Configuration File Patterns in Your Codebase

I found several patterns for managing config files:

1. **Static files** - Copied as-is from `files/root/`
2. **Templated files** - Generated with variables (heredocs)
3. **Line-based edits** - Adding/modifying specific lines
4. **Block-based edits** - Adding configuration blocks
5. **File validation** - Checking config file contents

## Pattern 1: Static Configuration Files (Copy As-Is)

### Current Bash Pattern

```bash
# From sections/apt.sh
delivered_config="$(module_locate files/root/etc/apt/apt.conf.d/20auto-upgrades)"
config="/etc/apt/apt.conf.d/20auto-upgrades"
if ! diff "${delivered_config}" "${config}" >& /dev/null; then
    cp "${delivered_config}" "${config}"
    message_success "auto-update: Disabled (${config})"
fi
```

### Ansible Equivalent

```yaml
# roles/apt/tasks/main.yml
- name: Deploy apt auto-upgrades configuration
  copy:
    src: files/root/etc/apt/apt.conf.d/20auto-upgrades
    dest: /etc/apt/apt.conf.d/20auto-upgrades
    mode: '0644'
    owner: root
    group: root
  notify: apt cache updated
```

**Benefits:**
- ✅ Idempotent (only copies if different)
- ✅ Automatically handles permissions
- ✅ Shows diff with `--diff` flag
- ✅ No need for manual diff checks

### Multiple Static Files

```yaml
# roles/matlab/tasks/main.yml
- name: Deploy MATLAB debconf configuration
  copy:
    src: "{{ item.src }}"
    dest: "{{ item.dest }}"
    mode: "{{ item.mode | default('0644') }}"
  loop:
    - { src: 'files/root/etc/matlab/debconf', dest: '/etc/matlab/debconf', mode: '0644' }
    - { src: 'files/root/etc/profile.d/last.sh', dest: '/etc/profile.d/last.sh', mode: '0755' }
    - { src: 'files/root/usr/share/applications/matlab.desktop', dest: '/usr/share/applications/matlab.desktop', mode: '0644' }
```

## Pattern 2: Templated Configuration Files (With Variables)

### Current Bash Pattern

```bash
# From sections/matlab.sh - matlab_config_enforce()
cat > ${config_file} << EOF
ProjectName: LAST
Name: Neot Smadar
Mounts: 12
Id: 1
EOF
```

### Ansible Equivalent

```yaml
# roles/matlab/tasks/main.yml
- name: Ensure MATLAB config directory exists
  file:
    path: "{{ user_home }}/matlab/LAST/LAST_config/config"
    state: directory
    owner: "{{ user_name }}"
    group: "{{ user_group }}"
    mode: '0755'

- name: Deploy MATLAB node configuration
  template:
    src: templates/obs.api.Node.yml.j2
    dest: "{{ user_home }}/matlab/LAST/LAST_config/config/obs.api.Node.yml"
    owner: "{{ user_name }}"
    group: "{{ user_group }}"
    mode: '0644'
```

**Template file** (`roles/matlab/templates/obs.api.Node.yml.j2`):
```yaml
ProjectName: {{ last_project_name | default('LAST') }}
Name: {{ last_observatory_name | default('Neot Smadar') }}
Mounts: {{ last_mounts | default(12) }}
Id: {{ last_node_id | default(1) }}
```

**Benefits:**
- ✅ Variables can be different per host/group
- ✅ Can use Jinja2 templating (loops, conditionals, filters)
- ✅ Much more powerful than heredocs

### More Complex Template Example

```yaml
# Template for PostgreSQL config with conditionals
# roles/postgres/templates/postgresql.conf.j2
{% if postgres_listen_all %}
listen_addresses = '*'
{% else %}
listen_addresses = 'localhost'
{% endif %}

max_connections = {{ postgres_max_connections | default(100) }}
shared_buffers = {{ postgres_shared_buffers | default('128MB') }}

{% for database in postgres_databases %}
# Database: {{ database.name }}
{% endfor %}
```

## Pattern 3: Line-Based Configuration Edits

### Current Bash Pattern

```bash
# From sections/user.sh - user_enforce_pulseaudio()
echo "load-module module-loopback latency_msec=1" > "${config_file}"
```

### Ansible Equivalent

```yaml
# roles/user/tasks/main.yml
- name: Ensure pulseaudio config directory exists
  file:
    path: "{{ user_home }}/.config/pulse"
    state: directory
    owner: "{{ user_name }}"
    group: "{{ user_group }}"
    mode: '0755'

- name: Configure pulseaudio loopback module
  lineinfile:
    path: "{{ user_home }}/.config/pulse/default.pa"
    line: "load-module module-loopback latency_msec=1"
    create: yes
    owner: "{{ user_name }}"
    group: "{{ user_group }}"
    mode: '0644'
```

### More Complex Line Edits

```bash
# From sections/postgres.sh - checking/modifying postgresql.conf
line="$(grep 'listen_addresses =' ${conf} )"
if [[ ${line} == '#listen_addresses'* ]]; then
    # Need to uncomment and set
fi
```

**Ansible equivalent:**
```yaml
# roles/postgres/tasks/main.yml
- name: Configure PostgreSQL to listen on all addresses
  lineinfile:
    path: /etc/postgresql/14/main/postgresql.conf
    regexp: '^#?listen_addresses\s*='
    line: "listen_addresses = '*'"
    backup: yes
```

**Benefits:**
- ✅ Handles commented/uncommented lines automatically
- ✅ Can use regex for flexible matching
- ✅ Creates backup automatically
- ✅ Idempotent

## Pattern 4: Block-Based Configuration

### Current Bash Pattern

```bash
# From sections/apt.sh - adding proxy configuration
{
    grep -Ev '(Acquire::http::Proxy|Acquire::https::Proxy)' "${apt_config_file}"
    echo 'Acquire::http::Proxy "http://bcproxy.weizmann.ac.il:8080";'
    echo 'Acquire::https::Proxy "http://bcproxy.weizmann.ac.il:8080";'
} > "${tmp}"
```

### Ansible Equivalent

```yaml
# roles/apt/tasks/main.yml
- name: Configure apt proxy settings
  blockinfile:
    path: /etc/apt/apt.conf
    block: |
      Acquire::http::Proxy "{{ last_proxy_http }}";
      Acquire::https::Proxy "{{ last_proxy_https }}";
    marker: "# {mark} ANSIBLE MANAGED BLOCK - APT PROXY"
    create: yes
    mode: '0644'
```

**Benefits:**
- ✅ Manages entire blocks of configuration
- ✅ Can replace or append
- ✅ Markers make it clear what Ansible manages
- ✅ Safe to run multiple times

## Pattern 5: Configuration File Validation

### Current Bash Pattern

```bash
# From sections/matlab.sh - matlab_config_check()
if [ ! -r "${config_file}" ]; then
    message_failure "Missing \"${config_file}\"."
    return 1
fi

if [ $(grep -cEw '(Name|Id|ProjectName):' ${config_file}) != 3 ]; then
    message_failure "Missing information in \"${config_file}\""
    return 1
fi
```

### Ansible Equivalent

```yaml
# roles/matlab/tasks/check.yml (for check mode)
- name: Check if MATLAB config file exists
  stat:
    path: "{{ user_home }}/matlab/LAST/LAST_config/config/obs.api.Node.yml"
  register: matlab_config_stat

- name: Fail if MATLAB config is missing
  fail:
    msg: "MATLAB config file is missing"
  when: not matlab_config_stat.stat.exists

- name: Validate MATLAB config file contents
  command: grep -cEw '(Name|Id|ProjectName):' "{{ user_home }}/matlab/LAST/LAST_config/config/obs.api.Node.yml"
  register: config_keys_count
  changed_when: false
  failed_when: config_keys_count.stdout | int != 3

- name: Report config validation
  debug:
    msg: "MATLAB config file is valid"
  when: config_keys_count.stdout | int == 3
```

**Or use Ansible's built-in validation:**
```yaml
- name: Deploy and validate MATLAB config
  template:
    src: templates/obs.api.Node.yml.j2
    dest: "{{ user_home }}/matlab/LAST/LAST_config/config/obs.api.Node.yml"
    validate: 'python3 -m yaml %s'  # Validates YAML syntax
```

## Pattern 6: Host-Specific Configuration Files

### Current Pattern

Your codebase has host-specific files like:
- MATLAB license files: `license_last01e_40558509_R2020b.lic`
- Different configs per host

### Ansible Equivalent

```yaml
# roles/matlab/tasks/main.yml
- name: Deploy host-specific MATLAB license
  copy:
    src: "files/matlab-releases/{{ matlab_release }}/licenses/license_{{ inventory_hostname_short }}_{{ wis_account }}_{{ matlab_release }}.lic"
    dest: "/usr/local/MATLAB/{{ matlab_release }}/licenses/license_{{ inventory_hostname_short }}_{{ wis_account }}_{{ matlab_release }}.lic"
    mode: '0644'
  when: matlab_license_file is defined

# Or use host_vars for per-host configuration
# host_vars/last01e.yml
matlab_node_id: 1
matlab_mounts: 12

# host_vars/last02e.yml
matlab_node_id: 2
matlab_mounts: 12
```

## Complete Example: Managing Multiple Config Files

Here's a complete example showing how to manage all config files for an application:

```yaml
# roles/postgres/tasks/main.yml
---
- name: Ensure PostgreSQL directories exist
  file:
    path: "{{ item }}"
    state: directory
    owner: postgres
    group: postgres
    mode: '0755'
  loop:
    - /etc/postgresql/14/main
    - /var/lib/postgresql/14/main

- name: Deploy PostgreSQL main configuration
  template:
    src: postgresql.conf.j2
    dest: /etc/postgresql/14/main/postgresql.conf
    owner: postgres
    group: postgres
    mode: '0644'
    backup: yes
  notify: restart postgresql

- name: Deploy PostgreSQL host-based authentication
  template:
    src: pg_hba.conf.j2
    dest: /etc/postgresql/14/main/pg_hba.conf
    owner: postgres
    group: postgres
    mode: '0640'
    backup: yes
  notify: restart postgresql

- name: Ensure PostgreSQL is configured to listen
  lineinfile:
    path: /etc/postgresql/14/main/postgresql.conf
    regexp: '^#?listen_addresses\s*='
    line: "listen_addresses = '*'"
    backup: yes
  notify: restart postgresql

- name: Validate PostgreSQL configuration
  command: /usr/lib/postgresql/14/bin/postgres --check-config
  changed_when: false
  failed_when: false
  register: postgres_config_check

- name: Report PostgreSQL config validation
  debug:
    msg: "PostgreSQL configuration is valid"
  when: postgres_config_check.rc == 0
```

## Organizing Configuration Files in Ansible

### Recommended Structure

```
ansible/
├── roles/
│   ├── matlab/
│   │   ├── tasks/
│   │   │   └── main.yml
│   │   ├── templates/
│   │   │   ├── obs.api.Node.yml.j2
│   │   │   └── debconf.j2
│   │   └── files/
│   │       └── (static files if any)
│   ├── postgres/
│   │   ├── tasks/
│   │   │   └── main.yml
│   │   ├── templates/
│   │   │   ├── postgresql.conf.j2
│   │   │   └── pg_hba.conf.j2
│   │   └── handlers/
│   │       └── main.yml
│   └── apt/
│       ├── tasks/
│       │   └── main.yml
│       └── files/
│           └── root/
│               └── etc/
│                   └── apt/
│                       └── apt.conf.d/
│                           └── 20auto-upgrades
├── group_vars/
│   ├── all.yml          # Common variables
│   ├── last0.yml        # last0-specific
│   └── lastx.yml        # lastx-specific
└── host_vars/
    ├── last01e.yml      # Host-specific configs
    └── last02e.yml
```

## Advanced Configuration Management

### 1. Conditional Configuration Based on Host

```yaml
# roles/matlab/tasks/main.yml
- name: Deploy MATLAB config for deployed units
  template:
    src: obs.api.Node.yml.j2
    dest: "{{ user_home }}/matlab/LAST/LAST_config/config/obs.api.Node.yml"
  when: inventory_hostname != 'last0'
```

### 2. Merging Configuration Files

```yaml
# If you need to merge configs (e.g., multiple sources)
- name: Read existing config
  slurp:
    src: /etc/app/config.yml
  register: existing_config
  when: config_file_exists.stat.exists

- name: Merge and deploy config
  template:
    src: config.yml.j2
    dest: /etc/app/config.yml
  vars:
    existing_settings: "{{ existing_config.content | b64decode | from_yaml | default({}) }}"
```

### 3. Configuration File Backups

Ansible automatically handles backups with the `backup` option:

```yaml
- name: Update configuration with backup
  lineinfile:
    path: /etc/app/config.conf
    line: "setting = value"
    backup: yes  # Creates backup with .bak extension
```

### 4. Validating Configuration Syntax

```yaml
# For YAML files
- name: Deploy YAML config
  template:
    src: config.yml.j2
    dest: /etc/app/config.yml
    validate: 'python3 -m yaml %s'

# For JSON files
- name: Deploy JSON config
  template:
    src: config.json.j2
    dest: /etc/app/config.json
    validate: 'python3 -m json.tool %s'

# For INI files
- name: Deploy INI config
  copy:
    src: config.ini
    dest: /etc/app/config.ini
    validate: 'python3 -c "import configparser; configparser.ConfigParser().read(\'%s\')"'
```

## Comparison: Bash vs Ansible for Config Files

| Feature | Bash | Ansible |
|---------|------|---------|
| **Idempotency** | Manual checks needed | Built-in |
| **Templating** | Heredocs, limited | Jinja2, powerful |
| **Variables** | Environment variables | Host/group vars, vault |
| **Validation** | Manual grep/sed | Built-in + custom validators |
| **Backups** | Manual `cp` | Automatic with `backup: yes` |
| **Diff View** | Manual `diff` | `--diff` flag |
| **Error Handling** | Manual checks | Structured error reporting |
| **Multi-host** | Loop scripts | Parallel execution |

## Migration Checklist for Config Files

- [ ] Identify all config files in `files/root/` → Convert to `copy` tasks
- [ ] Find all heredoc config generation → Convert to `template` tasks
- [ ] Find all `grep`/`sed` config edits → Convert to `lineinfile`/`blockinfile`
- [ ] Move static files to `roles/*/files/`
- [ ] Create templates in `roles/*/templates/`
- [ ] Extract hardcoded values to variables
- [ ] Add validation tasks for critical configs
- [ ] Test with `--check --diff` mode
- [ ] Document config file locations and purposes

## Summary

**Yes, Ansible is excellent for managing configuration files!** It handles all the patterns you're currently using:

✅ **Static files** → `copy` module  
✅ **Templated files** → `template` module  
✅ **Line edits** → `lineinfile` module  
✅ **Block edits** → `blockinfile` module  
✅ **Validation** → `stat`, `command`, or custom validators  
✅ **Host-specific** → `host_vars` or `inventory_hostname` in templates  

Ansible actually makes configuration file management **easier and more reliable** than bash because of built-in idempotency, better templating, and structured error handling.

