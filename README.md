
# NginxServer
=======
ZebraMedAI – Proxmox LXC Nginx Web Server

Project Overview

This project demonstrates how to deploy a publicly accessible and secure web server using a Proxmox LXC container running Ubuntu 24.04 and Nginx. The server hosts a placeholder website and is reachable from the internet using a custom domain and HTTPS.

Technologies Used

Proxmox VE

LXC Container

Ubuntu 24.04 LTS

Nginx

UFW Firewall

DNS and Port Forwarding

HTTPS (SSL/TLS)

Server Architecture

The web server runs inside a lightweight LXC container. The container is assigned a private IP address on the local network and is exposed to the internet using router port forwarding.

The LXC acts as the frontend web server.

Web Root and Site Content

The placeholder website is stored at:

/var/www/zebramedai.com/public/index.html

This file is served by Nginx when users visit the domain.

The version included in this repository is located at:

site/index.html

Nginx Configuration

The Nginx site configuration file used for this project is:

/etc/nginx/conf.d/zebramedai.com.conf

A copy of this configuration is included in the repository under:

nginx/zebramedai.com.conf

This file defines:

The domain name

The web root

Ports 80 and 443

Security restrictions

HTTPS behavior

Firewall Configuration

The LXC container uses UFW with a default deny inbound policy.

Allowed ports:

TCP 80

TCP 443

The active firewall rules are documented in:

docs/ufw-rules.txt

Networking

The LXC container has the private IP address:

192.168.1.79/24

The router forwards public HTTP and HTTPS traffic to this IP. DNS records for the domain point to the router’s public IP address.

Detailed networking information is documented in:

docs/networking.md

Automation

Several aspects of the server are automated:

Nginx starts automatically at boot using systemd

Nginx configuration is validated before reloads

HTTPS certificates are managed automatically

Firewall rules persist across reboots

Enterprise Expansion Plan

This project is designed to scale into an enterprise architecture.

Future design:

LXC container remains the public-facing frontend

LXC runs Nginx as a reverse proxy

A backend virtual machine runs application services

Backend services are never exposed directly to the internet

This separation improves security, scalability, and maintainability.

Security Notes

Sensitive runtime files such as SSL private keys and router configurations are intentionally excluded from this repository. The repository contains only the configuration and content necessary to reproduce the server.

Verification

Public access was verified by accessing the site using a cellular network to confirm the server is reachable from outside the local network.
