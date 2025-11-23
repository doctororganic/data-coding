# Installation & Configuration Commands

Here are the latest installation and configuration commands for Docker CLI server, Dokploy CLI, MCP, Coolify CLI, and Coolify MCP:

## 1. Docker CLI Server

### Installation (Ubuntu/Debian - Latest Stable)

```bash
# Update package index
sudo apt update

# Install prerequisites
sudo apt install ca-certificates curl gnupg lsb-release

# Add Docker's official GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Set up repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine, CLI, and plugins
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Verify installation
docker version
docker run hello-world
```

### Alternative: Convenience Script
```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

### Configuration & Permissions

```bash
# Add user to docker group (avoid sudo for docker commands)
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker

# Fix permissions if needed
sudo chown $USER:$USER /home/$USER/.docker -R
sudo chmod g+rwx $HOME/.docker -R

# Main configuration file
sudo nano /etc/docker/daemon.json

# User-specific config
nano ~/.docker/config.json
```

---

## 2. Dokploy CLI

### Installation (Latest Version)
```bash
npm install -g @dokploy/cli

# Verify installation
dokploy --version
```

### Configuration & Authentication

```bash
# Authenticate with your Dokploy server
dokploy authenticate

# Or set up for remote server
dokply verify

# Create a new project
dokploy project:create

# List projects
dokploy project:list
```

**Note**: Dokploy server itself is installed via:
```bash
curl -sSL https://dokploy.com/install.sh | sh
```

---

## 3. MCP CLI (Model Context Protocol)

### Installation
```bash
# Install MCP CLI with basic features
pip install "mcp-cli[cli]"

# Or with development tools
pip install "mcp-cli[cli,dev]"
```

### Basic Usage
```bash
# The MCP CLI allows you to interact with MCP servers
mcp-cli --help
```

---

## 4. Coolify CLI

### Installation (Latest Version)
```bash
# Recommended: Install script
curl -fsSL https://raw.githubusercontent.com/coollabsio/coolify-cli/main/scripts/install.sh | bash

# Alternative: Using go install
go install github.com/coollabsio/coolify-cli/coolify@latest

# Verify installation
coolify --version
```

### Configuration

```bash
# Get API token from Coolify dashboard: /security/api-tokens

# For Coolify Cloud
coolify context set-token cloud <YOUR_TOKEN>

# For self-hosted instance
coolify context add -d <context_name> <url> <token>

# Set default context
coolify context use <context_name>

# List servers
coolify server list
```

---

## 5. Coolify MCP Server

### Installation & Setup (Recommended Implementation)

Choose one of the following implementations:

#### **Option A: @felixallistar/coolify-mcp** (Most Comprehensive)
```bash
# Install globally for CLI usage
npm install -g @felixallistar/coolify-mcp

# Or use directly with npx (no installation needed)
npx -y @felixallistar/coolify-mcp --help
```

#### **Option B: coolifymcp**
```bash
# Install globally
npm install -g coolifymcp

# Or use with npx
npx coolifymcp
```

### Configuration for AI IDEs

#### **For Cursor IDE:**
Create `~/.cursor/mcp.json` or `<project>/.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "coolify-mcp": {
      "command": "npx",
      "args": ["-y", "@felixallistar/coolify-mcp", "--server"],
      "env": {
        "COOLIFY_API_URL": "https://your-coolify-instance.com",
        "COOLIFY_API_TOKEN": "your-coolify-api-token"
      }
    }
  }
}
```

#### **For VS Code:**
Create `<project>/.vscode/mcp.json`:
```json
{
  "servers": {
    "coolify-mcp": {
      "command": "npx",
      "args": ["-y", "@felixallistar/coolify-mcp", "--server"],
      "env": {
        "COOLIFY_API_URL": "https://your-coolify-instance.com",
        "COOLIFY_API_TOKEN": "your-coolify-api-token"
      },
      "type": "stdio"
    }
  }
}
```

#### **For Claude Desktop (macOS):**
Edit `~/Library/Application Support/Claude/claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "coolify-mcp": {
      "command": "npx",
      "args": ["-y", "@felixallistar/coolify-mcp", "--server"],
      "env": {
        "COOLIFY_API_URL": "https://your-coolify-instance.com",
        "COOLIFY_API_TOKEN": "your-coolify-api-token"
      }
    }
  }
}
```

### Get Coolify API Token
1. Log into your Coolify dashboard
2. Navigate to **Keys & Tokens** → **API tokens**
3. Click **Create a new token**
4. Grant **read, write, and deploy** permissions
5. Copy the token immediately (you won't see it again)

### CLI Usage Examples
```bash
# List applications
coolify-mcp apps list

# Create a new service
coolify-mcp services create --name "my-blog" --type "wordpress-with-mysql" --project "project-id"

# Deploy application
coolify-mcp apps deploy app-id

# Check system health
coolify-mcp system health

# List projects
coolify-mcp projects list
```

---

## Summary of All Commands

| Tool | Install Command | Verify Command | Config Location |
|------|----------------|----------------|-----------------|
| **Docker CLI** | `sudo apt install docker-ce docker-ce-cli` | `docker version` | `/etc/docker/daemon.json` |
| **Dokploy CLI** | `npm install -g @dokploy/cli` | `dokploy --version` | `~/.dokploy/config` |
| **MCP CLI** | `pip install "mcp-cli[cli]"` | `mcp-cli --help` | `~/.mcp-cli/config` |
| **Coolify CLI** | `curl -fsSL ... | bash` | `coolify --version` | `~/.config/coolify/config.json` |
| **Coolify MCP** | `npm install -g @felixallistar/coolify-mcp` | `coolify-mcp --help` | IDE-specific `mcp.json` |

All these tools are confirmed working as of late 2024-2025 and are actively maintained.

.........................................................
All configurations work with: Claude Desktop, Cursor IDE, VS Code, Windsurf, Zed, and other MCP-compatible tools.[1][3][7][5]

..............................................................................

 Docker MCP Server

**GitHub Repository**: [https://github.com/0xshariq/docker-mcp-server](https://github.com/0xshariq/docker-mcp-server)[7]

**Prerequisites**:
```bash
# Node.js 18+, Docker installed
node --version
docker --version
```

**Installation (Global)**:
```bash
# Install with npm
npm install -g @0xshariq/docker-mcp-server

# Or with pnpm (faster)
pnpm add -g @0xshariq/docker-mcp-server

# Verify installation
docker-mcp-server --version
dlist  # List all 25 available commands
```

**Universal Startup Script**:
```bash
# Clone repository first
cd docker-mcp-server

# Automatic environment setup
./start-mcp.sh

# See all options
./start-mcp.sh --help
```

....................................................
**CLI Aliases (25 commands available)**:

Basic Operations (8):
```bash
dimages      # List Docker images
dps          # List running containers
dpsa         # List all containers
dpull        # Pull images
drun         # Run containers
dlogs        # View logs
dexec        # Execute in containers
dbuild       # Build images
```

Advanced Operations (14):
```bash
dcompose     # Docker Compose operations
dup          # Compose up
ddown        # Compose down
dnetwork     # Network management
dvolume      # Volume management
dinspect     # Inspect resources
dprune       # System cleanup
dlogin       # Registry login
dlogout      # Registry logout
dpublish     # Publish images
dbridge      # Network bridge
ddev         # Development mode
dclean       # Clean environment
dstop        # Stop containers
dreset       # Reset system
```

**Docker Compose Deployment**:
```yaml
version: '3.8'
services:
  docker-mcp:
    build: .
    container_name: docker-mcp-server
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    restart: unless-stopped
```

***

## Summary Comparison

| MCP Server | Best For | Installation Method | Docker Support | Latest Version |
|------------|----------|-------------------|----------------|----------------|
| **Coolify Enhanced** | Complete Coolify automation, 50+ tools | NPM/Git | ✅ Yes | Enhanced (2025) |
| **Portainer** | Container management UI automation | Binary/Source | ⚠️ As client | v0.6.0 |
| **Dokploy** | Infrastructure deployment, 43 tools | NPX/Git | ✅ Yes | Official repo |
| **Docker** | Direct Docker operations, 25 CLI aliases | NPM global | ✅ Socket access | Latest |

.........................................................................................................................................

*Installation via NPX (Recommended)**:
```bash
# No installation needed - runs directly
npx -y @ahdev/dokploy-mcp

# Or with Bun (faster)
bunx -y @ahdev/dokploy-mcp

# Or with Deno
deno run --allow-env --allow-net npm:@ahdev/dokploy-mcp
```

**Installation from Source**:
```bash
# Clone official repository
git clone https://github.com/Dokploy/mcp.git
cd mcp
npm install
npm run build
```

**Get Dokploy API Token**:
1. Login to your Dokploy dashboard
2. Go to Settings → API Tokens
3. Create new API token

**Configuration for Cursor IDE**:
```json
{
  "mcpServers": {
    "dokploy-mcp": {
      "command": "npx",
      "args": ["-y", "@ahdev/dokploy-mcp"],
      "env": {
        "DOKPLOY_URL": "https://your-dokploy-server.com/api",
        "DOKPLOY_API_KEY": "your-dokploy-api-token"
      }
    }
  }
}
```
```

**Docker Deployment (Stdio Mode)**:
```bash
# Build Docker image
git clone https://github.com/Dokploy/mcp.git
cd mcp
docker build -t dokploy-mcp .

# Run container
docker run -it --rm \
  -e DOKPLOY_URL=https://your-dokploy-server.com/api \
  -e DOKPLOY_API_KEY=your_token_here \
  dokploy-mcp
```

**Docker Deployment (HTTP Mode)**:
```bash
# Run HTTP server
docker run -it --rm \
  -p 3000:3000 \
  -e MCP_TRANSPORT=http \
  -e DOKPLOY_URL=https://your-dokploy-server.com/api \
  -e DOKPLOY_API_KEY=your_token_here \
  dokploy-mcp
```

**Docker Compose**:
```yaml
version: '3.8'
services:
  dokploy-mcp-http:
    build: .
    container_name: dokploy-mcp-server
    ports:
      - "3000:3000"
    environment:
      - MCP_TRANSPORT=http
      - DOKPLOY_URL=https://your-dokploy-server.com/api
      - DOKPLOY_API_KEY=your_token_here
    restart: unless-stopped
```

**Windows Configuration**:
```json
{
  "mcpServers": {
    "dokploy-mcp": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@ahdev/dokploy-mcp"],
      "env": {
        "DOKPLOY_URL": "https://your-dokploy-server.com/api",
        "DOKPLOY_API_KEY": "your-dokploy-api-token"
      }
    }
  }
}

.......................................................................................................................
vip 
commands recognition to use

Let me search for comprehensive CLI command lists for each tool:
Based on my research, here are complete CLI command references for all requested tools, organized for AI recognition and usage:

---

# 1. Docker CLI Commands (Latest)

## Installation & Setup
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install ca-certificates curl gnupg lsb-release
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Alternative script
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Permissions
sudo usermod -aG docker $USER
newgrp docker
```

## Core Commands
| Command | Description |
|---------|-------------|
| `docker version` | Show Docker version info |
| `docker info` | Display system-wide information |
| `docker help` | Show help |
| `docker <command> --help` | Help for specific command |

## Image Commands
```bash
docker build [OPTIONS] PATH          # Build image from Dockerfile
docker build -t <name:tag> .         # Build with tag
docker images                        # List images
docker image ls                      # List images
docker pull <image>                  # Pull image from registry
docker push <image>                  # Push image to registry
docker rmi <image>                   # Remove image
docker image prune                   # Remove unused images
docker tag <source> <target>         # Tag image
docker inspect <image>               # Show image details
docker history <image>               # Show image history
docker save -o <file.tar> <image>    # Save image to tar
docker load -i <file.tar>            # Load image from tar
```

## Container Commands
```bash
docker run [OPTIONS] IMAGE [COMMAND] # Run container
docker run -d --name <name> -p 80:80 <image>  # Run detached
docker ps                            # List running containers
docker ps -a                         # List all containers
docker stop <container>              # Stop container
docker start <container>             # Start container
docker restart <container>           # Restart container
docker kill <container>              # Kill container
docker rm <container>                # Remove container
docker exec -it <container> bash     # Execute command in container
docker logs <container>              # View logs
docker inspect <container>           # Show container details
docker cp <src> <container>:<dest>   # Copy files
docker commit <container> <image>    # Create image from container
docker pause <container>             # Pause container
docker unpause <container>           # Unpause container
docker rename <old> <new>            # Rename container
docker attach <container>            # Attach to container
docker wait <container>              # Wait for container to stop
docker export -o <file.tar> <container>  # Export container
docker stats                         # Show resource usage
docker top <container>               # Show running processes
```

## Network Commands
```bash
docker network ls                    # List networks
docker network create <name>         # Create network
docker network rm <network>          # Remove network
docker network inspect <network>     # Inspect network
docker network connect <network> <container>  # Connect container
docker network disconnect <network> <container>  # Disconnect container
```

## Volume Commands
```bash
docker volume ls                     # List volumes
docker volume create <name>          # Create volume
docker volume rm <volume>            # Remove volume
docker volume inspect <volume>       # Inspect volume
docker volume prune                  # Remove unused volumes
```

## Compose Commands
```bash
docker-compose up                    # Start services
docker-compose up -d                 # Start services detached
docker-compose down                  # Stop services
docker-compose ps                    # List services
docker-compose logs                  # View logs
docker-compose build                 # Build services
docker-compose exec <service> <cmd>  # Execute command
docker-compose config                # Validate config
docker-compose pull                  # Pull images
docker-compose restart               # Restart services
docker-compose stop                  # Stop services
docker-compose start                 # Start services
docker-compose rm                    # Remove containers
```

## System Commands
```bash
docker system df                     # Disk usage
docker system prune                  # Clean unused data
docker system prune -a               # Clean all unused data
docker system events                 # System events
docker system info                   # System info
```

---

# 2. Dokploy CLI Commands

## Installation
```bash
npm install -g @dokploy/cli
dokploy --version
```

## Authentication
```bash
dokploy authenticate                   # Authenticate with token
dokploy verify                        # Verify authentication
```

## Project Management
```bash
dokploy project:create                 # Create new project
dokploy project:info [project-id]      # Get project info
dokploy project:list                   # List all projects
```

## Application Management
```bash
dokploy app:create                     # Create application
dokploy app:delete <app-id>            # Delete application
dokploy app:deploy <app-id>            # Deploy application
dokploy app:stop <app-id>              # Stop application
dokploy app:start <app-id>             # Start application
dokploy app:restart <app-id>           # Restart application
dokploy app:list                       # List applications
dokploy app:logs <app-id>              # Get application logs
```

## Environment Management
```bash
dokploy env pull <file>                # Pull env vars to file
dokploy env push <file>                # Push env vars from file
```

## Database Management
### PostgreSQL
```bash
dokploy database:postgres:create       # Create PostgreSQL DB
dokploy database:postgres:delete <id>  # Delete PostgreSQL DB
dokploy database:postgres:deploy <id>  # Deploy PostgreSQL DB
dokploy database:postgres:stop <id>    # Stop PostgreSQL DB
```

### MySQL
```bash
dokploy database:mysql:create          # Create MySQL DB
dokploy database:mysql:delete <id>     # Delete MySQL DB
dokploy database:mysql:deploy <id>     # Deploy MySQL DB
dokploy database:mysql:stop <id>       # Stop MySQL DB
```

### MariaDB
```bash
dokploy database:mariadb:create        # Create MariaDB
dokploy database:mariadb:delete <id>   # Delete MariaDB
dokploy database:mariadb:deploy <id>   # Deploy MariaDB
dokploy database:mariadb:stop <id>     # Stop MariaDB
```

### MongoDB
```bash
dokploy database:mongo:create          # Create MongoDB
dokploy database:mongo:delete <id>     # Delete MongoDB
dokploy database:mongo:deploy <id>     # Deploy MongoDB
dokploy database:mongo:stop <id>       # Stop MongoDB
```

### Redis
```bash
dokploy database:redis:create          # Create Redis
dokploy database:redis:delete <id>     # Delete Redis
dokploy database:redis:deploy <id>     # Deploy Redis
dokploy database:redis:stop <id>       # Stop Redis
```

## Compose Management
```bash
dokploy compose:create                 # Create compose project
dokploy compose:deploy <id>            # Deploy compose
dokploy compose:stop <id>              # Stop compose
```

## General Options
```bash
dokploy --help                        # Show help
dokploy <command> --help              # Command-specific help
dokploy --version                     # Show version
```

---

# 3. MCP CLI Commands

## Installation
```bash
pip install "mcp[cli]"
# or
uv add "mcp[cli]"
```

## Core Commands
```bash
mcp version                           # Show MCP version
mcp --help                            # Show all commands
```

## Run Commands
```bash
mcp run server.py                     # Run MCP server (module approach)
mcp run server.py:app                 # Run MCP server (import approach)
mcp run --transport stdio server.py   # Specify transport
```

## Development Commands
```bash
mcp dev server.py                     # Run with MCP Inspector
mcp install server.py                 # Install for Claude Desktop
mcp install --name "My MCP" server.py # Install with custom name
mcp inspect server.py                 # Generate JSON report
```

## Inspector Commands
```bash
mcp tools list {} --server sqlite     # List tools
mcp tools call {} --server sqlite     # Call tools
mcp resources list {} --server sqlite # List resources
mcp prompts list {} --server sqlite   # List prompts
mcp ping {} --server sqlite           # Ping server
```

## Environment Variables
```bash
export MCP_TOKEN="<token>"
export MCP_ENDPOINT="https://your-mcp-server.com"
```

---

# 4. Coolify CLI Commands

## Installation
```bash
# Install script
curl -fsSL https://raw.githubusercontent.com/coollabsio/coolify-cli/main/scripts/install.sh | bash

# Go install
go install github.com/coollabsio/coolify-cli/coolify@latest

# Verify
coolify --version
```

## Context Management
```bash
coolify context set-token cloud <token>    # Set Cloud token
coolify context add <name> <url> <token>   # Add context
coolify context use <name>                 # Use context
coolify context list                       # List contexts
```

## Server Commands
```bash
coolify server list                        # List all servers
coolify server get <uuid>                  # Get server details
coolify server get <uuid> --resources      # Get server resources
coolify server add <name> <ip> <key_uuid>  # Add server
  -p, --port <port>                        # SSH port (default: 22)
  -u, --user <user>                        # SSH user (default: root)
  --validate                               # Validate after adding
coolify server remove <uuid>               # Remove server
coolify server validate <uuid>             # Validate server
coolify server domains <uuid>              # Get server domains
```

## Project Commands
```bash
coolify projects list                      # List projects
coolify projects get <uuid>                # Get project environments
```

## Resource Commands
```bash
coolify resources list                     # List all resources
```

## Service Commands
```bash
coolify service list                       # List services
coolify service get <uuid>                 # Get service details
coolify service start <uuid>               # Start service
coolify service stop <uuid>                # Stop service
coolify service restart <uuid>             # Restart service
coolify service delete <uuid>              # Delete service

# Service Environment Variables
coolify service env list <service_uuid>
coolify service env get <service_uuid> <env_key>
coolify service env create <service_uuid>  # Create env var
coolify service env update <service_uuid> <env_uuid>
coolify service env delete <service_uuid> <env_uuid>
coolify service env sync <service_uuid> --file <path>
  --build-time                             # Make vars build-time available
  --preview                                # Make vars preview available
  --is-literal                             # Treat values as literal
```

## Deployment Commands
```bash
coolify deploy uuid <uuid>                 # Deploy by UUID
  -f, --force                             # Force deployment
coolify deploy name <name>                 # Deploy by name
coolify deploy batch <name1,name2>         # Deploy multiple
coolify deploy list                        # List deployments
coolify deploy get <uuid>                  # Get deployment details
coolify deploy cancel <uuid>               # Cancel deployment
  -f, --force                             # Skip confirmation
```

## Team Commands
```bash
coolify team list                          # List teams
coolify team get <team_id>                 # Get team details
coolify team current                       # Get current team
coolify team members list [team_id]        # List team members
```

## Private Key Commands
```bash
coolify private-key list                   # List private keys
coolify private-key add <name> <key>       # Add private key
  # Use @filename to read: coolify private-key add mykey @~/.ssh/id_rsa
coolify private-key remove <uuid>          # Remove private key
```

## Output Formats
```bash
coolify server list --format=json          # JSON output
coolify server list --format=pretty        # Pretty JSON
# Default: table format
```

---

# 5. Coolify MCP Commands

## Installation Options
```bash
# Option 1: @felixallistar/coolify-mcp (Recommended)
npm install -g @felixallistar/coolify-mcp
npx -y @felixallistar/coolify-mcp --help

# Option 2: coolify-mcp-server
npm install -g coolify-mcp-server
npx coolify-mcp-server

# Option 3: Build from source
git clone <repo>
cd coolify-mcp-server
npm install
npm run build
```

## CLI Commands (when installed globally)
```bash
coolify-mcp --help                     # Show help
coolify-mcp apps list                  # List applications
coolify-mcp apps deploy <app-id>       # Deploy application
coolify-mcp apps start <app-id>        # Start application
coolify-mcp apps stop <app-id>         # Stop application
coolify-mcp apps restart <app-id>      # Restart application
coolify-mcp apps logs <app-id>         # Get logs
coolify-mcp apps create                # Create application

coolify-mcp services list              # List services
coolify-mcp services create --name <name> --type <type> --project <project-id>
coolify-mcp services start <service-id>
coolify-mcp services stop <service-id>
coolify-mcp services restart <service-id>

coolify-mcp databases list             # List databases
coolify-mcp databases create --type <type> --name <name>
coolify-mcp databases delete <db-id>

coolify-mcp projects list              # List projects
coolify-mcp projects create --name <name>
coolify-mcp projects get <project-id>

coolify-mcp servers list               # List servers
coolify-mcp servers validate <server-id>
coolify-mcp servers resources <server-id>

coolify-mcp deployments list           # List deployments
coolify-mcp deployments get <deployment-id>

coolify-mcp system health              # Health check
coolify-mcp system version             # Get version

coolify-mcp keys list                  # List private keys
coolify-mcp teams list                 # List teams
```

## MCP Server Tools (for AI integration)

### Application Management Tools
- `list_applications` - List all applications
- `get_application` - Get application details
- `create_application` - Create new application
- `start_application` - Start application
- `stop_application` - Stop application
- `restart_application` - Restart application
- `deploy_application` - Deploy application
- `get_application_logs` - Fetch logs
- `execute_command_application` - Execute command in container

### Service Management Tools
- `list_services` - List all services
- `create_service` - Create new service
- `start_service` - Start service
- `stop_service` - Stop service
- `restart_service` - Restart service
- `delete_service` - Delete service

### Database Management Tools
- `list_databases` - List all databases
- `create_database` - Create new database
- `get_database` - Get database details
- `update_database` - Update database
- `delete_database` - Delete database

### Project Management Tools
- `list_projects` - List all projects
- `create_project` - Create new project
- `get_project` - Get project details
- `update_project` - Update project
- `delete_project` - Delete project

### Server Management Tools
- `list_servers` - List all servers
- `create_server` - Create new server
- `validate_server` - Validate server
- `get_server_resources` - Get resource usage
- `get_server_domains` - Get domains

### Deployment Tools
- `list_deployments` - List deployments
- `get_deployment` - Get deployment details
- `cancel_deployment` - Cancel deployment

### System Tools
- `health_check` - Check API health
- `get_version` - Get Coolify version

### Team & Access Tools
- `list_teams` - List teams
- `get_team` - Get team details
- `get_current_team` - Get current team
- `list_private_keys` - List private keys
- `create_private_key` - Create private key

## Configuration for AI IDEs

### Cursor/Claude/VS Code MCP Configuration
```json
{
  "mcpServers": {
    "coolify-mcp": {
      "command": "npx",
      "args": ["-y", "@felixallistar/coolify-mcp", "--server"],
      "env": {
        "COOLIFY_API_URL": "https://your-coolify-instance.com",
        "COOLIFY_API_TOKEN": "your-coolify-api-token"
      }
    }
  }
}
```

### Alternative Implementations
Different packages may use slightly different env vars:
- `@felixallistar/coolify-mcp`: `COOLIFY_API_URL`, `COOLIFY_API_TOKEN`
- `coolify-mcp-server`: `COOLIFY_BASE_URL`, `COOLIFY_TOKEN`
- `@wrediam/coolify-mcp-server`: `COOLIFY_BASE_URL`, `COOLIFY_TOKEN`

---