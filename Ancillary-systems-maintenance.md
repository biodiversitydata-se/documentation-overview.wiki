Bump versions if necessary:
- Monitoring
  - [Prometheus](https://prometheus.io/download/)
  - [Grafana](https://grafana.com/grafana/download)
  - [Grafana Dashboards](https://grafana.com/grafana/dashboards/)
  - [Blackbox](https://prometheus.io/download/)
  - [Loki](https://grafana.com/docs/loki/latest/release-notes/), https://github.com/grafana/loki/releases
  - [Loki docker plugin](https://hub.docker.com/r/grafana/loki-docker-driver/tags). Since it requires restarting the docker service on all swarm nodes it is best done while [running system updates](Running-system-updates-(apt)).
    ```
    # Verify version:
    docker plugin inspect loki
    ```
    ```
    # Upgrade:
    docker plugin disable loki --force
    docker plugin upgrade loki grafana/loki-docker-driver:3.4.3-amd64 --grant-all-permissions --skip-remote-check
    docker plugin enable loki
    systemctl restart docker
    ```
  - [Grafana Alloy](https://github.com/grafana/alloy/releases)
  - [node_exporter](https://prometheus.io/download/)
  - [CAdvisor](https://github.com/google/cadvisor/releases)
- [Metabase](https://github.com/metabase/metabase/releases) and [analytics-db](https://www.postgresql.org/docs/release/)
- [Matomo and MariaDB](https://github.com/biodiversitydata-se/sbdi-install/blob/main/ansible/roles/matomo/README.md#updating)
- [Mailserver](https://github.com/docker-mailserver/docker-mailserver)