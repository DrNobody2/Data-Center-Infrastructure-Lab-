# Project 02 - Infrastructure Monitoring & Failure Detection

After getting my Dell PowerEdge operational in Project 01, I wanted to build something that could actually monitor the server and detect problems without me constantly checking it manually.

I used a Raspberry Pi 5 as a dedicated monitoring station, capable of checking service availability and displaying live hardware performance from the Dell over my private network.

The goal was to build a centralized monitoring environment, troubleshoot connectivity problems, and simulate an application failure to see how the monitoring system responded.

## Hardware Used

| Hardware | Purpose |
|---|---|
| Dell PowerEdge SC1435 | Monitored server |
| Raspberry Pi 5 (16GB RAM) | Dedicated monitoring station |
| Cisco SG102-24 | Network connectivity |
| Windows Desktop | Remote administration |

## Software Used

- Ubuntu Linux
- Debian Linux
- Docker
- Uptime Kuma
- Nginx
- Prometheus
- Node Exporter
- Grafana
- UFW
- firewalld

## Network Configuration

All three machines communicate through a dedicated private Ethernet network connected to the Cisco switch.

| Device | IP Address |
|---|---|
| Dell PowerEdge | 10.10.10.10 |
| Raspberry Pi | 10.10.10.20 |
| Windows Desktop | 10.10.10.30 |
| Subnet | 255.255.255.0 |

The Dell does not have direct internet access. Required installation packages were downloaded on my Windows machine and transferred to the server using SCP.

The Raspberry Pi maintains internet access through Wi-Fi while communicating with the Dell through Ethernet.

## Monitoring Station Deployment

I configured the Raspberry Pi with a static Ethernet IP address, enabled SSH for remote administration, and installed Docker.

### Network Configuration and Verification

```bash
ip addr
ip route
nmcli connection show
sudo netplan get ethernets
```

During the network configuration, DHCP was conflicting with the static Ethernet configuration. I disabled DHCP on the Ethernet interface and applied the updated Netplan configuration.

```bash
sudo netplan set ethernets.eth0.dhcp4=false
sudo netplan set ethernets.eth0.dhcp6=false
sudo netplan apply
```

I verified communication between the Raspberry Pi and the Dell.

```bash
ping -c 4 10.10.10.10
ip route get 10.10.10.10
```

### Remote Administration

I installed and enabled SSH on the Raspberry Pi.

```bash
sudo apt install openssh-server
sudo systemctl enable --now ssh.socket
```

Both Linux machines could then be administered remotely from my Windows workstation.

```bash
ssh anonymous@10.10.10.20
ssh debian-server@10.10.10.10
```

### Docker Installation

```bash
sudo apt install docker.io
sudo systemctl enable --now docker
sudo docker run hello-world
```

The hello-world container was used to verify that Docker was functioning correctly.

## Uptime Kuma Deployment

I deployed Uptime Kuma inside a Docker container with persistent storage.

```bash
sudo docker run -d --name uptime-kuma --restart unless-stopped -p 10.10.10.20:3001:3001 -v uptime-kuma:/app/data louislam/uptime-kuma:2
```

I verified the running container using:

```bash
sudo docker ps
```

I configured three separate monitors for the Dell.

| Monitor | Protocol | Destination |
|---|---|---|
| Network Connectivity | ICMP | 10.10.10.10 |
| SSH Availability | TCP | 10.10.10.10:22 |
| Hardware Inventory | HTTP | 10.10.10.10:80 |

Each monitor was configured with a 30-second monitoring interval and two retries before officially declaring a service unavailable.

This allowed me to monitor individual services instead of relying entirely on whether the server responded to a ping.

### Availability Monitoring Dashboard

<img width="1919" height="951" alt="image" src="https://github.com/user-attachments/assets/5dc0eb63-f835-4489-a3be-04223de3b350" />


## Internal Web Server

I installed Nginx on the Dell using offline Debian installation packages.

Since the server does not have internet access, I first identified the required packages using APT.

```bash
apt-get --print-uris --no-install-recommends install nginx
```

The packages were downloaded externally, transferred using SCP, and installed using dpkg.

### Service Verification

```bash
systemctl status nginx
ss -lntp | grep :80
curl -I http://localhost
```

I then created a basic internal hardware inventory webpage.

```bash
nano /var/www/html/inventory.html
```

The webpage contains server specifications, network equipment, and previous storage diagnostic results.

It also provides an HTTP endpoint for Uptime Kuma to monitor.

## Troubleshooting Conflicting Firewall Policies

This was probably the most frustrating part of the entire project.

Nginx was running, port 80 was listening, and local HTTP requests returned a successful response. However, other devices on the network could not access the webpage.

I investigated several possible causes before making additional configuration changes.

### Service and Network Diagnostics

```bash
systemctl status nginx
ss -lntp | grep :80
curl --noproxy '*' -I http://10.10.10.10
ip route get 10.10.10.20
```

The results confirmed that Nginx was operational and the server had the correct return route.

### Firewall Diagnostics

```bash
ufw status numbered
iptables -nvL INPUT
iptables -nvL OUTPUT
iptables -nvL ufw-user-input
```

I configured UFW to permit HTTP traffic from the private lab network.

```bash
ufw allow in on enp1s0 from 10.10.10.0/24 to any port 80 proto tcp
```

Despite the rule accepting incoming packets, the webpage was still inaccessible.

Further investigation of the firewall configuration revealed the problem.

```bash
nft list ruleset
firewall-cmd --get-active-zones
```

The server had both UFW and firewalld managing firewall rules.

Although UFW permitted HTTP traffic, the firewalld configuration was still interfering with the connection.

### Firewall Resolution

```bash
firewall-cmd --zone=public --add-rich-rule='rule family="ipv4" source address="10.10.10.0/24" service name="http" accept'
```

The webpage became accessible after the firewalld configuration was corrected.

The permanent configuration was added to preserve the rule.

```bash
firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="10.10.10.0/24" service name="http" accept'
```

Apparently, one firewall wasn't enough for this server.

## Controlled Application Failure

To test the monitoring system, I deliberately stopped the Nginx service without shutting down the server.

```bash
systemctl stop nginx
```

Uptime Kuma detected the failed HTTP connection and changed the inventory monitor from UP to PENDING and eventually DOWN.

During the outage, the connectivity and SSH monitors remained operational.

| Monitor | During Outage |
|---|---|
| ICMP Connectivity | UP |
| SSH | UP |
| HTTP | DOWN |

The monitoring system reported the following error:

```text
ECONNREFUSED 10.10.10.10:80
```

This demonstrated that the monitoring system could distinguish an individual application failure from an entire server failure.

I then restarted Nginx to restore the service.

```bash
systemctl start nginx
```

## Hardware Performance Monitoring

Availability monitoring was useful, but it did not provide information about what was happening internally on the server.

For this, I deployed Node Exporter, Prometheus, and Grafana.

### Node Exporter Installation

I identified the required Debian installation package.

```bash
apt-get --print-uris --no-install-recommends install prometheus-node-exporter
```

The package was downloaded on Windows and transferred to the Dell using SCP.

```powershell
scp "$env:USERPROFILE\Downloads\prometheus-node-exporter_1.9.0-1+b4_amd64.deb" debian-server@10.10.10.10:/tmp/
```

I installed the package and verified the service.

```bash
dpkg -i /tmp/prometheus-node-exporter_1.9.0-1+b4_amd64.deb
systemctl status prometheus-node-exporter
```

Node Exporter exposes Linux hardware and operating system metrics through TCP port 9100.

### Firewall Configuration

I configured both firewalls to permit metric collection specifically from the Raspberry Pi.

```bash
ufw allow in on enp1s0 from 10.10.10.20 to any port 9100 proto tcp
```

```bash
firewall-cmd --zone=public --add-rich-rule='rule family="ipv4" source address="10.10.10.20/32" port port="9100" protocol="tcp" accept'
```

```bash
firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="10.10.10.20/32" port port="9100" protocol="tcp" accept'
```

### Metrics Verification

I verified that Node Exporter was exposing metrics locally.

```bash
curl -s http://localhost:9100/metrics
```

I then verified that the Raspberry Pi could remotely retrieve those measurements.

```bash
curl -sS --connect-timeout 5 http://10.10.10.10:9100/metrics
```

Specific hardware metrics could also be filtered directly from the endpoint.

```bash
curl -s http://10.10.10.10:9100/metrics | grep -E '^node_(memory_MemTotal_bytes|memory_MemAvailable_bytes|load1|load5|load15|boot_time_seconds) '
```
### Firewall and Metrics Verification

The screenshot below shows successful firewall rule configuration for port 9100 and the raw memory and system load metrics retrieved from Node Exporter on the Dell.

<img width="984" height="331" alt="firewall-and-metrics-verification" src="https://github.com/user-attachments/assets/49691d55-92ec-4abe-8a82-5808cc61a8e8" />

## Prometheus Deployment

Prometheus was installed directly on the Raspberry Pi to automatically collect and store the Dell's hardware measurements.

```bash
sudo apt update
sudo apt install prometheus --no-install-recommends -y
systemctl status prometheus
```
### Prometheus Service Verification

<img width="959" height="534" alt="download" src="https://github.com/user-attachments/assets/fa9c0aca-86e7-4114-9d9f-79cc292d6f38" />

I verified that Prometheus was successfully installed, running, and enabled to start automatically. At the time of verification, the service was consuming approximately 42.3 MB of memory.



Before modifying the configuration, I created a backup.

```bash
sudo cp /etc/prometheus/prometheus.yml /etc/prometheus/prometheus.yml.bak
```

I then edited the Prometheus configuration.

```bash
sudo nano /etc/prometheus/prometheus.yml
```

The following job was added under the existing scrape_configs section.

```yaml
  - job_name: 'dell-poweredge'
    scrape_interval: 15s
    static_configs:
      - targets: ['10.10.10.10:9100']
```

This configured Prometheus to retrieve hardware metrics from the Dell every 15 seconds.

I also removed the unused default local Node Exporter target since the Raspberry Pi was intended to function as the monitoring station rather than the monitored machine.

### Configuration Validation

```bash
promtool check config /etc/prometheus/prometheus.yml
sudo systemctl restart prometheus
```

I verified through the Prometheus targets interface that the Dell was successfully being monitored.

## Grafana Deployment

I deployed Grafana inside a Docker container on the Raspberry Pi.

```bash
sudo docker run -d --name grafana --restart unless-stopped -p 10.10.10.20:3000:3000 -v grafana-storage:/var/lib/grafana grafana/grafana
```

Initially, Grafana was inaccessible through the browser. I inspected the container logs to investigate.

```bash
sudo docker ps
sudo docker logs --tail 40 grafana
```

The logs showed Grafana initializing and installing its plugins. The web interface became available after startup completed.

### Data Source Configuration

I connected Grafana to the Prometheus instance running on the Raspberry Pi.

| Setting | Value |
|---|---|
| Data Source | Prometheus |
| Server URL | http://10.10.10.20:9090 |
| Scrape Interval | 15 seconds |
| Monitored Instance | 10.10.10.10:9100 |

Rather than developing a dashboard from scratch, I imported the community Node Exporter Full dashboard (ID 1860) and configured it to display measurements from the Dell.

Dashboard source: https://grafana.com/grafana/dashboards/1860-node-exporter-full/

### Live Hardware Monitoring Dashboard

<img width="1919" height="943" alt="image" src="https://github.com/user-attachments/assets/55385c12-141c-4187-9de0-113afaa487e7" />

The dashboard displays live measurements from the Dell, including:

- CPU utilization
- CPU core count
- System load
- Memory utilization
- Swap utilization
- Disk capacity
- Disk activity
- Network throughput
- System uptime
- Resource pressure

### Initial Hardware Readings

| Metric | Recorded Value |
|---|---|
| CPU Cores | 4 |
| CPU Utilization | 2.7% |
| Total RAM | 966 MiB |
| RAM Utilization | 55.4% |
| Root Filesystem Capacity | 145 GiB |
| Root Filesystem Usage | 6.4% |
| Swap Utilization | 0.1% |
| Server Uptime | 3.8 hours |

These measurements were captured during initial dashboard verification and represent a snapshot of the server's performance.

Seeing live hardware measurements from a server this old was easily my favorite part of the project.

## Monitoring Architecture

```mermaid
flowchart TD
    SW[Cisco SG102-24 Switch]
    PC[Windows Administration Workstation]

    subgraph Dell["Dell PowerEdge - 10.10.10.10"]
        SSH[SSH - Port 22]
        NGINX[Nginx - Port 80]
        NE[Node Exporter - Port 9100]
    end

    subgraph Pi["Raspberry Pi - 10.10.10.20"]
        UK[Uptime Kuma - Port 3001]
        PROM[Prometheus - Port 9090]
        GRAF[Grafana - Port 3000]
    end

    PC --- SW
    SW --- Dell
    SW --- Pi

    UK -->|Availability checks| SSH
    UK -->|HTTP checks| NGINX
    PROM -->|Collects metrics every 15s| NE
    GRAF -->|Queries metrics| PROM
```

| Component | Function |
|---|---|
| Uptime Kuma | Checks service availability |
| Node Exporter | Exposes system metrics |
| Prometheus | Collects and stores metrics |
| Grafana | Visualizes current and historical metrics |

Uptime Kuma and Grafana run inside Docker containers on the Raspberry Pi, while Prometheus runs directly on Ubuntu.

Node Exporter and Nginx run on the Dell.

## What I Learned

- Configuring static network interfaces
- Managing remote Linux systems through SSH
- Transferring installation packages using SCP
- Installing software on an offline server
- Deploying and managing Docker containers
- Managing Linux services with systemd
- Diagnosing conflicting firewall configurations
- Inspecting listening ports and network routes
- Configuring service availability monitors
- Performing controlled application failure tests
- Investigating container startup issues
- Configuring Prometheus monitoring targets
- Connecting Grafana to a monitoring data source
- Understanding the difference between availability and performance monitoring

## Final Result

The Raspberry Pi now functions as a dedicated monitoring station for the Dell PowerEdge, providing both service availability monitoring and live hardware performance measurements.

The monitoring environment allows me to remotely observe the server's internal performance, detect unavailable services, and investigate infrastructure problems without needing physical access to the server.

The core monitoring deployment is operational. Extended load testing and full reboot verification were not performed as part of this project.
