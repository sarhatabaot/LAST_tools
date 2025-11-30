# Ansible Conversion Examples

This document provides concrete examples of how to convert LAST tools sections to Ansible.

## Example 1: APT Configuration (Fully Portable)

### Current Bash (`sections/apt.sh`)

```bash
function apt_enforce() {
    if [ ! -f "${apt_config_file}" ]; then
        mkdir -p "$(dirname "${apt_config_file}")"
        {
            echo 'Acquire::http::Proxy "http://bcproxy.weizmann.ac.il:8080";'
            echo 'Acquire::https::Proxy "http://bcproxy.weizmann.ac.il:8080";'
        } > ${apt_config_file}
        chmod 644 ${apt_config_file}
    fi
    
    apt update
}
```

### Ansible Equivalent

```yaml
# roles/apt/tasks/main.yml
- name: Ensure apt config directory exists
  file:
    path: /etc/apt
    state: directory

- name: Configure apt proxy
  blockinfile:
    path: /etc/apt/apt.conf
    block: |
      Acquire::http::Proxy "{{ last_proxy_http }}";
      Acquire::https::Proxy "{{ last_proxy_https }}";
    marker: "# {mark} ANSIBLE MANAGED BLOCK"
    create: yes
    mode: '0644'

- name: Update apt cache
  apt:
    update_cache: yes
    cache_valid_time: 3600
```

## Example 2: Package Installation (Fully Portable)

### Current Bash (`sections/ubuntu-packages.sh`)

```bash
function ubuntu_packages_enforce() {
    LAST_TOOL_QUIET=true ubuntu_packages_check
    apt --no-show-upgraded update
    if [ ${#ubuntu_packages_missing[*]} -gt 0 ]; then
        message_info "Installing: ${ubuntu_packages_missing[*]}"
        apt install -y "${ubuntu_packages_missing[@]}"    
    fi
}
```

### Ansible Equivalent

```yaml
# roles/ubuntu-packages/tasks/main.yml
- name: Read package list
  slurp:
    src: "{{ playbook_dir }}/../files/ubuntu-packages"
  register: package_file

- name: Extract package names (remove comments and empty lines)
  set_fact:
    ubuntu_packages: "{{ package_file.content | b64decode | split('\n') | 
                          select('match', '^[^#]') | 
                          select('match', '.+') | 
                          map('trim') | list }}"

- name: Install Ubuntu packages
  apt:
    name: "{{ ubuntu_packages }}"
    state: present
    update_cache: yes
```

## Example 3: System Service Management (Fully Portable)

### Current Bash (`lib/service.sh`)

```bash
function service_enforce() {
    local service="${1}"
    local scope="${2}"
    
    local system_file="/lib/systemd/system/${service}.service"
    local our_file="$(module_locate files/root/lib/systemd/system/${service}.service)"
    
    ln -sf "${our_file}" "${system_file}"
    systemctl daemon-reload
    
    if systemctl enable ${service}; then
        systemctl start ${service}
    fi
}
```

### Ansible Equivalent

```yaml
# roles/services/tasks/main.yml
- name: Deploy systemd service files
  copy:
    src: "{{ item }}.service"
    dest: /etc/systemd/system/{{ item }}.service
    mode: '0644'
  loop: "{{ systemd_services }}"
  notify: reload systemd

- name: Enable and start services
  systemd:
    name: "{{ item.name }}"
    enabled: "{{ item.enabled | default(true) }}"
    state: "{{ item.state | default('started') }}"
    daemon_reload: yes
  loop: "{{ systemd_services }}"
  when: item.scope | default('all') in [group_names, 'all']

- name: reload systemd
  systemd:
    daemon_reload: yes
```

## Example 4: Network Configuration (Hybrid Approach)

### Current Bash (`sections/network.sh`)

```bash
function network_enforce() {
    local plan="/etc/netplan/99_last_network.yaml"
    network_set_defaults
    
    cat <<- EOF > "${tmp}"
    network:
        version: 2
        renderer: networkd
        ethernets:
          ${network_interface}:
            dhcp4: false
            addresses:
             - ${network_local_ipaddr}/${network_prefix}
            gateway4: ${network_gateway}
            nameservers:
              addresses: [132.77.4.1, 132.77.22.1]
    EOF
    
    cp "${tmp}" "${plan}"
    netplan apply
}
```

### Ansible Equivalent

```yaml
# roles/network/tasks/main.yml
- name: Get network interface MAC address
  shell: ip -o link show | grep link/ether | grep ': enp67s0' | awk '{print $17}'
  register: interface_mac
  changed_when: false

- name: Lookup hostname and IP from MAC map
  set_fact:
    network_info: "{{ lookup('file', 'files/MACmap') | 
                       select('match', interface_mac.stdout) | 
                       first | split() }}"

- name: Generate netplan configuration
  template:
    src: netplan.j2
    dest: /etc/netplan/99_last_network.yaml
    mode: '0644'
  vars:
    interface: "{{ network_interface | default('enp67s0') }}"
    ip_address: "{{ network_info[1] }}"
    gateway: "{{ network_info[1] | ansible.utils.ipaddr('network/24') | ansible.utils.ipaddr('1') }}"

- name: Apply netplan
  command: netplan apply
  changed_when: true

# roles/network/templates/netplan.j2
network:
    version: 2
    renderer: networkd
    ethernets:
      {{ interface }}:
        dhcp4: false
        addresses:
         - {{ ip_address }}/24
        gateway4: {{ gateway }}
        nameservers:
          addresses: [132.77.4.1, 132.77.22.1]
          search: [wisdom.weizmann.ac.il, wismain.weizmann.ac.il, weizmann.ac.il]
```

### Keep Network Validation in Bash

```yaml
# roles/network/tasks/validate.yml
- name: Validate network connectivity
  script: scripts/network-validate.sh
  register: network_validation
  failed_when: network_validation.rc != 0
```

```bash
#!/bin/bash
# scripts/network-validate.sh
# Keep the complex ping/wget validation logic from network_check()
```

## Example 5: MATLAB Installation (Hybrid Approach)

### Ansible for File Management

```yaml
# roles/matlab/tasks/main.yml
- name: Ensure MATLAB installation directory exists
  file:
    path: /usr/local/MATLAB/{{ matlab_release }}
    state: directory
    mode: '0755'

- name: Deploy MATLAB license file
  copy:
    src: "matlab-releases/{{ matlab_release }}/licenses/license_{{ inventory_hostname_short }}_{{ wis_account }}_{{ matlab_release }}.lic"
    dest: /usr/local/MATLAB/{{ matlab_release }}/licenses/
    mode: '0644'
  when: matlab_license_file is defined

- name: Deploy MATLAB startup script
  template:
    src: startup.m.j2
    dest: "{{ user_home }}/matlab/startup.m"
    owner: "{{ user_name }}"
    group: "{{ user_group }}"
    mode: '0644'

- name: Install MATLAB (if not already installed)
  script: scripts/matlab-install.sh
  args:
    creates: /usr/local/MATLAB/{{ matlab_release }}/bin/matlab
  vars:
    matlab_release: "{{ matlab_release }}"
    matlab_container: "{{ matlab_container_path }}"
    installation_key: "{{ matlab_installation_key }}"
```

### Keep Installation Script in Bash

```bash
#!/bin/bash
# scripts/matlab-install.sh
# Keep the complex silent installation logic from matlab_installation_enforce()
# This handles the installer input file, activation, etc.
```

## Example 6: User Management (Fully Portable)

### Current Bash (`sections/user.sh`)

```bash
function user_enforce() {
    if ! id "${user_name}" >&/dev/null; then
        useradd -m -s /bin/bash "${user_name}"
    fi
    
    usermod -aG sudo "${user_name}"
    chown -R "${user_name}.${user_group}" "${user_home}"
}
```

### Ansible Equivalent

```yaml
# roles/user/tasks/main.yml
- name: Create LAST user
  user:
    name: "{{ last_user_name }}"
    shell: /bin/bash
    home: "{{ last_user_home }}"
    groups: sudo
    append: yes
    create_home: yes

- name: Set user home directory permissions
  file:
    path: "{{ last_user_home }}"
    owner: "{{ last_user_name }}"
    group: "{{ last_user_group }}"
    recurse: yes
```

## Example 7: Crontab Management (Fully Portable)

### Current Bash (`sections/crontab.sh`)

```bash
function crontab_enforce() {
    (crontab -l 2>/dev/null; echo "0 2 * * * /usr/local/bin/backup.sh") | crontab -
}
```

### Ansible Equivalent

```yaml
# roles/crontab/tasks/main.yml
- name: Add backup cron job
  cron:
    name: "LAST backup"
    minute: "0"
    hour: "2"
    job: "/usr/local/bin/backup.sh"
    user: "{{ last_user_name }}"
```

## Example 8: Hostname Configuration (Fully Portable)

### Current Bash (`sections/hostname.sh`)

```bash
function hostname_enforce() {
    local expected_hostname
    expected_hostname=$(macmap_get_local_hostname)
    hostnamectl set-hostname "${expected_hostname}"
}
```

### Ansible Equivalent

```yaml
# roles/hostname/tasks/main.yml
- name: Set system hostname
  hostname:
    name: "{{ inventory_hostname }}"
```

## Example 9: Dependency Management

### Current Bash (Topological Sorting)

```bash
# sections_ordered_sections() handles dependencies
sections_register_section "apt" "Configures Apt" "profile network"
```

### Ansible Equivalent

```yaml
# playbooks/site.yml
- hosts: all
  roles:
    - role: profile
      tags: [profile, apt, network]
    
    - role: network
      tags: [network, apt]
      when: network_role is defined
    
    - role: apt
      tags: [apt]
      dependencies:
        - profile
        - network
    
    - role: ubuntu-packages
      tags: [ubuntu-packages]
      dependencies:
        - apt
```

## Example 10: Section Selection (Tags)

### Current Bash

```bash
last-tool enforce apt network matlab
```

### Ansible Equivalent

```bash
ansible-playbook site.yml --tags "apt,network,matlab"
```

## Example 11: Check Mode

### Current Bash

```bash
last-tool check apt network
```

### Ansible Equivalent

```bash
ansible-playbook check.yml --tags "apt,network" --check --diff
```

## Example 12: MAC Address Lookup (Custom Lookup Plugin)

### Create Custom Lookup Plugin

```python
# lookup_plugins/macmap.py
from ansible.plugins.lookup import LookupBase
from ansible.errors import AnsibleError

class LookupModule(LookupBase):
    def run(self, terms, variables=None, **kwargs):
        mac_address = terms[0]
        lookup_type = terms[1] if len(terms) > 1 else 'hostname'
        
        macmap_file = self.find_file_in_search_path(variables, 'files', 'MACmap')
        
        if not macmap_file:
            raise AnsibleError("MACmap file not found")
        
        with open(macmap_file, 'r') as f:
            for line in f:
                if line.strip().startswith('#'):
                    continue
                parts = line.strip().split()
                if len(parts) >= 3 and parts[0] == mac_address:
                    if lookup_type == 'hostname':
                        return [parts[2]]
                    elif lookup_type == 'ip':
                        return [parts[1]]
        
        raise AnsibleError(f"MAC address {mac_address} not found in MACmap")
```

### Usage in Playbook

```yaml
- name: Get hostname from MAC address
  set_fact:
    hostname: "{{ lookup('macmap', interface_mac.stdout, 'hostname') }}"
    ip_address: "{{ lookup('macmap', interface_mac.stdout, 'ip') }}"
```

## Example 13: Configuration File Management (Fully Portable)

### Current Bash - Multiple Config File Patterns

```bash
# From sections/apt.sh - Static file copy
delivered_config="$(module_locate files/root/etc/apt/apt.conf.d/20auto-upgrades)"
config="/etc/apt/apt.conf.d/20auto-upgrades"
if ! diff "${delivered_config}" "${config}" >& /dev/null; then
    cp "${delivered_config}" "${config}"
fi

# From sections/matlab.sh - Generated config
cat > ${config_file} << EOF
ProjectName: LAST
Name: Neot Smadar
Mounts: 12
Id: 1
EOF

# From sections/user.sh - Line-based config
echo "load-module module-loopback latency_msec=1" > "${config_file}"
```

### Ansible Equivalent - All Patterns

```yaml
# roles/apt/tasks/main.yml - Static file
- name: Deploy apt auto-upgrades configuration
  copy:
    src: files/root/etc/apt/apt.conf.d/20auto-upgrades
    dest: /etc/apt/apt.conf.d/20auto-upgrades
    mode: '0644'

# roles/matlab/tasks/main.yml - Templated config
- name: Deploy MATLAB node configuration
  template:
    src: templates/obs.api.Node.yml.j2
    dest: "{{ user_home }}/matlab/LAST/LAST_config/config/obs.api.Node.yml"
    owner: "{{ user_name }}"
    group: "{{ user_group }}"
    mode: '0644'

# Template: roles/matlab/templates/obs.api.Node.yml.j2
ProjectName: {{ last_project_name | default('LAST') }}
Name: {{ last_observatory_name | default('Neot Smadar') }}
Mounts: {{ last_mounts | default(12) }}
Id: {{ last_node_id | default(1) }}

# roles/user/tasks/main.yml - Line-based config
- name: Configure pulseaudio loopback module
  lineinfile:
    path: "{{ user_home }}/.config/pulse/default.pa"
    line: "load-module module-loopback latency_msec=1"
    create: yes
    owner: "{{ user_name }}"
    group: "{{ user_group }}"
    mode: '0644'
```

**See `ANSIBLE_CONFIG_FILE_MANAGEMENT.md` for comprehensive config file management guide.**

## Migration Checklist

- [ ] Create Ansible project structure
- [ ] Convert `apt.sh` → `roles/apt`
- [ ] Convert `ubuntu-packages.sh` → `roles/ubuntu-packages`
- [ ] Convert `user.sh` → `roles/user`
- [ ] Convert `hostname.sh` → `roles/hostname`
- [ ] Convert `time.sh` → `roles/time`
- [ ] Convert `ssh.sh` → `roles/ssh`
- [ ] Convert `crontab.sh` → `roles/crontab`
- [ ] Convert `filesystems.sh` → `roles/filesystems`
- [ ] Convert `ubuntu-services.sh` → `roles/services`
- [ ] Convert `network.sh` → `roles/network` (hybrid)
- [ ] Convert `matlab.sh` → `roles/matlab` (hybrid)
- [ ] Convert `postgres.sh` → `roles/postgres`
- [ ] **Identify and convert all configuration files** (see config management guide)
- [ ] Create custom lookup plugin for MAC mapping
- [ ] Create inventory file with host groups
- [ ] Create group_vars and host_vars
- [ ] Test with `--check` mode
- [ ] Document remaining bash scripts
- [ ] Update deployment process

