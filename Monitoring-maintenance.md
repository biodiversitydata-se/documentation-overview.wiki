Bump versions if necessary:
- Prometheus
- Grafana
- Grafana Dashboards
- Blackbox
- Loki
- Loki docker plugin. Since it requires restarting the docker service on all swarm nodes it is best done while [running system updates](../Running-system-updates-(apt)).
  ```
  # Verify version:
  docker plugin inspect loki
  ```
  ```
  # Upgrade:
  docker plugin disable loki --force
  docker plugin upgrade loki grafana/loki-docker-driver:3.2.1 --grant-all-permissions
  docker plugin enable loki
  systemctl restart docker
  ```
- node_exporter
- CAdvisor
- [Matomo and MariaDB](https://github.com/biodiversitydata-se/sbdi-install/blob/main/ansible/roles/matomo/README.md#updating)
