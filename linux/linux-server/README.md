# Linux Server

## Overview
This project was created to gain practical experience in Linux server deployment, configuration, administaration, and troubleshooting. The main focus is on Nginx, access management, network communication, and server security.
The laboratory infrastructure consists of three machines: Windows PC, Linux Host, and Ununtu VM. OpenSSH is used for remote administration, including ProxyJump and Port Forwarding.  
The Ubuntu VM hosts two independent websites using Nginx Virtual Hosts, with separate documents roots and domain-based request routing. HTTP and HTTPS connectivity were configured and tested from both the LInux Host and Windows PC.
Additional tasks included managing Linux users and groups, configuring file permissions and SGID, restricring network access with UFW, and creating a self-signed TLS certificate with OpenSSL.

## Technologies
- Nginx
- OpenSSH
- UFW
- OpenSSL
- HTTP/HTTPS

## Infrastructure


| Machine    | Role       | Description                                                                                  |
|------------|------------|----------------------------------------------------------------------------------------------|
| Windows PC | Client     | Used for remote server access, SSH connection and website testing                            |
| Linux Host | Jump Host  | Provides an intermediate connection to the virtual machine and access to the virtual network |
| Ubuntu VM  | Web Server | Runs Nginx, hosts websites and handles HTTP/HTTPS requests                                   |

## Network Configuration


| Component  | Interface   | Network Role                      |
|------------|-------------|-----------------------------------|
| Linux Host | Wi-fi       | Connection to the local network   |
| Linux Host | virbr0      | Gateway to the virtual machine    |
| Ubuntu VM  | Virtual NIC | Connection to the virtual network |

The Ubuntu VM operates within a private virtual network and is not directly accessible from the Windows PC.
SSH Local Port Fowarding provides access to the Nginx services:

- HTTP: localhost:8080 -- Ubuntu VM port 80
- HTTPS: localhost:8443 -- Ubuntu VM port 443

The Windows hosts file is used for local domain name resolution during website testing.

## Network Architecture

The following diagram illustrates the laboratory network topology and the communication paths between the machines.

```mermaid
flowchart TB
	W["Windows PC<br/>Client"]
	W["Linux Host<br/>Jump Host"]
	W["Ubuntu VM<br/>Nginx Web Server"]
	
	W -->|"SSH ProxyJump"| H
	H -->|"SSH connection<br/>Virtual Network"| V
	
	W -.->|"SSH Local Port Forwarding<br/>HTTP: 8080 - 80<br/>HTTPS: 8443 - 443"|
	H -.-> V
	
	V --> N["Nginx<br/>Virtual Hosts"]
	N --> S1["Website 1<br/>HTTP"]
	N --> S2["Website 2<br/>HTTP / HTTPS"]
```	
## Linux Administration	

### User management

The server uses separate accounts for system administration and website file management.

| User      | Purpose                                                           |
|-----------|-------------------------------------------------------------------|
| miu       | Main administrative account used for privileged system operations |
| siteadmin | Dedicated account responsible for website file management         |
| www-data  | System account used by Nginx worker processes                     |

## Groups and File Permissions

The www-data group is used to provide Nginx with the required access to website files without granting the web server ownership of those files.
Website files are managed under the siteadmin, while group permissions allow Nginx to read website content.

## SGID

The SGID (Set Group ID) permission was applied to website directories to ensure that newly created files and subdirectories inherit the parent directory's group ownership.

## Directory Traversal 

Directory execute (x) permissions are required to traverse parent directories and access files inside them.
This was particularly important when troulbeshooting Nginx permissions errors: granting read access to an HTML file alone does not quarantee that the web server can reach it.

## SSH & Remote Access

### SSH Key Authentication

A key pair was generated and configured for authentication between the machines involved in the connection process.

### ProxyJump

The Linux Host is used as an intermediate SSH server to reach the Ubuntu VM.

### Local Port Forwarding

SSH Local Port Forwarding was configured to expose the Nginx sevices through local ports on the Windows PC

| Local Port | Destination        | Service |
|------------|--------------------|---------|
| 8080       | Ubuntu VM port 80  | HTTP    |
| 8443       | Ubuntu VM port 443 | HTTPS   |

This configuration allows the Windows PC to access websites hosted on the Ubunto VM through an encrypted SSH tunnel.

## Firewall & Networking

### UFW Configuration

Uncomplicated Firewall was used to manage incoming network connections to the Ubuntu VM.
- HTTP traffic was allowed from the designated local network.
- HTTPS traffic was explicitly allowed from the Linux Host for direct connectivity testing.

### Network Access Testing

The Windows PC accessed the services through SSH Local Port Forwarding, while The Linux Host was also able to connect directly to the Ubuntu VM using its virtual network address.

## Nginx Configuration & Virtual Hosts

Nginx was configured to host two independent websites using separate Server Blocks and document roots.

### Website Configuration

| Website | Document Root  | Protocol   |
|---------|----------------|------------|
| Default | /var/www/html  | HTTP       |
| Second  | /var/www/site2 | HTTP/HTTPS |

### Server blocks

Separate Nginx conf. files were used to manage the websites through sites-available and sites-enabled.

### Domain-Based Routing

Nginx uses the HTTP Host header to identify the requested domain and select the corresponding Server Block.
The site.test domain was configured locally through the Windows hosts file, allowing domai-based website testing without requiring a public DNS record.

### Virtual Host Testing 

Both websites were tested using curl with custom HTTP Host header.
Additional tests were performed from the Windows PC through SSh Local Port Forwarding to verify domain-based routing and website accessibility.

## HTTPS & TLS Configuration

### Self-Signed Certificate

A self-signed X.509 certificate was generated using OpenSSL for the site.test domain.
The certificate was created together with a new RSA 2048-bit key pair.
The Subject Alternative Name (SAN) extension was configured with the site.test domain to support modern browser certificate mane verification.

### Nginx HTTPS Configuration

Nginx was configured to accept HTTPS connections on port 443.
The following directives were added to the second wevsite's Server Block:
- **listen 443 ssl** - enables HTTPS listening on port 443.
- **ssl_certificate** - specifies the path to the server certificate.
- **ssl_certificate_key** - specifies the path to the private key.

### HTTPS Testing

HTTPS connectivity was tested from the Linux Host and Windows PC.
The self-signed cert. caused a browser trust warning because it was not issued by a trusted Certificate Authority (CA). This behavior was expected in the laboratory enviroment.

## Validation and results

### HTTP Testing 

HTTP connectivity was verified from the Linux Host and Windows PC.
The following functionality was confirmed:

- Successful delivery of website content.
- Correct selection of Virual Hosts using HTTP Host headers.
- Fallback to the default sever when no matching domain was configured.

### HTTPS Testing 

HTTPS connectivity was successfully tested using the self-signed certificate.
The certificate was configured with the site.test SAN entry and used by Nginx to establish TLS connections.
Browser access was tested from Windows through SSh Local Port Forwarding.

### Network Connectivity

Direct Connections from the Linux Hosts to the Ubuntu VM were tested using curl.
Access from the Windows PC was verified through SSH ProxyJump and Local Port Forwarding.

## Project Results

The project resulted is a working lab. web server infrastructure with:

- Two independent websites hosted on a single Nginx server.
- Domain based HTTP Virtual Host routing.
- HTTPS support using a self-signed certificate.
- Secure remote administration through SSH.
- Restricted network access using UFW.
- Separated user responsibilities and file permissions.
