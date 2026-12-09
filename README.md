# Nitro Docker (2026 !)
Nitro docker is a quick-to-setup docker dev environment. It can be run on Windows, Linux or OSX just with a few commands

# Installation
- Install ``just`` from here: https://github.com/casey/just#installation
- Install docker desktop (and for windows, enable WSL support) from here: https://www.docker.com/get-started/
- Clone this repository
- Execute the following commands inside cloned repository
- `just install`
- `just start-all`
- Wait 5/10 minutes (it's important)
- Once nitro accessible on [http://192.168.0.13:1080?sso=123](http://192.168.0.13:1080?sso=123)
- You can extract all assets easily with the command `just extract-nitro-assets`

‼️ If you have have the 20% error, look at the console, maybe it miss the "ExternalText". Just extract assets: previous command ⬆️

## More commands
- `just restart-arcturus`: restart arcturus emulator
- `just restart-nitro`: restart nitro dev server (Craco in nitro-react)
- `just watch-arcturus`: watch the emulator output
- `just watch-nitro`: watch the nitro dev server output
- `just --list`: display all usefull commands <3

## More informations
### Mysql
Mysql server use these credentials:
```
      - MYSQL_ROOT_PASSWORD=arcturus_root_pw
      - MYSQL_USER=arcturus_user
      - MYSQL_PASSWORD=arcturus_pw
      - MYSQL_DATABASE=arcturus
```
The first database come from mysql/dumps, it's the base Arcturus database for 3.0.X with just a default SSO ticket (123).

### Arcturus
- Arcturus is stored in emulator/arcturus, it's just a submodule from krews.git. Each time you run the nitro-arcturus image, each time the emulator is recompiled. You can recompile manualy with the command `just recompile-arcturus`.
- The NitroWebSocket plugin is already added
- All the configuration can be found in `emulator/config.ini`

### Nitro
- Nitro is the folder for nitro dev server, assets, swf, converters...
- The nitro-image contains 3 server: assets server (for all *.nitro files), swf server from morningstar (who contain all current useful SWF) and nitro-dev server on nitro-react.
- All extracted assets come from nitro-swf and will be extracted in nitro-assets (the nitro converter use the swf server)
- All the configurations for nitro-react are in `nitro/configuration`. If you make some change, just make `just restart-nitro`

## Server Configuration (External Deployment)

### Changing Server IP Address
If you're deploying to an external server (not localhost), you need to update the IP address in the following files:

**Files that need your server's IP address (e.g., `192.168.0.13` or `yourdomain.com`):**
1. `nitro/configuration/nitro-react/public/renderer-config.json`
   - Update: `socket.url`, `asset.url`, `image.library.url`, `hof.furni.url`
   - Example: `"socket.url": "ws://192.168.0.13:2096"`
   
2. `nitro/configuration/nitro-converter/configuration.json`
   - Update all URLs containing the IP address
   - Example: `"flash.client.url": "http://192.168.0.13:8081/gordon/PRODUCTION/"`

**Files that should keep `0.0.0.0` (server binding):**
- `emulator/config.ini` - Keep `game.host=0.0.0.0` and `rcon.host=0.0.0.0`
  - This tells the server to listen on all network interfaces

### Port Configuration
Current ports are configured as follows:
- **Port 3004**: Game server (Arcturus emulator)
- **Port 3001**: RCON server
- **Port 2096**: WebSocket connection
- **Port 8083**: Assets HTTP server
- **Port 8081**: SWF HTTP server
- **Port 1080**: Nitro React dev server (mapped to internal 5154)

To change ports, update:
1. `docker-compose.yaml` - Port mappings (e.g., `3004:3004`, `8083:8083`)
2. `emulator/config.ini` - `game.port` value
3. `nitro/supervisor/supervisord.conf` - HTTP server `-p` flags
4. `nitro/configuration/nitro-react/public/renderer-config.json` - URLs with port numbers
5. `nitro/configuration/nitro-converter/configuration.json` - URLs with port numbers

After making changes, restart the services: `just restart-all` or rebuild containers.

## Deployment (xand-nitro)

This section describes how to deploy the Nitro Docker environment on a dedicated server (e.g. `192.168.0.13`).

### Prerequisites
- A Linux server with Docker and Docker Compose installed.
- The repository cloned onto the server.
- Git submodules initialized: `git submodule update --init --recursive`.

### Step 1: Update IP addresses in configuration files
The default configuration points to `192.168.0.13`. If your server has a different IP or domain, update these files:

**Browser-facing URLs (must use the server's real IP/domain):**
- `nitro/configuration/nitro-react/public/renderer-config.json`
  - Update: `socket.url`, `asset.url`, `image.library.url`, `hof.furni.url`
  - Example: `"socket.url": "ws://YOUR-SERVER-IP:2096"`

**Internal converter URLs (keep as `127.0.0.1`):**
- `nitro/configuration/nitro-converter/configuration.json`
  - These run inside the nitro container and fetch from the SWF server in the same container. Using `127.0.0.1` avoids hairpin NAT issues on hosts with restrictive FORWARD policies (e.g., ufw DROP).

**Server binding (keep as `0.0.0.0`):**
- `emulator/config.ini` - Keep `game.host=0.0.0.0` and `rcon.host=0.0.0.0` to listen on all interfaces.

### Step 2: Configure firewall
Open the following ports:
- **3004**: Game server (Arcturus emulator)
- **3001**: RCON server
- **2096**: WebSocket connection
- **8083**: Assets HTTP server
- **8081**: SWF HTTP server
- **1080**: Nitro React dev server

Example with ufw:
```bash
ufw allow 3004/tcp
ufw allow 3001/tcp
ufw allow 2096/tcp
ufw allow 8083/tcp
ufw allow 8081/tcp
ufw allow 1080/tcp
```

### Step 3: Build and start services
```bash
just install        # Initialize git submodules
just start-all      # Start MySQL, Arcturus emulator, and Nitro
```

Wait 5-10 minutes for the first build (Arcturus compiles from source, Nitro installs dependencies).

### Step 4: Extract assets
After the services are running, extract the game assets:
```bash
just extract-nitro-assets
```

This converts SWF files to Nitro format and populates `nitro/nitro-assets`.

### Step 5: Access the hotel
Open your browser and navigate to:
```
http://YOUR-SERVER-IP:1080?sso=123
```

The `?sso=123` parameter is a default SSO ticket for development access.

### Troubleshooting

**"20% error" or missing ExternalText:**
The assets haven't been extracted yet. Run `just extract-nitro-assets`.

**Asset extraction hangs:**
Check that `nitro/configuration/nitro-converter/configuration.json` uses `127.0.0.1` (not the server IP) for source URLs. This avoids hairpin NAT issues.

**Services won't start:**
Check Docker logs: `docker-compose logs [arcturus|nitro|mysql]`

**Restart after config changes:**
```bash
just restart-arcturus   # After changing emulator/config.ini
just restart-nitro      # After changing nitro/configuration/*
```

### MySQL credentials (for reference)
```
MYSQL_ROOT_PASSWORD=arcturus_root_pw
MYSQL_USER=arcturus_user
MYSQL_PASSWORD=arcturus_pw
MYSQL_DATABASE=arcturus
```

Access MySQL console: `just mysql`

### Have fun <3
