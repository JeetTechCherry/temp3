# YESBM-APP4 Deployment Configuration

This document describes the deployment configuration for YESBM-APP4 application suite.

## Application Overview

**Application Name:** YESBM-APP4  
**Version:** 1.0.0  
**Service Name:** YESBM-APP4  
**Install Date:** 2026-01-13 10:04:29

## Sub-Applications

### 1. .NET API (YESBM-API)
- **App ID:** 50001
- **Port:** 25288
- **Command:** `Dotnet YES-BM.dll --urls="http://localhost:25288"`
- **HTTP URL:** http://localhost:25288
- **Directory:** `D:\Govind\yes_bm_install_testing\installer test\YESBM-APP4\YESBM-API`
- **Nginx:** No
- **IIS:** No
- **Environment Variables:**
  - `PORT=25288`
  - `SERVER_URL=`
  - `DOTNETSERVER_URL=`

### 2. Node.js Application (YESBM-INV)
- **App ID:** 50002
- **Port:** 25289
- **Command:** `Node --max-old-space-size=4096 Index.js`
- **HTTP URL:** http://localhost:25289
- **Public URL:** http://localhost:25289/yesbmnode
- **Directory:** `D:\Govind\yes_bm_install_testing\installer test\YESBM-APP4\YESBM-INV`
- **Nginx:** Yes (reverse proxy enabled)
- **IIS:** No
- **Environment Variables:**
  - `PORT=25289`
  - `SERVER_URL=http://localhost:25289/yesbmnode`
  - `DOTNETSERVER_URL=http://localhost:25288`

### 3. Data Sync Application (YESBM-DATA-SYNC)
- **App ID:** 50006
- **Port:** 25289 (shares port with Node.js app)
- **Command:** `DataSynConsoleApp.exe`
- **HTTP URL:** http://localhost:25289
- **Directory:** `D:\Govind\yes_bm_install_testing\installer test\YESBM-APP4\YESBM-DATA-SYNC`
- **Nginx:** Yes (reverse proxy enabled)
- **IIS:** No
- **Environment Variables:**
  - `PORT=25289`
  - `SERVER_URL=http://localhost:25289/yesbmnode`
  - `DOTNETSERVER_URL=http://localhost:25288`

## Port Configuration

| Port  | Application       | Nginx | Notes                                |
|-------|-------------------|-------|--------------------------------------|
| 25288 | .NET API          | No    | Direct access                        |
| 25289 | Node.js + DataSync| Yes   | Both apps share port via Nginx proxy |

## Architecture

```
                                    ┌─────────────────┐
                                    │   Nginx (80)    │
                                    └────────┬────────┘
                                             │
                    ┌────────────────────────┼────────────────────────┐
                    │                        │                        │
                    ▼                        ▼                        ▼
            ┌───────────────┐       ┌──────────────┐       ┌─────────────────┐
            │  Static Site  │       │  /yesbmnode  │       │      /api       │
            │  (Next.js)    │       │  (Node:25289)│       │  (Dotnet:25288) │
            └───────────────┘       └──────┬───────┘       └─────────────────┘
                                           │
                                           │ Communicates with
                                           │
                                           ▼
                                  ┌─────────────────┐
                                  │  Data Sync App  │
                                  │    (25289)      │
                                  └─────────────────┘
```

## Configuration Files

### app-config.json
Contains the complete application configuration including all sub-applications, ports, commands, and environment variables.

### nginx.conf
Nginx reverse proxy configuration that:
- Serves static Next.js site at root
- Proxies `/api/` requests to .NET API on port 25288
- Proxies `/yesbmnode/` requests to Node.js app on port 25289
- Includes health check endpoint at `/health`
- Optimized for handling large payloads and long-running operations

## Deployment Notes

1. **Port Sharing:** The Node.js application and Data Sync application both use port 25289. This is managed through Nginx reverse proxy routing.

2. **Inter-Service Communication:** The Node.js and Data Sync applications communicate with the .NET API via the `DOTNETSERVER_URL` environment variable.

3. **Memory Configuration:** The Node.js application is configured with `--max-old-space-size=4096` (4GB) for handling large data operations.

4. **Static Site:** The static Next.js export is served directly by Nginx with optimized caching for static assets.

5. **Firewall:** No inbound firewall rules are configured by default. Adjust based on security requirements.

## Starting the Applications

Each application should be started in the following order:

1. **Start .NET API first** (as other apps depend on it):
   ```bash
   cd "D:\Govind\yes_bm_install_testing\installer test\YESBM-APP4\YESBM-API"
   dotnet YES-BM.dll --urls="http://localhost:25288"
   ```

2. **Start Node.js Application**:
   ```bash
   cd "D:\Govind\yes_bm_install_testing\installer test\YESBM-APP4\YESBM-INV"
   set PORT=25289
   set SERVER_URL=http://localhost:25289/yesbmnode
   set DOTNETSERVER_URL=http://localhost:25288
   node --max-old-space-size=4096 Index.js
   ```

3. **Start Data Sync Application**:
   ```bash
   cd "D:\Govind\yes_bm_install_testing\installer test\YESBM-APP4\YESBM-DATA-SYNC"
   set PORT=25289
   set SERVER_URL=http://localhost:25289/yesbmnode
   set DOTNETSERVER_URL=http://localhost:25288
   DataSynConsoleApp.exe
   ```

4. **Configure and start Nginx** with the provided nginx.conf

## Health Monitoring

- **.NET API Health:** http://localhost:25288/health (if implemented)
- **Node.js App Health:** http://localhost:25289/health (if implemented)
- **Nginx Health:** http://localhost/health

## Troubleshooting

1. **Port conflicts:** Ensure no other applications are using ports 25288 or 25289
2. **Service dependencies:** Verify .NET API is running before starting Node.js and Data Sync apps
3. **Environment variables:** Ensure all environment variables are properly set before starting applications
4. **Nginx logs:** Check `/var/log/nginx/yesbm-app4-*.log` for proxy errors
