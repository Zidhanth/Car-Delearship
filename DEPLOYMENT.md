# Deployment Guide for Second Hand Cars Project

## Prerequisites
- Docker and Docker Compose installed
- 2GB minimum free disk space for PostgreSQL and application

## Quick Start (Local Development)

### 1. Create Environment File
```bash
cp .env.example .env
```

Update `.env` with your desired values:
```
SECRET_KEY=your-secret-key-here
DEBUG=False
DB_PASSWORD=your-secure-password
```

### 2. Start Services
```bash
docker compose up --pull always
```

The application will:
- Create and initialize the PostgreSQL database
- Run migrations automatically
- Collect static files
- Start the Django app on port 8000
- Start nginx reverse proxy on port 80

### 3. Access the Application
- Web app: http://localhost
- Django admin: http://localhost/admin
- API: http://localhost/api

### 4. Create Superuser
```bash
docker compose exec web python manage.py createsuperuser
```

## Production Deployment

### 1. Environment Setup
Update `.env` with production values:
```
SECRET_KEY=<generate-a-new-secure-key>
DEBUG=False
ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com
DB_PASSWORD=<strong-password>
SECURE_SSL_REDIRECT=True
SESSION_COOKIE_SECURE=True
CSRF_COOKIE_SECURE=True
```

### 2. SSL/HTTPS Setup
For production with SSL, update `nginx.conf`:
- Add SSL certificate paths
- Configure SSL directives
- Add redirect from HTTP to HTTPS

### 3. Deploy
```bash
docker compose up -d
```

### 4. Monitor
```bash
# View logs
docker compose logs -f web

# Check container status
docker compose ps

# View database status
docker compose exec db psql -U postgres -d secondhandcars_db -c "\l"
```

## Management Commands

### Database Operations
```bash
# Migrations
docker compose exec web python manage.py makemigrations
docker compose exec web python manage.py migrate

# Backup database
docker compose exec db pg_dump -U postgres secondhandcars_db > backup.sql

# Restore database
docker compose exec -T db psql -U postgres secondhandcars_db < backup.sql
```

### Static Files
```bash
# Collect static files
docker compose exec web python manage.py collectstatic --noinput

# Clear cache
docker compose exec web python manage.py clear_cache
```

### Restart Services
```bash
# Restart all services
docker compose restart

# Restart specific service
docker compose restart web
docker compose restart db
docker compose restart nginx
```

## Troubleshooting

### Database Connection Issues
```bash
# Check if DB is running
docker compose ps db

# Check DB logs
docker compose logs db

# Test connection
docker compose exec web python manage.py dbshell
```

### Static Files Not Showing
```bash
# Recreate static files
docker compose exec web python manage.py collectstatic --clear --noinput

# Restart nginx
docker compose restart nginx
```

### Port Already in Use
```bash
# Find process using port 80
netstat -ano | findstr :80

# Kill process
taskkill /PID <PID> /F

# Or change port in docker-compose.yml
```

### Out of Disk Space
```bash
# Clean up Docker resources
docker system prune -a

# Check disk usage
docker system df
```

## Backup & Restore

### Full Backup
```bash
# Backup database
docker compose exec db pg_dump -U postgres secondhandcars_db > backup-$(date +%Y%m%d).sql

# Backup media files
xcopy media media_backup /E /I
```

### Restore from Backup
```bash
# Restore database
docker compose exec -T db psql -U postgres secondhandcars_db < backup-YYYYMMDD.sql

# Restore media files
xcopy media_backup media /E /I /Y
```

## Scaling for High Traffic

For production with higher traffic:

1. **Database**: Use managed PostgreSQL (AWS RDS, Azure Database)
2. **Static Files**: Use CDN or S3
3. **Load Balancer**: Add reverse proxy (nginx, haproxy)
4. **Container Orchestration**: Consider Kubernetes or Docker Swarm

## Security Checklist

- [ ] Change SECRET_KEY from default
- [ ] Set DEBUG=False
- [ ] Configure ALLOWED_HOSTS
- [ ] Set strong DB_PASSWORD
- [ ] Enable SSL/HTTPS
- [ ] Use environment variables for secrets
- [ ] Set up firewall rules
- [ ] Enable Django security middleware
- [ ] Regular backups configured
- [ ] Monitor logs for errors

## Support

For issues, check:
- `docker compose logs` for error messages
- Django documentation: https://docs.djangoproject.com
- Docker documentation: https://docs.docker.com
