# Self-Hosted Services Stack

[![Docker](https://img.shields.io/badge/Docker-20.10+-blue.svg)](https://www.docker.com/)
[![Docker Compose](https://img.shields.io/badge/Docker%20Compose-2.0+-blue.svg)](https://docs.docker.com/compose/)

A secure, production-ready self-hosted services stack featuring **Authelia** for authentication, **Gitea** for Git repository hosting, **Grafana** for monitoring, and **Nginx** as a reverse proxy with SSL termination.

## 🏗️ Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Internet      │────│   Nginx Proxy    │────│   Authelia      │
│   (HTTPS)       │    │   (SSL Term.)    │    │   (Auth Server) │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                       ┌────────┼────────┐
                       │                 │
                ┌─────────────┐   ┌─────────────┐
                │   Gitea     │   │   Grafana   │
                │   :8444     │   │   :8445     │
                └─────────────┘   └─────────────┘
```

## ✨ Features

- 🔐 **Centralized Authentication**: Single Sign-On (SSO) with Authelia
- 🐙 **Git Repository Hosting**: Self-hosted Git service with Gitea
- 📊 **Monitoring & Analytics**: Advanced dashboards with Grafana
- 🔒 **SSL/TLS Encryption**: HTTPS-only communication
- 🚀 **Container-based**: Easy deployment with Docker Compose
- 🛡️ **Security-First**: Forward authentication and access control
- 📱 **Responsive**: Mobile-friendly web interfaces

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/yourusername/self-hosted-services.git
cd self-hosted-services

# Generate SSL certificates
./scripts/generate-ssl.sh

# Create environment file
cp .env.example .env
# Edit .env with your secure secrets

# Deploy services
docker compose up -d

# Access your services
echo "Authelia: https://localhost/"
echo "Gitea: https://localhost:8444/"
echo "Grafana: https://localhost:8445/"
```

## 📋 Prerequisites

### System Requirements

| Component   | Minimum                               | Recommended              |
| ----------- | ------------------------------------- | ------------------------ |
| **OS**      | Linux, macOS, Windows 10/11 with WSL2 | Ubuntu 20.04+ or similar |
| **RAM**     | 4GB                                   | 8GB+                     |
| **Storage** | 20GB free space                       | 50GB+ SSD                |
| **CPU**     | 2 cores                               | 4+ cores                 |
| **Network** | Internet connection                   | Stable broadband         |

### Software Dependencies

#### 1. Docker & Docker Compose

**Ubuntu/Debian:**

```bash
# Update package index
sudo apt update

# Install Docker
sudo apt install -y docker.io docker-compose-plugin

# Add user to docker group
sudo usermod -aG docker $USER

# Start and enable Docker
sudo systemctl start docker
sudo systemctl enable docker

# Verify installation
docker --version
docker compose version
```

**CentOS/RHEL/Fedora:**

```bash
# Install Docker
sudo dnf install -y docker docker-compose

# Start and enable Docker
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER

# Verify installation
docker --version
docker compose version
```

**macOS:**

```bash
# Install Docker Desktop from https://www.docker.com/products/docker-desktop
# Or using Homebrew
brew install --cask docker

# Verify installation
docker --version
docker compose version
```

**Windows:**

1. Install Docker Desktop from [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
2. Enable WSL2 backend
3. Verify in PowerShell: `docker --version`

#### 2. OpenSSL (for SSL certificates)

**Linux:**

```bash
# Usually pre-installed, verify with:
openssl version

# If not installed:
sudo apt install openssl  # Ubuntu/Debian
sudo dnf install openssl  # CentOS/RHEL/Fedora
```

**macOS:**

```bash
# Pre-installed, or install via Homebrew
brew install openssl
```

**Windows:**

- Included with Git Bash
- Or use Windows Subsystem for Linux (WSL2)

#### 3. Git (optional, for cloning)

```bash
# Install Git if not already available
sudo apt install git     # Ubuntu/Debian
sudo dnf install git     # CentOS/RHEL/Fedora
brew install git         # macOS
```

## 🔧 Installation & Setup

### Step 1: Clone Repository

```bash
git clone https://github.com/yourusername/self-hosted-services.git
cd self-hosted-services
```

### Step 2: Generate SSL Certificates

#### Option A: Automated Script (Recommended)

```bash
chmod +x scripts/generate-ssl.sh
./scripts/generate-ssl.sh
```

#### Option B: Manual Generation

```bash
# Create SSL directory
mkdir -p nginx/ssl
cd nginx/ssl

# Generate self-signed certificate
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout localhost.key \
  -out localhost.crt \
  -subj "/C=US/ST=State/L=City/O=Organization/CN=localhost"

cd ../..
```

#### Option C: Windows PowerShell

```powershell
# Run PowerShell as Administrator
New-Item -ItemType Directory -Force -Path nginx\ssl

# Generate certificate
$cert = New-SelfSignedCertificate -DnsName "localhost" -CertStoreLocation "cert:\CurrentUser\My" -NotAfter (Get-Date).AddYears(1)

# Export certificate
Export-Certificate -Cert $cert -FilePath "nginx\ssl\localhost.crt"
Export-PfxCertificate -Cert $cert -FilePath "nginx\ssl\localhost.pfx" -Password (ConvertTo-SecureString -String "password" -Force -AsPlainText)
```

### Step 3: Configure Environment Variables

```bash
# Copy example environment file
cp .env.example .env

# Generate secure secrets
openssl rand -hex 32  # For JWT secret
openssl rand -hex 32  # For session secret
openssl rand -hex 32  # For storage encryption key

# Edit .env file with your secrets
nano .env
```

**Required Environment Variables:**

```bash
# Authelia Secrets (32+ characters each)
AUTHELIA_JWT_SECRET=your_secure_jwt_secret_here
AUTHELIA_SESSION_SECRET=your_secure_session_secret_here
AUTHELIA_STORAGE_ENCRYPTION_KEY=your_secure_storage_key_here

# Grafana Admin Password
GRAFANA_ADMIN_PASSWORD=your_secure_grafana_password
```

### Step 4: Verify Configuration

```bash
# Validate Docker Compose configuration
docker compose config

# Check for syntax errors
docker compose config --quiet
```

### Step 5: Deploy Services

```bash
# Start all services in detached mode
docker compose up -d

# Monitor startup logs
docker compose logs -f

# Check service status
docker compose ps
```

### Step 6: Verify Deployment

```bash
# Check all containers are running
docker compose ps --format "table {{.Name}}\t{{.Status}}\t{{.Ports}}"

# Test service connectivity
curl -k https://localhost/ -I
curl -k https://localhost:8444/ -I
curl -k https://localhost:8445/ -I
```

## 🌐 Service Access

### URLs and Default Credentials

| Service      | URL                     | Default Login             | Notes                      |
| ------------ | ----------------------- | ------------------------- | -------------------------- |
| **Authelia** | https://localhost/      | `admin` / `admin123`      | Main authentication portal |
| **Gitea**    | https://localhost:8444/ | First-time setup required | Git repository hosting     |
| **Grafana**  | https://localhost:8445/ | Auto-login via Authelia   | Monitoring dashboards      |

### First-Time Access

1. **Navigate to Authelia**: Open https://localhost/ in your browser
2. **Accept SSL Warning**: Click "Advanced" → "Proceed to localhost"
3. **Login**: Use `admin` / `admin123` (change immediately!)
4. **Access Services**: Navigate to Gitea and Grafana URLs after authentication

## ⚙️ Configuration

### Service Configuration Files

```
├── authelia/
│   ├── configuration.yml      # Authelia main configuration
│   └── users_database.yml     # User accounts and passwords
├── nginx/
│   ├── nginx.conf             # Nginx reverse proxy configuration
│   ├── authelia.conf          # Authelia authentication configuration
│   └── ssl/                   # SSL certificates directory
├── docker-compose.yml         # Docker services definition
└── .env                       # Environment variables
```

### Customizing User Accounts

Edit `authelia/users_database.yml`:

```yaml
users:
  admin:
    disabled: false
    displayname: "Administrator"
    password: "$argon2id$v=19$m=65536,t=3,p=4$..." # Generate with: docker run --rm authelia/authelia:4.37.5 authelia hash-password 'yourpassword'
    email: admin@localhost.com
    groups:
      - admins
      - dev

  newuser:
    disabled: false
    displayname: "New User"
    password: "$argon2id$v=19$m=65536,t=3,p=4$..."
    email: user@localhost.com
    groups:
      - dev
```

### Generating Password Hashes

```bash
# Generate Argon2 hash for new passwords
docker run --rm authelia/authelia:4.37.5 authelia hash-password 'your_new_password'

# Copy the output hash to users_database.yml
# Restart Authelia: docker compose restart authelia
```

### Access Control Policies

Edit `authelia/configuration.yml` to customize access rules:

```yaml
access_control:
  default_policy: deny
  rules:
    - domain: localhost
      policy: one_factor
      subject: "group:admins"

    - domain: localhost
      policy: two_factor # Require 2FA
      subject: "group:users"
      resources:
        - "^/admin.*$"
```

## 🔒 Security Configuration

### Production Security Checklist

- [ ] **Change default passwords** immediately after deployment
- [ ] **Use valid SSL certificates** (Let's Encrypt recommended)
- [ ] **Configure firewall rules** to restrict access
- [ ] **Enable two-factor authentication** in Authelia
- [ ] **Set up log monitoring** and alerting
- [ ] **Regular backups** of persistent data
- [ ] **Update container images** regularly
- [ ] **Use Docker secrets** instead of environment files

### SSL Certificate Replacement

For production, replace self-signed certificates:

```bash
# Using Let's Encrypt with Certbot
sudo apt install certbot

# Generate certificates (requires domain name)
sudo certbot certonly --standalone -d yourdomain.com

# Copy certificates to nginx/ssl/
sudo cp /etc/letsencrypt/live/yourdomain.com/fullchain.pem nginx/ssl/localhost.crt
sudo cp /etc/letsencrypt/live/yourdomain.com/privkey.pem nginx/ssl/localhost.key

# Restart nginx
docker compose restart nginx
```

### Firewall Configuration

```bash
# UFW (Ubuntu/Debian)
sudo ufw allow 22/tcp      # SSH
sudo ufw allow 443/tcp     # HTTPS
sudo ufw allow 8444/tcp    # Gitea
sudo ufw allow 8445/tcp    # Grafana
sudo ufw enable

# iptables (manual)
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 8444 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 8445 -j ACCEPT
```

## 🛠️ Management & Maintenance

### Service Management Commands

```bash
# Start services
docker compose up -d

# Stop services
docker compose down

# Restart specific service
docker compose restart authelia

# View logs
docker compose logs -f
docker compose logs authelia  # Specific service

# Update services
docker compose pull
docker compose up -d

# Remove everything (including volumes)
docker compose down -v
```

### Backup & Restore

#### Backup Data

```bash
#!/bin/bash
# Create backup directory
mkdir -p backups/$(date +%Y%m%d)

# Backup Docker volumes
docker run --rm -v gitea_data:/data -v $(pwd)/backups/$(date +%Y%m%d):/backup alpine tar czf /backup/gitea-backup.tar.gz /data
docker run --rm -v grafana_data:/data -v $(pwd)/backups/$(date +%Y%m%d):/backup alpine tar czf /backup/grafana-backup.tar.gz /data

# Backup configuration files
cp -r authelia nginx docker-compose.yml .env backups/$(date +%Y%m%d)/
```

#### Restore Data

```bash
#!/bin/bash
# Stop services
docker compose down

# Restore volumes
docker run --rm -v gitea_data:/data -v $(pwd)/backups/20231201:/backup alpine tar xzf /backup/gitea-backup.tar.gz -C /
docker run --rm -v grafana_data:/data -v $(pwd)/backups/20231201:/backup alpine tar xzf /backup/grafana-backup.tar.gz -C /

# Start services
docker compose up -d
```

### Health Monitoring

```bash
# Check container health
docker compose ps

# Monitor resource usage
docker stats

# Check logs for errors
docker compose logs | grep -i error
docker compose logs | grep -i failed
```

## 🐛 Troubleshooting

### Common Issues

#### 1. SSL Certificate Errors

```bash
# Symptoms: Browser shows "connection not secure"
# Solution: Regenerate certificates
cd nginx/ssl
rm localhost.key localhost.crt
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout localhost.key -out localhost.crt -subj "/CN=localhost"
docker compose restart nginx
```

#### 2. Authentication Loops

```bash
# Symptoms: Redirected between login page and services
# Solution: Clear browser cache and check configuration
# 1. Clear all localhost cookies and cache
# 2. Check Authelia logs: docker compose logs authelia
# 3. Verify configuration.yml syntax
```

#### 3. Services Not Accessible

```bash
# Check if containers are running
docker compose ps

# Check port bindings
ss -tlnp | grep -E ':(443|8444|8445)'

# Test internal connectivity
docker compose exec nginx ping authelia
docker compose exec nginx ping gitea
docker compose exec nginx ping grafana
```

#### 4. Permission Issues

```bash
# Fix file permissions
sudo chown -R $USER:$USER ./authelia ./nginx
chmod 644 nginx/ssl/*
chmod 600 nginx/ssl/localhost.key
```

#### 5. Docker Issues

```bash
# Restart Docker daemon
sudo systemctl restart docker

# Clean up Docker resources
docker system prune -a
docker volume prune

# Check Docker logs
sudo journalctl -u docker.service
```

### Log Analysis

```bash
# View all service logs
docker compose logs -f --tail=100

# Service-specific logs
docker compose logs authelia | grep -i error
docker compose logs nginx | grep -i error
docker compose logs grafana | grep -i error
docker compose logs gitea | grep -i error

# Follow logs in real-time
docker compose logs -f authelia
```

### Debug Mode

Enable debug logging in `authelia/configuration.yml`:

```yaml
log_level: debug
```

Then restart Authelia:

```bash
docker compose restart authelia
docker compose logs -f authelia
```

## 🚀 Advanced Configuration

### Custom Domains

To use custom domains instead of localhost:

1. **Update DNS/Hosts file**:

```bash
# Add to /etc/hosts (Linux/macOS) or C:\Windows\System32\drivers\etc\hosts (Windows)
127.0.0.1 auth.yourdomain.local
127.0.0.1 git.yourdomain.local
127.0.0.1 grafana.yourdomain.local
```

2. **Update SSL certificates**:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout nginx/ssl/localhost.key \
  -out nginx/ssl/localhost.crt \
  -subj "/CN=yourdomain.local" \
  -config <(echo "[req]"; echo "distinguished_name=req"; echo "[v3_req]"; echo "subjectAltName=@alt_names"; echo "[alt_names]"; echo "DNS.1=auth.yourdomain.local"; echo "DNS.2=git.yourdomain.local"; echo "DNS.3=grafana.yourdomain.local")
```

### Development Setup

```bash
# Fork the repository
git clone https://github.com/yourusername/self-hosted-services.git
cd self-hosted-services

# Create feature branch
git checkout -b feature/your-feature-name

# Make changes and test
docker compose up -d
# ... test your changes ...

# Commit and push
git add .
git commit -m "Add: your feature description"
git push origin feature/your-feature-name

# Create Pull Request
```

### Code Style

- Use 2-space indentation for YAML files
- Follow Docker Compose best practices
- Document configuration changes
- Test all changes locally

### Reporting Issues

Please include:

- Operating system and version
- Docker and Docker Compose versions
- Complete error logs
- Steps to reproduce the issue
