# Configuration

## Overview

This guide covers the configuration options available for the Weak Website application, including environment variables, Docker settings, database configuration, and security parameters. Understanding these configurations is essential for both deployment and security testing purposes.

## Environment Configuration

### Environment Variables

#### Server Configuration
```bash
# Core server settings
SERVER_PORT=8080                    # Port for NestJS server
SERVER_PROTOCOL=http               # Protocol (http/https)
SERVER_HOST=localhost              # Server hostname
JWT_SECRET=hardcoded-secret        # JWT signing secret (intentionally weak)

# Client integration
CLIENT_URL=http://localhost:8081   # Client application URL for CORS
```

#### Database Configuration
```bash
# Database connection settings
DB_HOST=db                         # Database hostname (Docker service name)
DB_PORT=3306                       # MySQL port
DB_USER=user                       # Database username
DB_PASSWORD=password               # Database password (weak for education)
DB_DATABASE=hermes-weak-website-db # Database name

# Database options
DB_SYNCHRONIZE=true                # Auto-sync schema (development only)
DB_LOGGING=true                    # Enable SQL query logging
```

#### Client Configuration
```bash
# Client application settings
CLIENT_PORT=8081                   # Port for React development server
VITE_SERVER_URL=http://localhost:8080  # API server URL for client

# Build settings
NODE_ENV=development               # Environment mode
GENERATE_SOURCEMAP=true           # Source map generation
```

#### Feature Flags
```bash
# Application features
SWAGGER_ENABLED=true               # Enable API documentation
DEBUG_MODE=true                    # Enhanced logging and debug info
VULNERABLE_MODE=true               # Enable intentional vulnerabilities
```

### Environment Files

#### Development Environment (`.env.development`)
```bash
# Development-specific settings
DB_HOST=localhost
SERVER_PORT=8080
CLIENT_PORT=8081
JWT_SECRET=hardcoded-secret
DEBUG_MODE=true
SWAGGER_ENABLED=true
VULNERABLE_MODE=true
```

#### Production Environment (`.env.production`)
```bash
# Production-like settings (still vulnerable for education)
DB_HOST=db
SERVER_PORT=8080
CLIENT_PORT=8081
JWT_SECRET=hardcoded-secret
DEBUG_MODE=false
SWAGGER_ENABLED=false
VULNERABLE_MODE=true
```

#### Testing Environment (`.env.test`)
```bash
# Testing configuration
DB_DATABASE=hermes-weak-website-test-db
DB_SYNCHRONIZE=true
JWT_SECRET=test-secret
DEBUG_MODE=true
LOGGING_LEVEL=debug
```

## Docker Configuration

### Docker Compose Development

#### docker-compose.dev.yml
```yaml
version: '3.8'

networks:
  app-network:
    driver: bridge

volumes:
  mysql-data:

services:
  db:
    image: mysql:latest
    container_name: weak-website-db
    environment:
      - MYSQL_ROOT_PASSWORD=${DB_PASSWORD:-password}
      - MYSQL_DATABASE=${DB_DATABASE:-hermes-weak-website-db}
      - MYSQL_USER=${DB_USER:-user}
      - MYSQL_PASSWORD=${DB_PASSWORD:-password}
    ports:
      - "3306:3306"
    networks:
      - app-network
    volumes:
      - mysql-data:/var/lib/mysql
    command: >
      --general-log=1
      --general-log-file=/var/log/mysql/general.log
      --log-queries-not-using-indexes=1
      --slow-query-log=1
      --slow-query-log-file=/var/log/mysql/slow.log
      --long_query_time=0

  server:
    build:
      context: ./server
      dockerfile: Dockerfile.dev
    container_name: weak-website-server
    ports:
      - "${SERVER_PORT:-8080}:${SERVER_PORT:-8080}"
    volumes:
      - ./server/src:/usr/src/app/src
      - ./server/logs:/usr/src/app/logs
    environment:
      - DB_HOST=${DB_HOST:-db}
      - DB_PORT=${DB_PORT:-3306}
      - DB_USER=${DB_USER:-user}
      - DB_PASSWORD=${DB_PASSWORD:-password}
      - DB_DATABASE=${DB_DATABASE:-hermes-weak-website-db}
      - JWT_SECRET=${JWT_SECRET:-hardcoded-secret}
      - SERVER_PORT=${SERVER_PORT:-8080}
      - CLIENT_URL=${CLIENT_URL:-http://localhost:8081}
      - SWAGGER_ENABLED=${SWAGGER_ENABLED:-true}
      - DEBUG_MODE=${DEBUG_MODE:-true}
    depends_on:
      - db
    networks:
      - app-network
    restart: unless-stopped

  client:
    build:
      context: ./client
      dockerfile: Dockerfile
    container_name: weak-website-client
    ports:
      - "${CLIENT_PORT:-8081}:${CLIENT_PORT:-8081}"
    volumes:
      - ./client/src:/usr/src/app/src
      - ./client/public:/usr/src/app/public
    environment:
      - VITE_CLIENT_PORT=${CLIENT_PORT:-8081}
      - VITE_SERVER_URL=${SERVER_URL:-http://localhost:8080}
      - NODE_ENV=${NODE_ENV:-development}
    depends_on:
      - server
    networks:
      - app-network
    restart: unless-stopped
```

### Container-specific Configuration

#### Server Dockerfile.dev
```dockerfile
FROM node:18-alpine

WORKDIR /usr/src/app

# Copy package files
COPY package*.json ./

# Install dependencies including dev dependencies
RUN npm install

# Copy source code
COPY . .

# Create logs directory
RUN mkdir -p logs

# Expose port
EXPOSE 8080

# Start in development mode with hot reload
CMD ["npm", "run", "start:dev"]
```

#### Client Dockerfile
```dockerfile
FROM node:18-alpine

WORKDIR /usr/src/app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy source code
COPY . .

# Expose port
EXPOSE 8081

# Start development server
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
```

## Database Configuration

### MySQL Configuration

#### Custom MySQL Configuration (mysql.conf)
```ini
[mysqld]
# Basic settings
bind-address = 0.0.0.0
port = 3306
max_connections = 200

# Logging (for vulnerability analysis)
general_log = 1
general_log_file = /var/log/mysql/general.log
slow_query_log = 1
slow_query_log_file = /var/log/mysql/slow.log
long_query_time = 0

# Security settings (intentionally weak for education)
skip-grant-tables = 0
local-infile = 1
secure-file-priv = ""

# Performance settings
innodb_buffer_pool_size = 128M
innodb_log_file_size = 64M
innodb_flush_log_at_trx_commit = 1

# Character set
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

# SQL Mode (relaxed for vulnerabilities)
sql_mode = ""
```

#### Database Initialization

##### init.sql
```sql
-- Create database if not exists
CREATE DATABASE IF NOT EXISTS `hermes-weak-website-db`;
USE `hermes-weak-website-db`;

-- Create users table with intentional vulnerabilities
CREATE TABLE IF NOT EXISTS `user` (
  `id` int NOT NULL AUTO_INCREMENT,
  `email` varchar(255) NOT NULL UNIQUE,
  `password` varchar(255) NOT NULL,  -- Stored in plain text (vulnerable)
  `role` varchar(50) DEFAULT 'user',
  `createdAt` datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`)
);

-- Create posts table
CREATE TABLE IF NOT EXISTS `post` (
  `id` int NOT NULL AUTO_INCREMENT,
  `content` text NOT NULL,  -- No length limit, XSS vulnerable
  `userId` int NOT NULL,
  `createdAt` datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  FOREIGN KEY (`userId`) REFERENCES `user`(`id`)
);

-- Insert default users (weak credentials for testing)
INSERT IGNORE INTO `user` (`email`, `password`, `role`) VALUES
('admin@test.com', 'password123', 'admin'),
('user@test.com', 'userpass123', 'user'),
('demo@test.com', 'demo123', 'user');

-- Insert sample posts with potential XSS
INSERT IGNORE INTO `post` (`content`, `userId`) VALUES
('Welcome to the vulnerable social platform!', 1),
('<script>console.log("XSS Demo")</script>', 1),
('This is a normal user post.', 2);

-- Create additional tables for file metadata (if needed)
CREATE TABLE IF NOT EXISTS `file_upload` (
  `id` int NOT NULL AUTO_INCREMENT,
  `filename` varchar(255) NOT NULL,
  `originalname` varchar(255) NOT NULL,
  `path` varchar(500) NOT NULL,
  `size` bigint NOT NULL,
  `mimetype` varchar(100),
  `uploadedAt` datetime(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`)
);
```

## Application Configuration

### Server Configuration (TypeScript)

#### app.module.ts Configuration
```typescript
import { Module, NestModule, MiddlewareConsumer } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { ConfigModule } from '@nestjs/config';

@Module({
  imports: [
    // Environment configuration
    ConfigModule.forRoot({
      isGlobal: true,
      envFilePath: ['.env.local', '.env'],
    }),
    
    // Database configuration
    TypeOrmModule.forRoot({
      type: 'mysql',
      host: process.env.DB_HOST || 'db',
      port: parseInt(process.env.DB_PORT) || 3306,
      username: process.env.DB_USER || 'user',
      password: process.env.DB_PASSWORD || 'password',
      database: process.env.DB_DATABASE || 'hermes-weak-website-db',
      entities: [path.join(__dirname, '**', '*.entity.{ts,js}')],
      synchronize: process.env.DB_SYNCHRONIZE === 'true', // Dangerous in production
      logging: process.env.DB_LOGGING === 'true',
      // Intentionally insecure connection settings
      ssl: false,
      extra: {
        trustServerCertificate: true,
      }
    }),
    
    // Application modules
    UserModule,
    AuthModule,
    PostModule,
    FileModule,
    // ... other modules
  ]
})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    // Apply vulnerable middleware globally
    consumer.apply(VulnerableParamsMiddleware).forRoutes('*');
  }
}
```

#### main.ts Configuration
```typescript
import { NestFactory } from '@nestjs/core';
import { SwaggerModule, DocumentBuilder } from '@nestjs/swagger';
import { AppModule } from './app.module';
import { VulnerableExceptionFilter } from './vulnerable-exception.filter';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  
  // CORS configuration (intentionally permissive)
  app.enableCors({
    origin: process.env.CLIENT_URL || 'http://localhost:8081',
    credentials: true,
    methods: ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS'],
    allowedHeaders: ['Content-Type', 'Authorization', 'X-Requested-With'],
  });
  
  // Global exception filter (exposes sensitive information)
  app.useGlobalFilters(new VulnerableExceptionFilter());
  
  // Swagger documentation
  if (process.env.SWAGGER_ENABLED === 'true') {
    const config = new DocumentBuilder()
      .setTitle('Weak Website API')
      .setDescription('Intentionally vulnerable API for educational purposes')
      .setVersion('1.0')
      .addBearerAuth()
      .build();
    
    const document = SwaggerModule.createDocument(app, config);
    SwaggerModule.setup('api', app, document);
  }
  
  // Security headers (intentionally weak)
  app.use((req, res, next) => {
    // Intentionally missing security headers for vulnerability demonstration
    res.removeHeader('X-Powered-By');
    next();
  });
  
  const port = process.env.SERVER_PORT || 8080;
  await app.listen(port);
  console.log(`Server running on http://localhost:${port}`);
  
  if (process.env.SWAGGER_ENABLED === 'true') {
    console.log(`API Documentation: http://localhost:${port}/api`);
  }
}

bootstrap();
```

### Client Configuration

#### vite.config.ts
```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react-swc'
import path from 'path'

export default defineConfig({
  plugins: [react()],
  
  // Development server configuration
  server: {
    port: parseInt(process.env.VITE_CLIENT_PORT) || 8081,
    host: '0.0.0.0', // Allow external connections in Docker
    proxy: {
      '/api': {
        target: process.env.VITE_SERVER_URL || 'http://localhost:8080',
        changeOrigin: true,
        secure: false
      }
    }
  },
  
  // Path resolution
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
  
  // Build configuration
  build: {
    outDir: 'dist',
    sourcemap: process.env.GENERATE_SOURCEMAP === 'true',
    minify: process.env.NODE_ENV === 'production',
  },
  
  // Define global variables
  define: {
    __API_URL__: JSON.stringify(process.env.VITE_SERVER_URL || 'http://localhost:8080'),
  }
})
```

## Security Configuration (Intentionally Weak)

### JWT Configuration
```typescript
// auth.service.ts - Intentionally vulnerable JWT implementation
export class AuthService {
  // Hardcoded secret (vulnerability)
  private readonly jwtSecret = process.env.JWT_SECRET || 'hardcoded-secret';
  
  generateToken(userId: number): string {
    return jwt.sign(
      { userId }, 
      this.jwtSecret,  // Weak secret
      { 
        // No expiration (vulnerability)
        algorithm: 'HS256'  // Weak algorithm choice
      }
    );
  }
}
```

### CORS Configuration
```typescript
// Intentionally permissive CORS settings
app.enableCors({
  origin: '*',  // Allow all origins (vulnerable)
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS', 'PATCH'],
  allowedHeaders: '*',  // Allow all headers
});
```

### File Upload Configuration
```typescript
// file.controller.ts - Insecure file upload settings
@UseInterceptors(
  FileInterceptor('file', {
    storage: diskStorage({
      destination: './uploads',  // Web-accessible directory
      filename: (req, file, cb) => {
        // Use original filename directly (vulnerable)
        cb(null, file.originalname);
      },
    }),
    limits: {
      fileSize: 1024 * 1024 * 1000,  // 1GB limit (DoS vulnerable)
    },
    // No file type filtering (vulnerable)
  }),
)
```

## Logging Configuration

### Application Logging
```typescript
// Custom logger configuration
const logger = new Logger('WeakWebsiteApp');

// Intentionally verbose logging (exposes sensitive data)
logger.log(`User logged in: ${email}:${password}`);  // Logs credentials
logger.log(`JWT token generated: ${token}`);  // Logs tokens
logger.log(`File uploaded: ${filename} by ${userId}`);  // Logs file operations
logger.log(`SQL query executed: ${query}`);  // Logs SQL queries
```

### Docker Logging
```yaml
# docker-compose.yml logging configuration
services:
  server:
    logging:
      driver: "json-file"
      options:
        max-size: "100m"
        max-file: "3"
    # Map logs to host for analysis
    volumes:
      - ./logs:/usr/src/app/logs
```

## Performance Configuration

### Database Performance Settings
```sql
-- MySQL configuration for educational use
SET GLOBAL general_log = 'ON';
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 0;  -- Log all queries
SET GLOBAL log_queries_not_using_indexes = 'ON';

-- Connection settings
SET GLOBAL max_connections = 200;
SET GLOBAL connect_timeout = 60;
SET GLOBAL wait_timeout = 600;
```

### Node.js Performance
```typescript
// Server performance settings
process.env.NODE_ENV = 'development';  // Development optimizations disabled
process.env.UV_THREADPOOL_SIZE = '4';  // Limited thread pool

// Memory settings (intentionally limited for educational constraints)
const maxMemory = process.env.NODE_MAX_OLD_SPACE_SIZE || '512';
```

## Monitoring Configuration

### Health Check Endpoints
```typescript
// health.controller.ts
@Controller('health')
export class HealthController {
  @Get()
  health() {
    return {
      status: 'ok',
      timestamp: new Date().toISOString(),
      uptime: process.uptime(),
      environment: process.env.NODE_ENV,
      version: process.env.npm_package_version,
      // Intentionally expose system information
      memory: process.memoryUsage(),
      pid: process.pid,
      platform: process.platform,
      nodeVersion: process.version
    };
  }
  
  @Get('database')
  async databaseHealth() {
    // Expose database connection details
    return {
      connected: true,
      host: process.env.DB_HOST,
      database: process.env.DB_DATABASE,
      // Intentionally expose credentials for educational demonstration
      user: process.env.DB_USER,
      password: process.env.DB_PASSWORD  // Never do this in real applications!
    };
  }
}
```

## Configuration Management Scripts

### Environment Setup Script
```bash
#!/bin/bash
# setup-environment.sh

echo "Setting up Weak Website environment..."

# Create environment files
cat > .env << EOF
# Database Configuration
DB_HOST=db
DB_PORT=3306
DB_USER=user
DB_PASSWORD=password
DB_DATABASE=hermes-weak-website-db

# Server Configuration
SERVER_PORT=8080
JWT_SECRET=hardcoded-secret
CLIENT_URL=http://localhost:8081

# Client Configuration
CLIENT_PORT=8081
SERVER_URL=http://localhost:8080

# Feature Flags
SWAGGER_ENABLED=true
DEBUG_MODE=true
VULNERABLE_MODE=true
EOF

# Create directories
mkdir -p logs
mkdir -p uploads
mkdir -p backups

# Set permissions
chmod 755 logs uploads backups
chmod 600 .env

echo "Environment setup complete!"
echo "Edit .env file to customize configuration."
```

### Configuration Validation Script
```bash
#!/bin/bash
# validate-config.sh

echo "Validating Weak Website configuration..."

# Check required environment variables
required_vars=(
    "DB_HOST"
    "DB_PORT" 
    "DB_USER"
    "DB_PASSWORD"
    "DB_DATABASE"
    "SERVER_PORT"
    "CLIENT_PORT"
    "JWT_SECRET"
)

missing_vars=()

for var in "${required_vars[@]}"; do
    if [[ -z "${!var}" ]]; then
        missing_vars+=("$var")
    fi
done

if [[ ${#missing_vars[@]} -gt 0 ]]; then
    echo "❌ Missing required environment variables:"
    printf '   %s\n' "${missing_vars[@]}"
    exit 1
else
    echo "✅ All required environment variables are set"
fi

# Check port availability
check_port() {
    local port=$1
    local service=$2
    
    if netstat -tuln | grep -q ":$port "; then
        echo "⚠️  Port $port ($service) is already in use"
        return 1
    else
        echo "✅ Port $port ($service) is available"
        return 0
    fi
}

check_port "${SERVER_PORT:-8080}" "Server"
check_port "${CLIENT_PORT:-8081}" "Client"
check_port "3306" "Database"

echo "Configuration validation complete!"
```

---

**Next Steps**:
- Use [[Installation|Installation]] guide for step-by-step setup
- Review [[Quick Start Guide|Quick-Start-Guide]] for immediate deployment
- Check [[Troubleshooting|Troubleshooting]] for common configuration issues

**Related Topics**:
- [[Technical Architecture|Technical-Architecture]] - System design overview
- [[User Guide|User-Guide]] - Application functionality
- [[Testing Methodology|Testing-Methodology]] - Security testing approach