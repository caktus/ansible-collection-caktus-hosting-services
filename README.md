# Ansible Collection - caktus.hosting_services

A collection of useful Ansible roles for managing virtual and physical servers

We aim to support the following operating systems:

- Ubuntu 20.04
- Ubuntu 22.04

## `hosting_services.email_forwarding`

Forwards some or all mail via an external SMTP service such as SES, via the `Oefenweb.ansible-postfix` role.

```yaml
# playbook.yaml
- hosts: all
  become: yes
  tags: email
  roles:
    - caktus.hosting_services.email_forwarding
```

```yaml
# vars file
email_forwarding_smtp_host: ...
email_forwarding_smtp_user: AKI...
email_forwarding_smtp_password: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  ...

# Optionally send all mail for root to the configured address
email_forwarding_root_destination: "user@example.com"

# Optionally override the sender for all outgoing mail (not suitable if your
# app already sets an acceptable and more desirable From address):
email_forwarding_rewrite_sender: "yoursite+{{ inventory_hostname | replace('_', '-') }}@example.com"
```

Include required role in `requirements.yaml`:

```yaml
# requirements.yaml
roles:
  - name: oefenweb.postfix
    src: https://github.com/Oefenweb/ansible-postfix
```

## `hosting_services.os_updates`

Runs operating system updates and reboots the server, if needed.

```yaml
# playbook.yaml
- hosts: all
  become: yes
  tags: os_updates
  roles:
    - caktus.hosting_services.os_updates
```

```yaml
# vars file
aws_profile: ""

os_updates_reboot: true
os_updates_salt_hold: false
os_updates_ec2_instances: false
```

## `hosting_services.rsyslog_forwarding`

Forwards logs to an external syslog server via rsyslog.

```yaml
# playbook.yaml
- hosts: all
  become: yes
  tags: rsyslog
  roles:
    - caktus.hosting_services.rsyslog_forwarding
```

```yaml
# vars file
rsyslog_forwarding_endpoint: logsN.papertrailapp.com:NNNNN
```

## `hosting_services.smartd`

Installs and runs smartd tests periodically on all attached devices that support it.

```yaml
# playbook.yaml
- hosts: bare_metal
  become: yes
  tags: smartd
  roles:
    - caktus.hosting_services.smartd
```

```yaml
# vars file

# Define an admin email to receive notices from smartd:
smartd_admin_email: user@example.com

# Optionally override the smartd scan schedule. The default is to start a short self-test
# every day between 3-4am, and a long self test Saturdays between 4-5am.
smartd_scan_schedule: "(S/../.././03|L/../../6/04)"
```

## `hosting_services.statuscake_monitoring`

Add docs here.

## `hosting_services.aws_identity_center`

Defines account access in Ansible. The role renders the IAM Identity Center
CloudFormation template and can deploy it with a reviewed change set.

```yaml
# playbook.yaml
- hosts: aws
  connection: local
  gather_facts: false
  roles:
    - caktus.hosting_services.aws_identity_center
```

```yaml
# vars file
aws_sso_access:
  - logical_id: ExampleProjectAdmin
    state: present
    description: Administer the Example project account
    role_arn: arn:aws:iam::123456789012:role/ExampleProjectAdmin
    users:
      - alice
      - bob
```

## `hosting_services.users`

Enables passwordless sudo for all managed users and includes the `weareinteractive.users` role to do the heavy lifting.

```yaml
# playbook.yaml
- hosts: all
  become: yes
  tags: users
  roles:
    - caktus.hosting_services.users
```

```yaml
# vars file
# Remove default user. You might need to run your playbook initially with
# "-u ubuntu -e users_remove=[]" until the final users are provisioned.
users_remove:
  - ubuntu

# Users to provision on servers.
# Find your ssh key with: `cat ~/.ssh/id_*.pub` (should be one line)
# Optionally generate password via `mkpasswd -m sha-512 -R 2000000`
users:
  # in alphabetical order
  - username: ...
    password: $6$rounds=2000000$....
    authorized_keys:
      - ssh-ed25519 ...
# You can optionally override the default groups and shell or disable
# passwordless sudo, if needed:
# users_groups: [adm, dialout, docker, sudo]
# users_shell: /bin/bash
# users_enable_passwordless_sudo: no
```

Include required role in `requirements.yaml`:

```yaml
# requirements.yaml
roles:
  - src: weareinteractive.users
```

### Releasing

1. Bump the version in `pyproject.toml`:
   ```sh
   uv version --bump patch  # or --bump minor/major
   ```

2. Update the `version` field in `galaxy.yml` to match

3. Add release notes to `CHANGELOG.md`

4. Create a new release on GitHub:
   - Tag the version (e.g., `v0.2.1`)
   - Add the same release notes
   - Publish the release
