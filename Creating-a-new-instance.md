- Create the server using [Terraform](https://github.com/biodiversitydata-se/sbdi-install/blob/main/terraform). You need to run `terraform apply` twice for the security groups to be correct.

- Add the server to `[servers]` in the ansible inventory

- Add the server to the hosts-file on the gateways. The playbook uses the openstack command so it needs to run in an openstack environment.
  ```
  ansible-playbook -i inventories/prod etc_hosts_gateways.yml
  ```
- Add the server to knows_hosts on localhost. This will probably produce errors for the pipelines machines. The errors can be ignored.
  ```
  ansible-playbook -i inventories/prod known_hosts_local.yml
  ```
  After this it should be possible to connect to the new server using the ubuntu account:
  ```
  ssh -A -J live-gateways-1 ubuntu@live-X-1
  ```

- Add admin users to new server
  ```
  ansible-playbook -i inventories/prod admins.yml --limit "live-X-1" --extra-vars "ansible_user=ubuntu ansible_ssh_common_args='-J live-gateways-1'"
  ```
  After this it should be possible to connect to the new server using your admin account:
  ```
  ssh -A -J live-gateways-1 live-X-1
  ```

- Update your `~/.ssh/config` so the server is reachable using only `ssh live-X-1`. Something like this:
  ```
  Host live-X-1
      ProxyJump live-gateways-1
  ```

- Ansible privelege escalation may not work on Ubuntu 26 targets. The current work-around is to use passwordless sudo:
  ```
  sudo visudo -f /etc/sudoers.d/admins
  ```
  Add lines for admin users:
  ```
  admin1 ALL=(ALL) NOPASSWD: ALL
  admin2 ALL=(ALL) NOPASSWD: ALL
  ```

- Remove the authorized key that is added by openstack for the ubuntu user account
  ```
  ansible-playbook -i inventories/prod remove-nova-keys.yml --limit "live-X-1"
  ```

- Update and reboot server
  ```
  sudo apt update
  sudo apt upgrade
  sudo apt autoremove
  sudo reboot
  ```

- [Optional] Add the new server to `[backup-targets]` in the ansible inventory and run:
  ```
  ansible-playbook -i inventories/prod add_backup_key.yml --limit "live-X-1"
  ```

- [Optional] Mount /data to /dev/sdb1
  ```
  ansible-playbook -i inventories/prod mount_data_volume.yml --limit "live-X-1"
  ```
