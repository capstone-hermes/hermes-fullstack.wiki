# Troubleshooting

## Overview

This guide helps resolve common issues encountered when setting up, running, or testing the Weak Website application. Issues are categorized by component and include step-by-step resolution instructions.

## 🚨 Before You Begin

### Quick Diagnosis Checklist
- [ ] All Docker containers are running (`docker-compose ps`)
- [ ] Required ports are available (8080, 8081, 3306)
- [ ] Environment variables are properly set
- [ ] Network connectivity between containers
- [ ] Sufficient system resources (RAM, disk space)

## Installation and Setup Issues

### Docker and Docker Compose Issues

#### Issue: "docker: command not found"
**Symptoms**: Docker commands fail with "command not found"

**Solution**:
```bash
# Ubuntu/Debian
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
sudo usermod -aG docker $USER
newgrp docker

# macOS
brew install docker

# Verify installation
docker --version
docker-compose --version
```

#### Issue: "Permission denied while trying to connect to Docker daemon"
**Symptoms**: Docker commands fail with permission errors

**Solution**:
```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Apply group changes immediately
newgrp docker

# Or restart session/reboot

# Verify fix
docker ps
```

#### Issue: "Port already in use" errors
**Symptoms**: `docker-compose up` fails with "port is already allocated"

**Diagnosis**:
```bash
# Check what's using the ports
netstat -tulpn | grep -E ':8080|:8081|:3306'
lsof -i :8080
lsof -i :8081
lsof -i :3306
```

**Solution**:
```bash
# Kill processes using the ports
sudo kill -9 $(lsof -t -i:8080)
sudo kill -9 $(lsof -t -i:8081)
sudo kill -9 $(lsof -t -i:3306)

# Or use different ports in .env file
SERVER_PORT=8082
CLIENT_PORT=8083
DB_PORT=3307

# Restart with new ports
docker-compose down
docker-compose up --build -d
```

#### Issue: "No space left on device"
**Symptoms**: Docker build or container startup fails with disk space errors

**Diagnosis**:
```bash
# Check disk space
df -h

# Check Docker space usage
docker system df
```

**Solution**:
```bash
# Clean up Docker resources
docker system prune -a -f
docker volume prune -f
docker network prune -f

# Remove unused images
docker image prune -a -f

# Clean up old containers
docker container prune -f

# If still insufficient space, free up system disk space
sudo apt autoremove
sudo apt autoclean
```

### Environment Configuration Issues

#### Issue: Environment variables not loaded
**Symptoms**: Application uses default values instead of .env values

**Diagnosis**:
```bash
# Check if .env file exists
ls -la .env

# Check .env file contents
cat .env

# Verify environment in containers
docker-compose exec server printenv | grep DB_
```

**Solution**:
```bash
# Create .env file if missing
cp .env.example .env

# Ensure proper format (no spaces around =)
# Good: DB_HOST=localhost
# Bad:  DB_HOST = localhost

# Restart containers to apply changes
docker-compose down
docker-compose up -d

# Verify variables are loaded
docker-compose exec server node -e "console.log(process.env.DB_HOST)"
```

#### Issue: Database connection refused
**Symptoms**: Server logs show "ECONNREFUSED" or "Can't connect to MySQL"

**Diagnosis**:
```bash
# Check database container status
docker-compose ps db

# Check database logs
docker-compose logs db

# Test database connectivity
docker-compose exec db mysql -u user -ppassword -e "SELECT 1;"
```

**Solution**:
```bash
# Wait for database to fully initialize (especially on first run)
sleep 30

# Check database initialization logs
docker-compose logs db | grep "ready for connections"

# Manually connect to verify
docker-compose exec db mysql -u root -p

# If database won't start, reset it
docker-compose down -v  # WARNING: This deletes all data
docker-compose up -d db
```

## Application Runtime Issues

### Server-Side Issues

#### Issue: Server fails to start
**Symptoms**: Server container exits immediately or shows startup errors

**Diagnosis**:
```bash
# Check server logs
docker-compose logs server

# Check if server process is running
docker-compose exec server ps aux

# Test server startup manually
docker-compose exec server npm run start:dev
```

**Common Solutions**:

**TypeScript compilation errors**:
```bash
# Clean and rebuild
docker-compose exec server rm -rf dist node_modules
docker-compose exec server npm install
docker-compose exec server npm run build

# Or rebuild container
docker-compose build --no-cache server
```

**Dependency issues**:
```bash
# Update dependencies
docker-compose exec server npm audit fix
docker-compose exec server npm update

# Clear npm cache
docker-compose exec server npm cache clean --force
```

**Database migration errors**:
```bash
# Reset database schema
docker-compose exec server npm run migration:reset

# Or manually drop and recreate
docker-compose exec db mysql -u user -ppassword hermes-weak-website-db -e "DROP DATABASE IF EXISTS \`hermes-weak-website-db\`; CREATE DATABASE \`hermes-weak-website-db\`;"
```

#### Issue: Server responds with 500 errors
**Symptoms**: API endpoints return Internal Server Error

**Diagnosis**:
```bash
# Check detailed server logs
docker-compose logs server --tail 100

# Test specific endpoints
curl -v http://localhost:8080/
curl -v http://localhost:8080/api

# Check server health
curl http://localhost:8080/health
```

**Solutions**:

**Database connection issues**:
```bash
# Verify database credentials in logs
docker-compose logs server | grep -i "database\|mysql\|connection"

# Test database connection manually
docker-compose exec server node -e "
const mysql = require('mysql2');
const conn = mysql.createConnection({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_DATABASE
});
conn.connect(err => console.log(err ? 'Error: ' + err.message : 'Connected!'));
"
```

**Missing environment variables**:
```bash
# Check required variables
docker-compose exec server node -e "
const required = ['DB_HOST', 'DB_USER', 'DB_PASSWORD', 'DB_DATABASE', 'JWT_SECRET'];
required.forEach(var => console.log(var + ':', process.env[var] || 'MISSING'));
"
```

### Client-Side Issues

#### Issue: Client fails to load
**Symptoms**: Browser shows blank page or loading errors

**Diagnosis**:
```bash
# Check client container status
docker-compose ps client

# Check client logs
docker-compose logs client

# Test client directly
curl -I http://localhost:8081
```

**Solutions**:

**Build failures**:
```bash
# Clear build cache and rebuild
docker-compose exec client rm -rf node_modules dist
docker-compose exec client npm install
docker-compose exec client npm run build

# Or rebuild container
docker-compose build --no-cache client
```

**Development server issues**:
```bash
# Restart development server
docker-compose restart client

# Check for port conflicts
netstat -tulpn | grep 8081
```

#### Issue: Client can't connect to server
**Symptoms**: API calls fail with network errors or CORS issues

**Diagnosis**:
```bash
# Check if server is accessible from client container
docker-compose exec client curl http://server:8080/api

# Check CORS headers
curl -H "Origin: http://localhost:8081" \
     -H "Access-Control-Request-Method: POST" \
     -H "Access-Control-Request-Headers: Content-Type" \
     -X OPTIONS \
     http://localhost:8080/auth/login
```

**Solutions**:

**CORS configuration**:
```bash
# Verify CLIENT_URL in server environment
docker-compose exec server node -e "console.log('CLIENT_URL:', process.env.CLIENT_URL)"

# Update .env if needed
echo "CLIENT_URL=http://localhost:8081" >> .env
docker-compose restart server
```

**Network connectivity**:
```bash
# Test server accessibility
curl http://localhost:8080/api

# Check Docker network
docker network ls
docker network inspect weak-website_app-network
```

### Database Issues

#### Issue: Database won't start
**Symptoms**: MySQL container exits or fails to initialize

**Diagnosis**:
```bash
# Check MySQL logs
docker-compose logs db

# Check MySQL data directory permissions
docker-compose exec db ls -la /var/lib/mysql

# Check available disk space
df -h
```

**Solutions**:

**Initialization failures**:
```bash
# Remove existing data and restart fresh
docker-compose down -v
docker volume prune -f
docker-compose up -d db

# Wait for initialization
docker-compose logs -f db
```

**Permission issues**:
```bash
# Fix MySQL data directory permissions
docker-compose down
sudo chown -R 999:999 ./mysql-data
docker-compose up -d db
```

**Memory issues**:
```bash
# Reduce MySQL memory usage
echo "innodb_buffer_pool_size = 64M" >> mysql.conf
docker-compose restart db
```

#### Issue: Database connection timeout
**Symptoms**: Applications can't connect to database after startup

**Diagnosis**:
```bash
# Check if MySQL is ready
docker-compose exec db mysqladmin ping -h localhost

# Check MySQL process list
docker-compose exec db mysqladmin processlist -u root -p

# Test connection with timeout
timeout 10 docker-compose exec db mysql -u user -ppassword -e "SELECT 1;"
```

**Solution**:
```bash
# Increase connection timeout in application
# Add to .env:
echo "DB_CONNECT_TIMEOUT=60000" >> .env
echo "DB_ACQUIRE_TIMEOUT=60000" >> .env

# Restart services
docker-compose restart server
```

## Security Testing Issues

### Vulnerability Testing Problems

#### Issue: SQL injection doesn't work
**Symptoms**: Expected SQL injection payloads don't succeed

**Diagnosis**:
```bash
# Test basic authentication
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@test.com","password":"password123"}'

# Test simple SQL injection
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin'\''--","password":"anything"}'

# Check server logs for SQL errors
docker-compose logs server | grep -i sql
```

**Solutions**:

**Check application is actually vulnerable**:
```bash
# Verify vulnerable code is active
docker-compose exec server grep -r "userRepository.query" src/

# Check if SQL logging is enabled
docker-compose logs server | grep "SELECT \* FROM user"
```

**Verify payload formatting**:
```bash
# Use proper JSON escaping
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"admin'--\",\"password\":\"test\"}"

# Try different payloads
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin\" OR \"1\"=\"1\"--","password":"test"}'
```

#### Issue: XSS payloads don't execute
**Symptoms**: XSS payloads are stored but don't execute in browser

**Diagnosis**:
```bash
# Check if payload is actually stored
curl http://localhost:8080/posts/all | grep "<script>"

# Check browser console for CSP errors
# Open browser dev tools and look for Content Security Policy errors
```

**Solutions**:

**Authentication required**:
```bash
# Get authentication token first
TOKEN=$(curl -s -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@test.com","password":"password123"}' | \
  jq -r '.token')

# Create post with token
curl -X POST http://localhost:8080/posts/create \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"content":"<script>alert('\''XSS'\'')</script>"}'
```

**Check CSP headers**:
```bash
# Check for Content Security Policy
curl -I http://localhost:8081 | grep -i "content-security-policy"
```

#### Issue: Command injection endpoint not found
**Symptoms**: `/file/execute` endpoint returns 404

**Diagnosis**:
```bash
# Check if endpoint exists
curl -I http://localhost:8080/file/execute

# Check available endpoints
curl http://localhost:8080/api

# Check server logs for route registration
docker-compose logs server | grep -i route
```

**Solution**:
```bash
# Verify server is running latest code
docker-compose build --no-cache server
docker-compose up -d server

# Check if FileModule is imported
docker-compose exec server grep -r "FileModule" src/
```

### Performance Issues

#### Issue: Application is slow or unresponsive
**Symptoms**: Long response times, timeouts, high resource usage

**Diagnosis**:
```bash
# Check container resource usage
docker stats

# Check system resources
htop
free -h
df -h

# Check container logs for performance issues
docker-compose logs server | grep -i "timeout\|slow\|error"
```

**Solutions**:

**Increase container resources**:
```yaml
# Add to docker-compose.yml
services:
  server:
    deploy:
      resources:
        limits:
          memory: 1G
          cpus: "1.0"
        reservations:
          memory: 512M
          cpus: "0.5"
```

**Database performance tuning**:
```bash
# Add MySQL performance settings
echo "
[mysqld]
innodb_buffer_pool_size = 256M
query_cache_size = 32M
query_cache_type = 1
" > mysql-performance.conf

# Mount in docker-compose.yml
volumes:
  - ./mysql-performance.conf:/etc/mysql/conf.d/performance.cnf
```

**Application tuning**:
```bash
# Increase Node.js memory limit
echo "NODE_OPTIONS=--max-old-space-size=2048" >> .env
docker-compose restart server
```

## Network and Connectivity Issues

### Port and Firewall Issues

#### Issue: Can't access application from outside Docker host
**Symptoms**: Application works locally but not from other machines

**Diagnosis**:
```bash
# Check if ports are bound to all interfaces
netstat -tulpn | grep -E ':8080|:8081'

# Test local access
curl http://localhost:8081
curl http://127.0.0.1:8080

# Test from host IP
curl http://$(hostname -I | cut -d' ' -f1):8081
```

**Solution**:
```bash
# Ensure ports are bound to 0.0.0.0 in docker-compose.yml
services:
  server:
    ports:
      - "0.0.0.0:8080:8080"  # Explicitly bind to all interfaces
  client:
    ports:
      - "0.0.0.0:8081:8081"

# Check firewall settings
sudo ufw status
sudo iptables -L

# Allow ports through firewall (Ubuntu)
sudo ufw allow 8080
sudo ufw allow 8081
```

### DNS and Service Discovery Issues

#### Issue: Services can't communicate with each other
**Symptoms**: Server can't connect to database, client can't reach server

**Diagnosis**:
```bash
# Check Docker network
docker network ls
docker network inspect weak-website_app-network

# Test service resolution
docker-compose exec server nslookup db
docker-compose exec client nslookup server

# Test connectivity
docker-compose exec server ping db
docker-compose exec client curl http://server:8080
```

**Solution**:
```bash
# Recreate network
docker-compose down
docker network prune
docker-compose up -d

# Check service names in docker-compose.yml match environment variables
# DB_HOST should match database service name (usually 'db')
```

## Common Error Messages and Solutions

### "ENOTFOUND" or "getaddrinfo ENOTFOUND"
**Cause**: DNS resolution failure
**Solution**:
```bash
# Check service names in docker-compose.yml
# Ensure DB_HOST matches database service name
echo "DB_HOST=db" >> .env
docker-compose restart server
```

### "ECONNREFUSED"
**Cause**: Service not running or wrong port
**Solution**:
```bash
# Check if target service is running
docker-compose ps

# Verify port configuration
docker-compose exec server netstat -tulpn
```

### "EADDRINUSE" 
**Cause**: Port already in use
**Solution**:
```bash
# Find and kill process using port
sudo netstat -tulpn | grep :8080
sudo kill -9 <PID>

# Or use different port
echo "SERVER_PORT=8082" >> .env
```

### "Permission denied"
**Cause**: File or directory permission issues
**Solution**:
```bash
# Fix file permissions
sudo chown -R $USER:$USER .
chmod -R 755 .

# Fix Docker socket permissions
sudo chmod 666 /var/run/docker.sock
```

### "No such file or directory"
**Cause**: Missing files or incorrect paths
**Solution**:
```bash
# Check file exists
ls -la .env
ls -la docker-compose.yml

# Verify working directory
pwd
ls -la
```

## Logging and Debugging

### Enable Debug Logging

#### Application Debug Logging
```bash
# Enable debug mode
echo "DEBUG_MODE=true" >> .env
echo "LOG_LEVEL=debug" >> .env

# Restart to apply
docker-compose restart

# View logs
docker-compose logs -f server
```

#### Database Query Logging
```bash
# Enable MySQL query logging
docker-compose exec db mysql -u root -p -e "
SET GLOBAL general_log = 'ON';
SET GLOBAL log_output = 'TABLE';
"

# View query log
docker-compose exec db mysql -u root -p -e "
SELECT * FROM mysql.general_log ORDER BY event_time DESC LIMIT 10;
"
```

### Log Analysis Commands
```bash
# Follow all logs
docker-compose logs -f

# Filter specific service logs
docker-compose logs -f server | grep -i error

# Search logs for specific errors
docker-compose logs server 2>&1 | grep -i "sql\|error\|exception"

# Export logs for analysis
docker-compose logs > application_logs.txt
```

## Recovery Procedures

### Complete Reset
```bash
#!/bin/bash
# complete_reset.sh - Nuclear option to reset everything

echo "⚠️  This will delete ALL data and containers!"
read -p "Are you sure? (yes/no): " confirm

if [ "$confirm" = "yes" ]; then
    echo "Stopping and removing all containers..."
    docker-compose down -v
    
    echo "Removing all Docker resources..."
    docker system prune -a -f
    docker volume prune -f
    
    echo "Removing local files..."
    rm -rf node_modules dist logs uploads
    
    echo "Rebuilding from scratch..."
    docker-compose build --no-cache
    docker-compose up -d
    
    echo "✅ Complete reset finished!"
    echo "Wait 30 seconds for services to initialize..."
    sleep 30
    
    echo "Testing connectivity..."
    curl -I http://localhost:8081
    curl -I http://localhost:8080/api
else
    echo "Reset cancelled."
fi
```

### Backup and Restore
```bash
# Backup current state
docker-compose exec db mysqldump -u user -ppassword hermes-weak-website-db > backup.sql
cp .env .env.backup

# Restore from backup
docker-compose exec db mysql -u user -ppassword hermes-weak-website-db < backup.sql
cp .env.backup .env
docker-compose restart
```

## Getting Help

### Information Gathering for Support
```bash
#!/bin/bash
# support_info.sh - Gather diagnostic information

echo "=== WEAK WEBSITE DIAGNOSTIC INFORMATION ==="
echo "Date: $(date)"
echo "System: $(uname -a)"
echo ""

echo "=== Docker Information ==="
docker --version
docker-compose --version
docker system df
echo ""

echo "=== Container Status ==="
docker-compose ps
echo ""

echo "=== Port Status ==="
netstat -tulpn | grep -E ':8080|:8081|:3306'
echo ""

echo "=== Recent Logs ==="
echo "--- Server Logs ---"
docker-compose logs --tail 20 server
echo ""
echo "--- Client Logs ---"
docker-compose logs --tail 20 client
echo ""
echo "--- Database Logs ---"
docker-compose logs --tail 20 db
echo ""

echo "=== Environment Configuration ==="
cat .env 2>/dev/null || echo ".env file not found"
echo ""

echo "=== Disk Space ==="
df -h
echo ""

echo "=== Memory Usage ==="
free -h
```

### Self-Diagnosis Checklist
- [ ] All services running: `docker-compose ps`
- [ ] Ports accessible: `curl http://localhost:8081` and `curl http://localhost:8080/api`
- [ ] Database responding: `docker-compose exec db mysql -u user -ppassword -e "SELECT 1;"`
- [ ] Environment variables set: `cat .env`
- [ ] No port conflicts: `netstat -tulpn | grep -E ':8080|:8081|:3306'`
- [ ] Sufficient resources: `df -h` and `free -h`
- [ ] Recent logs checked: `docker-compose logs --tail 50`

---

**Related Documentation**:
- [[Installation|Installation]] - Initial setup instructions
- [[Configuration|Configuration]] - Environment configuration details
- [[Quick Start Guide|Quick-Start-Guide]] - Basic usage instructions
- [[Tools and Scripts|Tools-and-Scripts]] - Testing and diagnostic tools