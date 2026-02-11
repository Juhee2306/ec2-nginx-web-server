# ec2-nginx-web-server

## Overview
This project demonstrates deploying a public web server on AWS EC2 using Nginx.
The focus is on understanding Linux services, networking, and real-world debugging
rather than application development.

## Tech Stack
- AWS EC2 (Amazon Linux)
- Nginx
- Linux (systemd, yum)
- SSH
- Docker (used earlier, caused port conflict — debugged)

## Architecture
User Browser
→ Internet
→ EC2 Security Group (Port 80)
→ EC2 Instance
→ Nginx Web Server
→ HTML Response

## Key Steps Performed
- Launched EC2 instance with Amazon Linux.
- Connected via SSH using key-based authentication.
- Installed and managed Nginx using systemctl.
- Configured security group to allow HTTP. (port 80)
- Debugged Nginx startup failure caused by Docker occupying port 80.
- Resolved port conflict and successfully served content publicly.

## Real-World Issue Faced
Nginx failed to start due to port 80 already being in use by a Docker container
(docker-proxy).  
This was identified using:
ss -tulpn | grep :80
and fixed by stopping the conflicting container.

## Key Learnings
- Difference between host-level services and containerized services
- Linux service management using systemd
- Importance of ports and process ownership
- Reading logs instead of reinstalling blindly
- Debugging via logs and system tools instead of reinstalling blindly
- How cloud networking (security groups + services) affects application reachability

## Outcome
Successfully deployed a public Nginx web server on EC2 and gained hands-on
experience with Linux, AWS networking, and real debugging scenarios.
