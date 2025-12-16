# Deployment

This page provides comprehensive deployment guides for ExpoScholar in production environments. Multiple deployment methods are supported, each suited to different infrastructure requirements and operational capabilities.

## Deployment Methods Overview

ExpoScholar supports three primary deployment methods:

1. **Docker Production Deployment** (Recommended for VPS) - Containerized deployment on a single VPS using Docker
2. **Kubernetes Deployment** - Orchestrated deployment on Kubernetes clusters for scalable, production-grade environments
3. **VPS Manual Deployment** - Traditional deployment directly on a VPS without containerization

## Prerequisites

### Common Requirements

- **Operating System:** Ubuntu 20.04+ or CentOS 8+ (for VPS deployments)
- **Minimum Resources:** 2 GB RAM, 2 CPU cores, 20 GB storage
- **Network:** Static IP address and domain name (recommended)
- **Security:** TLS certificate (Let's Encrypt recommended)
- **Access:** Root or sudo access to the deployment target

### Method-Specific Requirements

**Docker Deployment:**
- Docker Engine 20.10+
- Docker Compose 2.0+
- Git

**Kubernetes Deployment:**
- Kubernetes cluster (1.24+)
- `kubectl` configured with cluster access
- Container registry access (Docker Hub, GitHub Container Registry, or private registry)
- Ingress controller and cert-manager (for TLS)

**Manual VPS Deployment:**
- Python 3.11+
- PostgreSQL 13+
- Redis 6+
- Nginx 1.18+
- Gunicorn
- Systemd (for service management)

## Docker Production Deployment

Docker deployment is the recommended method for VPS-based production deployments. It provides consistent environments, simplified dependency management, and easier maintenance.

### Overview

Docker containerization packages the ExpoScholar application and its dependencies into isolated, portable containers. This approach provides:

- **Application bundling** - Code, runtime, and dependencies packaged together
- **Environment consistency** - Same behavior across development, staging, and production
- **Process isolation** - Containers run in isolated namespaces
- **Reproducibility** - Identical images produce identical behavior

### Step-by-Step Process

#### Step 1: Provision a VPS

Choose a VPS provider and create a server instance:

**Recommended Providers:**
- **DigitalOcean:** 2GB RAM, 1 vCPU, $12/month
- **Linode:** 2GB RAM, 1 vCPU, $12/month
- **Hetzner:** 2GB RAM, 1 vCPU, €5/month
- **Vultr:** 2GB RAM, 1 vCPU, $12/month

**VPS Configuration:**
- Image: Ubuntu 22.04 LTS
- Plan: 2GB RAM, 1 CPU, 50GB SSD (minimum)
- Region: Choose closest to your users
- Authentication: SSH key (recommended) or password

**Create Non-Root User:**
```bash
# On your VPS
adduser exposcholar
usermod -aG sudo exposcholar
su - exposcholar
```

#### Step 2: Initial VPS Setup

**Update System:**
```bash
sudo apt update
sudo apt upgrade -y
```

**Install Required Software:**
```bash
# Install Docker Engine
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
newgrp docker

# Install Docker Compose
sudo apt install docker-compose-plugin -y

# Install Git
sudo apt install git -y

# Install monitoring tools (optional)
sudo apt install htop iotop -y
```

**Verify Installation:**
```bash
docker --version
docker compose version
git --version
```

#### Step 3: Get the Source Code

**Clone Repository:**
```bash
cd /opt
sudo git clone git@github.com:mkhellat/exposcholar.git
sudo chown -R exposcholar:exposcholar /opt/exposcholar
cd /opt/exposcholar
```

**Alternative: Upload Source Code:**
```bash
# On your local machine
tar -czf exposcholar-source.tar.gz --exclude='.git' --exclude='__pycache__' --exclude='*.pyc' .
scp exposcholar-source.tar.gz user@your-vps.com:/tmp/

# On VPS
cd /opt
sudo tar -xzf /tmp/exposcholar-source.tar.gz
sudo mv exposcholar-source exposcholar
sudo chown -R exposcholar:exposcholar /opt/exposcholar
```

#### Step 4: Build the Docker Image

**Build Server Image:**
```bash
cd /opt/exposcholar
docker build -f infrastructure/docker/Dockerfile -t exposcholar-server:latest .
```

**Verify Image:**
```bash
docker images | grep exposcholar-server
```

#### Step 5: Set Up PostgreSQL Database

**Option A: Docker Compose (Recommended for Single VPS)**

Create `docker-compose.db.yml`:
```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15
    container_name: exposcholar-postgres
    environment:
      POSTGRES_DB: exposcholar
      POSTGRES_USER: exposcholar
      POSTGRES_PASSWORD: your-secure-password-here
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "127.0.0.1:5432:5432"
    restart: unless-stopped

volumes:
  postgres_data:
```

Start PostgreSQL:
```bash
docker compose -f docker-compose.db.yml up -d
```

**Option B: Managed Database Service**

Use a managed PostgreSQL service (DigitalOcean Managed Databases, AWS RDS, etc.) and record the connection details.

#### Step 6: Set Up Redis Cache

**Option A: Docker Compose**

Add to `docker-compose.db.yml`:
```yaml
  redis:
    image: redis:7-alpine
    container_name: exposcholar-redis
    volumes:
      - redis_data:/data
    ports:
      - "127.0.0.1:6379:6379"
    restart: unless-stopped
    command: redis-server --appendonly yes

volumes:
  postgres_data:
  redis_data:
```

Start Redis:
```bash
docker compose -f docker-compose.db.yml up -d
```

**Option B: Managed Redis Service**

Use a managed Redis service (DigitalOcean Managed Redis, AWS ElastiCache, etc.) and record the connection details.

#### Step 7: Configure Environment Variables

**Create Production Environment File:**
```bash
cd /opt/exposcholar/server
cp env.example .env.production
nano .env.production
```

**Required Configuration:**
```bash
# Django Settings
DJANGO_SECRET_KEY=your-secret-key-here-min-50-chars
DJANGO_DEBUG=False
DJANGO_ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com

# Database
DATABASE_URL=postgresql://exposcholar:your-password@localhost:5432/exposcholar

# Redis
REDIS_URL=redis://localhost:6379/0

# Security
DJANGO_SECURE_SSL_REDIRECT=True
DJANGO_SESSION_COOKIE_SECURE=True
DJANGO_CSRF_COOKIE_SECURE=True

# Email (if using)
EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_HOST_USER=your-email@example.com
EMAIL_HOST_PASSWORD=your-email-password
EMAIL_USE_TLS=True

# Payment Processing (if using)
STRIPE_PUBLIC_KEY=your-stripe-public-key
STRIPE_SECRET_KEY=your-stripe-secret-key
PAYPAL_CLIENT_ID=your-paypal-client-id
PAYPAL_SECRET=your-paypal-secret
```

**Generate Secret Key:**
```bash
python3 -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

#### Step 8: Run Database Migrations

**Run Migrations:**
```bash
cd /opt/exposcholar
docker run --rm \
  -v $(pwd)/server:/app/server \
  -v $(pwd)/server/.env.production:/app/server/.env \
  --network host \
  exposcholar-server:latest \
  python manage.py migrate
```

**Setup Initial Data:**
```bash
# Setup subscription plans
docker run --rm \
  -v $(pwd)/server:/app/server \
  -v $(pwd)/server/.env.production:/app/server/.env \
  --network host \
  exposcholar-server:latest \
  python manage.py setup_subscription_plans

# Populate countries
docker run --rm \
  -v $(pwd)/server:/app/server \
  -v $(pwd)/server/.env.production:/app/server/.env \
  --network host \
  exposcholar-server:latest \
  python manage.py populate_countries
```

**Collect Static Files:**
```bash
docker run --rm \
  -v $(pwd)/server:/app/server \
  -v $(pwd)/server/.env.production:/app/server/.env \
  -v $(pwd)/server/staticfiles:/app/server/staticfiles \
  --network host \
  exposcholar-server:latest \
  python manage.py collectstatic --noinput
```

#### Step 9: Run the Docker Container

**Create Docker Compose File for Application:**
```yaml
version: '3.8'

services:
  exposcholar:
    image: exposcholar-server:latest
    container_name: exposcholar-app
    env_file:
      - server/.env.production
    volumes:
      - ./server/staticfiles:/app/server/staticfiles
      - ./server/media:/app/server/media
    ports:
      - "127.0.0.1:8000:8000"
    restart: unless-stopped
    depends_on:
      - postgres
      - redis
    command: gunicorn config.wsgi:application --bind 0.0.0.0:8000 --workers 4
```

**Start Application:**
```bash
docker compose -f docker-compose.app.yml up -d
```

**Verify Container:**
```bash
docker ps
docker logs exposcholar-app
```

**Test Health Endpoint:**
```bash
curl http://localhost:8000/health/
```

#### Step 10: Set Up Domain and DNS

**Configure DNS Records:**

Add the following DNS records to your domain registrar:

| Type | Name | Value | TTL |
|------|------|-------|-----|
| A | @ | Your VPS IP | 3600 |
| A | www | Your VPS IP | 3600 |

**Verify DNS Propagation:**
```bash
dig yourdomain.com
dig www.yourdomain.com
```

#### Step 11: Set Up Nginx Reverse Proxy

**Install Nginx:**
```bash
sudo apt install nginx -y
```

**Create Nginx Configuration:**
```bash
sudo nano /etc/nginx/sites-available/exposcholar
```

**Configuration Content:**
```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    # Redirect to HTTPS (will be configured after SSL)
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name yourdomain.com www.yourdomain.com;

    # SSL certificates (will be added by certbot)
    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;

    # SSL configuration
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Static files
    location /static/ {
        alias /opt/exposcholar/server/staticfiles/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # Media files
    location /media/ {
        alias /opt/exposcholar/server/media/;
        expires 7d;
        add_header Cache-Control "public";
    }

    # Proxy to Django
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
    }
}
```

**Enable Site:**
```bash
sudo ln -s /etc/nginx/sites-available/exposcholar /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

#### Step 12: Set Up SSL/HTTPS

**Install Certbot:**
```bash
sudo apt install certbot python3-certbot-nginx -y
```

**Obtain SSL Certificate:**
```bash
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

**Verify Auto-Renewal:**
```bash
sudo certbot renew --dry-run
```

**Test HTTPS:**
```bash
curl https://yourdomain.com/health/
```

#### Step 13: Test Your Deployment

**Verify All Services:**
```bash
# Check containers
docker ps

# Check Nginx
sudo systemctl status nginx

# Check application logs
docker logs exposcholar-app

# Test endpoints
curl https://yourdomain.com/health/
curl https://yourdomain.com/api/
```

**Create Test User:**
```bash
docker exec -it exposcholar-app python manage.py createsuperuser
```

### Troubleshooting

**Container Won't Start:**
- Check logs: `docker logs exposcholar-app`
- Verify environment variables: `docker exec exposcholar-app env | grep DJANGO`
- Check database connectivity: `docker exec exposcholar-app python manage.py dbshell`

**Database Connection Errors:**
- Verify PostgreSQL is running: `docker ps | grep postgres`
- Check connection string in `.env.production`
- Test connection: `docker exec exposcholar-postgres psql -U exposcholar -d exposcholar`

**Static Files Not Loading:**
- Verify static files collected: `ls -la server/staticfiles/`
- Check Nginx configuration: `sudo nginx -t`
- Verify file permissions: `sudo chown -R www-data:www-data server/staticfiles/`

**SSL Certificate Issues:**
- Verify DNS records: `dig yourdomain.com`
- Check certbot logs: `sudo journalctl -u certbot.timer`
- Manually renew: `sudo certbot renew`

### Maintenance

**Update Application:**
```bash
cd /opt/exposcholar
git pull origin main
docker build -f infrastructure/docker/Dockerfile -t exposcholar-server:latest .
docker compose -f docker-compose.app.yml restart
```

**Backup Database:**
```bash
docker exec exposcholar-postgres pg_dump -U exposcholar exposcholar > backup_$(date +%Y%m%d).sql
```

**Monitor Logs:**
```bash
docker logs -f exposcholar-app
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

## Kubernetes Deployment

Kubernetes deployment provides orchestration, scalability, and high availability for production environments.

### Prerequisites

- Kubernetes cluster (1.24+)
- `kubectl` configured with cluster access
- Container registry access
- Ingress controller installed
- cert-manager installed (for TLS)

### Deployment Process

**1. Build and Push Docker Image:**
```bash
docker build -f infrastructure/docker/Dockerfile -t your-registry/exposcholar-server:v1.0.0 .
docker push your-registry/exposcholar-server:v1.0.0
```

**2. Apply Kubernetes Manifests:**
```bash
# Create namespace
kubectl apply -f infrastructure/kubernetes/namespace.yaml

# Create ConfigMap and Secrets
kubectl create secret generic exposcholar-secrets \
  --from-env-file=server/.env.production \
  -n exposcholar

# Apply deployments
kubectl apply -f infrastructure/kubernetes/deployment.yaml
kubectl apply -f infrastructure/kubernetes/service.yaml
kubectl apply -f infrastructure/kubernetes/ingress.yaml
```

**3. Verify Deployment:**
```bash
kubectl get pods -n exposcholar
kubectl get services -n exposcholar
kubectl get ingress -n exposcholar
```

**4. Check Rollout Status:**
```bash
kubectl rollout status deployment/exposcholar-server -n exposcholar
```

For detailed Kubernetes deployment instructions, see `infrastructure/kubernetes/README.md`.

## VPS Manual Deployment

Manual deployment installs ExpoScholar directly on a VPS without containerization. This method provides more control but requires manual dependency management.

### Prerequisites

- Python 3.11+
- PostgreSQL 13+
- Redis 6+
- Nginx 1.18+
- Gunicorn
- Systemd

### Deployment Process

**1. Install System Dependencies:**
```bash
sudo apt update
sudo apt install python3.11 python3.11-venv python3-pip postgresql-13 redis-server nginx -y
```

**2. Create Database:**
```bash
sudo -u postgres psql
CREATE DATABASE exposcholar;
CREATE USER exposcholar WITH PASSWORD 'your-password';
GRANT ALL PRIVILEGES ON DATABASE exposcholar TO exposcholar;
\q
```

**3. Setup Python Environment:**
```bash
cd /opt/exposcholar/server
python3.11 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**4. Configure Environment:**
```bash
cp env.example .env.production
nano .env.production  # Configure as described in Docker deployment
```

**5. Run Migrations:**
```bash
python manage.py migrate
python manage.py setup_subscription_plans
python manage.py populate_countries
python manage.py collectstatic --noinput
```

**6. Create Systemd Service:**
```bash
sudo nano /etc/systemd/system/exposcholar.service
```

**Service Configuration:**
```ini
[Unit]
Description=ExpoScholar Gunicorn Service
After=network.target postgresql.service redis.service

[Service]
User=exposcholar
Group=exposcholar
WorkingDirectory=/opt/exposcholar/server
Environment="PATH=/opt/exposcholar/server/venv/bin"
ExecStart=/opt/exposcholar/server/venv/bin/gunicorn \
    config.wsgi:application \
    --bind 127.0.0.1:8000 \
    --workers 4 \
    --timeout 120

[Install]
WantedBy=multi-user.target
```

**7. Start Services:**
```bash
sudo systemctl daemon-reload
sudo systemctl enable exposcholar
sudo systemctl start exposcholar
sudo systemctl status exposcholar
```

**8. Configure Nginx:**
Follow the Nginx configuration steps from the Docker deployment guide.

## Deployment Verification Checklist

After deployment, verify the following:

- [ ] Application container/service is running
- [ ] Database migrations completed successfully
- [ ] Static files are being served correctly
- [ ] Health endpoint responds: `/health/`
- [ ] API endpoints are accessible: `/api/`
- [ ] Admin interface is accessible: `/admin/`
- [ ] SSL certificate is valid and auto-renewal configured
- [ ] Nginx reverse proxy is configured correctly
- [ ] Logs are being generated and accessible
- [ ] Backup procedures are in place
- [ ] Monitoring and alerting configured (optional)

## Additional Resources

- **Docker Documentation:** https://docs.docker.com/
- **Kubernetes Documentation:** https://kubernetes.io/docs/
- **Nginx Documentation:** https://nginx.org/en/docs/
- **Let's Encrypt Documentation:** https://letsencrypt.org/docs/
- **PostgreSQL Documentation:** https://www.postgresql.org/docs/
- **Redis Documentation:** https://redis.io/documentation

For detailed troubleshooting, see the [[Troubleshooting]] page.

---

*Last Updated: 2025-01-25*  
*ExpoScholar Version: v0.9.3-beta+3*

