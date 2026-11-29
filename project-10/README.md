# Project 10: Load Balancer Solution with Nginx and SSL/TLS

A hands-on project where I learn DevOps by building and running real infrastructure on AWS, and documenting every step along the way.

## Overview

In [Project 8](https://github.com/Dubemox/Devops-Projects/tree/main/project-8), I used Apache as a load balancer. In this project, I replaced it with **Nginx**, another very popular web server and load balancer, and secured the connection with **SSL/TLS** so users reach the site over HTTPS.

SSL/TLS encrypts the traffic between the user's browser and the server, so it can't be read or tampered with on the way. The certificate comes from Let's Encrypt, a free certificate authority. TLS ends at the load balancer, and the traffic from the load balancer to the web servers travels as plain HTTP over the private network.

```mermaid
flowchart LR
    U["User's browser"] -- "HTTPS 443" --> LB["Nginx load balancer<br/>(Ubuntu EC2, Elastic IP)<br/>TLS ends here"]
    LB -- "HTTP 80<br/>private network" --> W1["Web server 1"]
    LB -- "HTTP 80<br/>private network" --> W2["Web server 2"]
```

## Goals

- Configure Nginx as a load balancer in front of two web servers
- Point a domain name at the load balancer
- Secure the site with a free SSL/TLS certificate

## Environment

| Item | Value |
|------|-------|
| Cloud provider | AWS (free tier) |
| Region | eu-north-1 |
| Load balancer | Ubuntu Server 26.04 LTS EC2 instance running Nginx |
| Web servers | Two web servers from the earlier projects |
| Instance type | t3.micro |
| Domain | `dubemox.duckdns.org` (free DuckDNS subdomain) |
| Certificate | Let's Encrypt, issued with Certbot |
| Connection | SSH from Windows PowerShell |

---

## Step 1: Configuring Nginx as a Load Balancer

### Launching the instance

I created an EC2 instance running Ubuntu Server 26.04 LTS and named it `Nginx`. In its security group, I opened:

- **TCP port 80** for HTTP connections
- **TCP port 443** for secured HTTPS connections

![Nginx EC2 instance](instance.png)

### Setting up local DNS names

I updated the `/etc/hosts` file so the load balancer can refer to the web servers by name:

```bash
sudo vi /etc/hosts
```

```text
<WebServer1-Private-IP> Web1
<WebServer2-Private-IP> Web2
```

### Installing Nginx

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl status nginx
```

![Nginx running](status.png)

### Configuring the load balancer

I edited the main Nginx configuration file directly:

```bash
sudo vi /etc/nginx/nginx.conf
```

Inside the `http { ... }` block, I added:

```nginx
upstream myproject {
    server Web1 weight=5;
    server Web2 weight=5;
}

server {
    listen 80;
    server_name <your-domain> www.<your-domain>;

    location / {
        proxy_pass http://myproject;
    }
}
```

| Setting | Meaning |
|---------|---------|
| `upstream myproject` | The group of web servers that share the traffic |
| `weight=5` | The share of traffic each server gets. Equal weights mean an equal split |
| `proxy_pass` | Forwards incoming requests to the upstream group |

In the same `http` block, I commented out this line so the default Nginx page doesn't take over:

```nginx
#include /etc/nginx/sites-enabled/*;
```

I tested the configuration and restarted Nginx:

```bash
sudo nginx -t
sudo systemctl restart nginx
```

---

## Step 2: Configuring a Secured Connection Using SSL/TLS Certificates

### Domain name and Elastic IP

A certificate is issued for a domain name, so I needed a domain that points to the load balancer. An EC2 instance's public IP changes whenever it is stopped and started, so first I allocated an **Elastic IP** (a fixed public IP) and associated it with the Nginx instance:

![Elastic IP](elastic.png)

I created a free subdomain, `dubemox.duckdns.org`, on DuckDNS and pointed it at the Elastic IP.

I confirmed that the domain reaches my load balancer over HTTP:

![Site reachable over HTTP through the domain](domain.png)

### Updating the server name

I edited the Nginx configuration so the `server_name` is my domain:

```bash
sudo vi /etc/nginx/nginx.conf
```

```nginx
server_name dubemox.duckdns.org;
```

![Nginx configuration with the domain name](server-name.png)

*(DuckDNS subdomains don't have a `www.` version, so only the main name is used.)*

### Installing Certbot

Certbot is the tool that requests and installs Let's Encrypt certificates. I installed it with `snap`:

```bash
sudo systemctl status snapd
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
certbot --version
```

![snapd status](status-0.png)

### Requesting the certificate

```bash
sudo certbot --nginx
```

Certbot asked for my email address and for agreement to the terms of service, and let me choose the domain. It then obtained the certificate and updated the Nginx configuration automatically, adding HTTPS on port 443 and a redirect from HTTP to HTTPS.

![Certificate issued](success.png)

### Testing HTTPS

I opened the site over HTTPS in my browser:

```text
https://dubemox.duckdns.org/index.php
```

![Site secured with HTTPS](https.png)

Let's Encrypt certificates expire after a short time, so Certbot renews them automatically. I can check that renewal works with:

```bash
sudo certbot renew --dry-run
```

---

## Troubleshooting & Lessons Learned

- If Certbot fails, check that the domain points at the load balancer's Elastic IP and that ports 80 and 443 are open in the security group.
- If the default Nginx page appears instead of the website, check that the `include /etc/nginx/sites-enabled/*;` line is commented out and restart Nginx.
- If the load balancer returns a `502 Bad Gateway` error, check the `/etc/hosts` entries for `Web1` and `Web2` and the web servers' security groups.

## Cleanup

To avoid unexpected charges:

- Stop or terminate the load balancer and web servers when I'm not using them.
- Release the Elastic IP when I no longer need it. AWS charges for public IPv4 addresses, including Elastic IPs.

## Author

Dubemox · Lagos, Nigeria.