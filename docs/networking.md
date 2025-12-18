Project Networking Overview

This document explains how the web server is reachable from the public internet even though it is hosted inside a private network using a Proxmox LXC container.

LXC Network Configuration

The web server runs inside a Proxmox LXC container using a bridged network interface.

Private IP address:
192.168.1.79/24

Default gateway:
192.168.1.1

Because this IP address is private, it cannot be accessed directly from the internet.

Public IP Address

The router connected to the ISP is assigned a public IP address. DNS records for the domain point to this public IP, not directly to the LXC container.

DNS Resolution

When a user enters the domain name into a browser:

DNS resolves the domain name to the router’s public IP address

The browser sends the request to the public IP

The router receives the traffic and applies port forwarding rules

Port Forwarding

The router is configured with the following port forwarding rules:

TCP 80 → 192.168.1.79
TCP 443 → 192.168.1.79

This allows HTTP and HTTPS traffic from the internet to reach the LXC container.

HTTPS Traffic Flow

User visits https://zebramedai.com

DNS resolves the domain to the public IP

Router forwards TCP 443 traffic to the LXC container

Nginx inside the container handles the SSL/TLS handshake

Encrypted content is served to the client

Firewall Considerations

The LXC container uses UFW (Uncomplicated Firewall) with a default deny policy for inbound traffic.

Allowed ports:

TCP 80 (HTTP)

TCP 443 (HTTPS)

All other inbound traffic is blocked.

Verification

Public access was verified by accessing the site using a cellular connection instead of the local network. The site loaded successfully, confirming correct DNS resolution, port forwarding, firewall rules, and Nginx configuration.
