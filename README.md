# Echelon Software — Corporate Website

> A production-grade static website for **Echelon Software**, a Nigerian software company specialising in AI/ML, AWS Cloud Engineering, and custom business applications. Built with Bootstrap 5, vanilla JavaScript, and deployed on an **AWS EC2 CentOS** instance behind Apache HTTP Server.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [AWS Infrastructure Setup](#aws-infrastructure-setup)
  - [1. Launch EC2 Instance](#1-launch-ec2-instance)
  - [2. Configure Security Groups](#2-configure-security-groups)
  - [3. Allocate and Assign Elastic IP](#3-allocate-and-assign-elastic-ip)
- [Server Configuration (CentOS)](#server-configuration-centos)
  - [1. Connect via SSH](#1-connect-via-ssh)
  - [2. Update the System](#2-update-the-system)
  - [3. Install Apache HTTP Server](#3-install-apache-http-server)
  - [4. Configure Firewall](#4-configure-firewall)
  - [5. Enable and Start Apache](#5-enable-and-start-apache)
- [Deploying the Website](#deploying-the-website)
  - [Option A — Upload via SCP](#option-a--upload-via-scp)
  - [Option B — Clone from GitHub](#option-b--clone-from-github)
  - [Set Correct Permissions](#set-correct-permissions)
- [Apache Virtual Host Configuration](#apache-virtual-host-configuration)
  - [1. Create the Virtual Host File](#1-create-the-virtual-host-file)
  - [2. Enable the Site and Restart Apache](#2-enable-the-site-and-restart-apache)
- [URL Rewriting (.htaccess)](#url-rewriting-htaccess)
- [SSL/TLS with Let's Encrypt (HTTPS)](#ssltls-with-lets-encrypt-https)
- [Domain Name Configuration](#domain-name-configuration)
- [Website Pages & Features](#website-pages--features)
- [Frontend Architecture](#frontend-architecture)
- [Performance & Optimisation](#performance--optimisation)
- [Security Hardening](#security-hardening)
- [Monitoring & Logging](#monitoring--logging)
- [CI/CD with GitHub Actions (Optional)](#cicd-with-github-actions-optional)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

---

## Project Overview

Echelon Software is a technology company based in Nigeria delivering advanced software solutions including AI/ML model development, AWS DevOps, and bespoke business applications. This repository contains the full source code for the company's public-facing marketing website, including:

- A dynamic multi-page layout with animated sections
- A responsive navbar, hero carousel, service cards, team profiles, and a testimonial section
- Contact form integration
- SEO-ready semantic HTML structure
- Apache `.htaccess` URL rewriting for clean extensionless URLs

---

## Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | Bootstrap 5.x · Custom CSS (SCSS source included) |
| JavaScript | Vanilla JS · jQuery (WOW.js · Owl Carousel · CounterUp · Waypoints · Easing) |
| Web Server | Apache HTTP Server 2.4 |
| OS | CentOS Stream 8 / CentOS 7 (AWS EC2) |
| Cloud | Amazon Web Services (EC2, Elastic IP, Security Groups) |
| SSL | Let's Encrypt / Certbot |
| Version Control | Git / GitHub |

---

## Project Structure

```
home/
├── index.html              # Homepage — hero carousel, about, services, team, testimonials
├── about.html              # About Us — company story, stats, team profiles
├── service.html            # Services — AI/ML, custom apps, AWS Cloud Engineering
├── contact.html            # Contact — form, address, map
├── .htaccess               # Apache URL rewrite rules (extensionless URLs)
│
├── css/
│   ├── bootstrap.min.css   # Customised Bootstrap 5 build
│   └── style.css           # Project-specific styles
│
├── scss/
│   ├── bootstrap.scss      # Bootstrap SCSS entry point
│   └── bootstrap/          # Full Bootstrap SCSS source (for custom theming)
│
├── js/
│   └── main.js             # Custom JS — spinner, navbar, WOW init, counter triggers
│
├── lib/
│   ├── animate/            # Animate.css (WOW.js dependency)
│   ├── counterup/          # jQuery CounterUp plugin
│   ├── easing/             # jQuery Easing plugin
│   ├── owlcarousel/        # Owl Carousel 2
│   ├── waypoints/          # Waypoints.js (scroll-triggered events)
│   └── wow/                # WOW.js (scroll-reveal animations)
│
└── img/
    ├── carousel-1.jpg      # Hero carousel images
    ├── carousel-2.jpg
    ├── about.jpg
    ├── feature.jpg
    ├── profile.jpg
    ├── team-1.jpg … team-4.jpg
    ├── testimonial-1.jpg … testimonial-3.jpg
    └── icon/
        ├── echelon_logo.png
        └── icon-01-light.png … icon-10-primary.png
```

---

## Prerequisites

Before you begin, ensure you have the following:

- An **AWS account** with EC2 access
- A registered **domain name** (e.g. via Namecheap, GoDaddy, or AWS Route 53)
- A local machine running macOS, Linux, or Windows with WSL
- **Git** installed locally
- Basic familiarity with SSH and the Linux command line

---

## AWS Infrastructure Setup

### 1. Launch EC2 Instance

1. Sign in to the [AWS Management Console](https://console.aws.amazon.com/) and navigate to **EC2 → Instances → Launch Instances**.
2. Configure the instance as follows:

| Setting | Recommended Value |
|---|---|
| **Name** | `echelon-web-server` |
| **AMI** | CentOS Stream 8 (from AWS Marketplace) or CentOS 7 |
| **Instance Type** | `t2.micro` (Free Tier) or `t3.small` for production |
| **Key Pair** | Create a new `.pem` key pair — **download and store it securely** |
| **Storage** | 20 GiB gp3 SSD |

3. Click **Launch Instance** and wait for the status to show `running`.

> **Security Note:** Store your `.pem` key file outside your project directory. Never commit it to version control.

---

### 2. Configure Security Groups

Navigate to **EC2 → Security Groups** and add the following inbound rules to your instance's security group:

| Type | Protocol | Port | Source | Purpose |
|---|---|---|---|---|
| SSH | TCP | 22 | Your IP only (e.g. `102.x.x.x/32`) | Secure admin access |
| HTTP | TCP | 80 | `0.0.0.0/0` | Public web traffic |
| HTTPS | TCP | 443 | `0.0.0.0/0` | Encrypted web traffic |

> **Best Practice:** Restrict SSH (port 22) to your specific IP address. Leaving it open to `0.0.0.0/0` exposes your server to brute-force attacks.

---

### 3. Allocate and Assign Elastic IP

A static IP prevents your server's public IP from changing on reboot.

1. Navigate to **EC2 → Elastic IPs → Allocate Elastic IP address**.
2. Once allocated, select the IP → **Actions → Associate Elastic IP address**.
3. Associate it with your running EC2 instance.
4. Note this IP — you will point your domain's DNS A record to it.

---

## Server Configuration (CentOS)

### 1. Connect via SSH

```bash
# Set correct permissions on your key file (required by SSH)
chmod 400 /path/to/your-key.pem

# Connect to the instance
ssh -i /path/to/your-key.pem centos@<YOUR_ELASTIC_IP>
```

> Replace `<YOUR_ELASTIC_IP>` with the Elastic IP you allocated. The default user on CentOS AMIs is `centos`.

---

### 2. Update the System

Always update packages before installing any software:

```bash
sudo yum update -y
```

---

### 3. Install Apache HTTP Server

```bash
sudo yum install httpd -y
```

---

### 4. Configure Firewall

CentOS uses `firewalld` by default. Open HTTP and HTTPS ports:

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload

# Verify the rules are active
sudo firewall-cmd --list-all
```

---

### 5. Enable and Start Apache

```bash
# Start the Apache service
sudo systemctl start httpd

# Enable Apache to start automatically on reboot
sudo systemctl enable httpd

# Verify Apache is running
sudo systemctl status httpd
```

Open your browser and navigate to `http://<YOUR_ELASTIC_IP>`. You should see the default Apache test page, confirming the server is operational.

---

## Deploying the Website

The web root for Apache on CentOS is `/var/www/html/`.

### Option A — Upload via SCP

Transfer files from your local machine to the server:

```bash
# Upload the entire home/ directory
scp -i /path/to/your-key.pem -r ./home/* centos@<YOUR_ELASTIC_IP>:/var/www/html/
```

---

### Option B — Clone from GitHub

SSH into your server and clone directly:

```bash
# Install Git if not already present
sudo yum install git -y

# Remove the default Apache index page
sudo rm -f /var/www/html/index.html

# Clone the repository into the web root
sudo git clone https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git /var/www/html/
```

---

### Set Correct Permissions

Apache runs as the `apache` user. Ensure it can read all files:

```bash
# Set ownership to the apache user
sudo chown -R apache:apache /var/www/html/

# Directories: traversable (755), Files: readable (644)
sudo find /var/www/html/ -type d -exec chmod 755 {} \;
sudo find /var/www/html/ -type f -exec chmod 644 {} \;
```

---

## Apache Virtual Host Configuration

Virtual hosts allow Apache to serve the correct content for your domain.

### 1. Create the Virtual Host File

```bash
sudo vi /etc/httpd/conf.d/echelon.conf
```

Paste the following configuration — replace `yourdomain.com` with your actual domain:

```apache
<VirtualHost *:80>
    ServerName yourdomain.com
    ServerAlias www.yourdomain.com
    DocumentRoot /var/www/html

    <Directory /var/www/html>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog  /var/log/httpd/echelon_error.log
    CustomLog /var/log/httpd/echelon_access.log combined
</VirtualHost>
```

> `AllowOverride All` is required for `.htaccess` URL rewriting to work.

---

### 2. Enable the Site and Restart Apache

```bash
# Test Apache configuration for syntax errors before restarting
sudo apachectl configtest

# Restart Apache to apply the new virtual host
sudo systemctl restart httpd
```

---

## URL Rewriting (.htaccess)

The `.htaccess` file at the project root enables clean, extensionless URLs (e.g. `/about` instead of `/about.html`):

```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^([^\.]+)$ $1.html [NC,L]
```

**How it works:**
- `RewriteEngine On` — activates the rewrite engine.
- The two `RewriteCond` directives ensure the rule only fires when the requested path does not already exist as a directory or file on disk.
- The `RewriteRule` appends `.html` to any bare URL segment, so `/about` internally maps to `about.html`.

> **Important:** `AllowOverride All` must be set in your Apache virtual host configuration (as shown above) for `.htaccess` rules to be processed.

---

## SSL/TLS with Let's Encrypt (HTTPS)

Serving your site over HTTPS is mandatory for security and SEO.

```bash
# Install the EPEL repository and Certbot
sudo yum install epel-release -y
sudo yum install certbot python3-certbot-apache -y

# Obtain and automatically install the certificate
sudo certbot --apache -d yourdomain.com -d www.yourdomain.com
```

Certbot will:
1. Verify domain ownership via an HTTP challenge
2. Issue a free TLS certificate from Let's Encrypt
3. Automatically update your Apache configuration to redirect HTTP → HTTPS

**Auto-renew (certificates expire after 90 days):**

```bash
# Test the renewal process
sudo certbot renew --dry-run

# Certbot installs a cron job or systemd timer automatically — verify it
sudo systemctl status certbot-renew.timer
```

---

## Domain Name Configuration

Point your domain to the server's Elastic IP by creating DNS records with your domain registrar:

| Type | Host | Value | TTL |
|---|---|---|---|
| A | `@` (or blank) | `<YOUR_ELASTIC_IP>` | 300 |
| A | `www` | `<YOUR_ELASTIC_IP>` | 300 |

DNS propagation typically takes between a few minutes and 48 hours depending on your registrar and TTL settings.

---

## Website Pages & Features

| Page | File | Description |
|---|---|---|
| Home | `index.html` | Hero carousel, about section, facts counter, services grid, team profiles, testimonial carousel, CTA section |
| About | `about.html` | Company story, 15 years experience highlight, key differentiators, team members, stats (102 projects, 50 clients, 8 awards, 42 team members) |
| Services | `service.html` | Six core service offerings with icon cards |
| Contact | `contact.html` | Contact form, address, business hours, social links |

**Core Services:**
- AI and Machine Learning
- Custom Business Application Development
- Advanced Technologies
- Advanced Innovation
- AWS Cloud Engineering
- Business Ideation & Consulting

**UI/UX Features:**
- Animated page-load spinner
- Sticky responsive navbar with mobile hamburger menu
- Scroll-triggered fade/slide animations (WOW.js + Animate.css)
- Animated statistics counters (CounterUp + Waypoints)
- Owl Carousel for hero images and testimonials
- Top info bar with contact details and social icons (desktop only)
- Extensionless clean URLs via `.htaccess`

---

## Frontend Architecture

The frontend is intentionally dependency-light — no build pipeline is required for production.

```
Fonts & Icons (CDN)
  ├── Google Fonts (Roboto, Poppins)
  ├── Font Awesome 5.10.0
  └── Bootstrap Icons 1.4.1

CSS (local)
  ├── lib/animate/animate.min.css   → WOW.js animations
  ├── lib/owlcarousel/...           → Carousel styles
  ├── css/bootstrap.min.css         → Bootstrap grid and components
  └── css/style.css                 → Custom overrides and theme

JavaScript (local, loaded before </body>)
  ├── jQuery
  ├── Bootstrap Bundle (includes Popper)
  ├── lib/easing/easing.min.js
  ├── lib/waypoints/waypoints.min.js
  ├── lib/counterup/counterup.min.js
  ├── lib/owlcarousel/owl.carousel.min.js
  ├── lib/wow/wow.min.js
  └── js/main.js                    → Init logic
```

**To customise the Bootstrap theme**, edit the SCSS variables in `scss/bootstrap/scss/_variables.scss`, then recompile:

```bash
# Install the Sass compiler
npm install -g sass

# Compile from the scss/ directory
sass scss/bootstrap.scss css/bootstrap.min.css --style compressed
```

---

## Performance & Optimisation

Recommendations for a production deployment:

**Image compression** — before uploading, compress images to reduce load times:
```bash
# Install ImageMagick
sudo yum install ImageMagick -y

# Resize carousel images to a max width of 1920px and reduce quality to 85%
convert img/carousel-1.jpg -resize 1920x -quality 85 img/carousel-1.jpg
```

**Enable Apache `mod_deflate` (Gzip compression):**
```bash
sudo vi /etc/httpd/conf.d/deflate.conf
```
```apache
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/html text/css application/javascript text/javascript
</IfModule>
```

**Enable browser caching via `.htaccess`:**
```apache
<IfModule mod_expires.c>
    ExpiresActive On
    ExpiresByType image/jpg   "access plus 1 month"
    ExpiresByType image/png   "access plus 1 month"
    ExpiresByType text/css    "access plus 1 week"
    ExpiresByType application/javascript "access plus 1 week"
</IfModule>
```

---

## Security Hardening

**Hide Apache version information** — prevents version fingerprinting:
```bash
sudo vi /etc/httpd/conf/httpd.conf
```
Add or update:
```apache
ServerTokens Prod
ServerSignature Off
```

**Disable directory listing** — already handled in the virtual host config with `Options -Indexes`, but confirm it is set.

**Set HTTP security headers** — add to your virtual host or `.htaccess`:
```apache
Header always set X-Content-Type-Options "nosniff"
Header always set X-Frame-Options "SAMEORIGIN"
Header always set X-XSS-Protection "1; mode=block"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
```

**Keep the system patched:**
```bash
# Check for and apply security updates
sudo yum update --security -y
```

---

## Monitoring & Logging

Apache logs are located at the paths defined in your virtual host configuration:

```bash
# Real-time access log
sudo tail -f /var/log/httpd/echelon_access.log

# Real-time error log
sudo tail -f /var/log/httpd/echelon_error.log
```

**Enable AWS CloudWatch for persistent log monitoring** (recommended for production):
```bash
# Install the CloudWatch agent
sudo yum install amazon-cloudwatch-agent -y
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard
```

---

## CI/CD with GitHub Actions (Optional)

Automate deployments on every push to `main` by creating the following workflow file in your repository:

`.github/workflows/deploy.yml`:
```yaml
name: Deploy to EC2

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Deploy via SCP
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.EC2_HOST }}
          username: centos
          key: ${{ secrets.EC2_SSH_KEY }}
          source: "home/*"
          target: "/var/www/html/"
```

Store your secrets in **GitHub → Repository → Settings → Secrets and variables → Actions**:
- `EC2_HOST` — your Elastic IP address
- `EC2_SSH_KEY` — the contents of your `.pem` private key file

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| Browser shows default Apache test page | Files not in `/var/www/html/` or wrong `DocumentRoot` | Verify file location and virtual host config |
| `403 Forbidden` error | Incorrect file permissions or SELinux blocking access | Run `chmod`/`chown` commands above; check `sudo ausearch -m avc` for SELinux denials |
| `.htaccess` rules not working | `AllowOverride` is set to `None` | Set `AllowOverride All` in the virtual host `<Directory>` block |
| `mod_rewrite` not available | Module not enabled | Run `sudo a2enmod rewrite` (Debian) or verify `LoadModule rewrite_module` in `httpd.conf` (CentOS) |
| SSL certificate not renewing | Certbot timer not active | Run `sudo systemctl enable --now certbot-renew.timer` |
| Carousel or animations not loading | JavaScript dependency missing | Check browser console for 404 errors; verify all `lib/` paths are correct |
| Changes not reflected after deployment | Browser or server cache | Hard refresh with `Ctrl+Shift+R`; restart Apache with `sudo systemctl restart httpd` |

---

## Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m 'feat: add your feature description'`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request against `main`

Please follow semantic commit message conventions: `feat:`, `fix:`, `docs:`, `style:`, `refactor:`.

---

## License

This project is proprietary to **Echelon Software**. All rights reserved.  
For licensing enquiries, contact: echelonsoftware@gmail.com

---

*Built with ❤️ by the Echelon Software Engineering Team — Lagos, Nigeria*
