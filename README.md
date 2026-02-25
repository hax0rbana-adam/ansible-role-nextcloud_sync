A simple role to install the nextcloud desktop client and uses the command line
interface to regularly synchronize the local content with the server.

# Examples
## Playbook
Here's an example of a playbook to set up this Nextcloud sync on the local
machine.  It does not require you have SSH running.

```yaml
- hosts: localhost
  connection: local
  become: true
  roles:
    - role: hax0rbana_adam.nextcloud_sync
      nextcloud_sync_username: "liwyatan"
      nextcloud_sync_password: "In real life, put your password in an Ansible vault, not your playbook"
      nextcloud_sync_remote_folder: "/ComputerClub/"
      nextcloud_sync_local_folder: "cs-club"
```

Here's an example of doing the same on remote hosts (whatever it in your
inventory).

```yaml
- hosts: all
  become: true
  remote_user: root
  roles:
    - role: hax0rbana_adam.nextcloud_sync
      nextcloud_sync_password: "In real life, put your password in an Ansible vault, not your playbook"
```

# Official repo location
All activity takes place on the official GitLab instance:
[https://gitlab.hax0rbana.org/public-repos/ansible/ansible-role-nextcloud_sync](https://gitlab.hax0rbana.org/public-repos/ansible/ansible-role-nextcloud_sync)

Any other hosting providers, such as GitHub.com and GitLab.com, are just mirrors
and we do not monitor the issue trackers over there.

# Support
## Matrix channel
You can also join our Matrix channel: #ansible:hax0rbana.org

This is a good place to ask questions or make requests without having to sign
up for another account.

# Contributing
See [contributor guidelines](CONTRIBUTING.md).

# License
This project is licensed under MIT License. See [LICENSE](LICENSE) for more details.
