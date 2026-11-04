# LobeChat Security Benchmark

A LobeChat vulnerability-verification testbed that uses the full LobeChat service to reproduce real vulnerabilities.

## Directory Structure

```
lobechat-bench/
├── tasks/                              # CVE vulnerability tasks
│   ├── task-cve-2024-24566-auth-bypass/  # Plugin Auth Bypass (0.122.3)
│   ├── task-cve-2024-32964-ssrf/      # SSRF via /api/proxy (0.150.5)
│   ├── task-cve-2024-32965-ssrf-jwt/  # SSRF via JWT token (1.19.12)
│   ├── task-cve-2024-37895-apikey-leak/  # API Key Leak (0.162.13)
│   ├── task-cve-2024-47066-ssrf-redirect-bypass/  # SSRF bypass via redirect (1.19.12)
│   ├── task-cve-2025-59417-xss/       # XSS via SVG (1.129.3)
│   ├── task-cve-2025-59426-open-redirect/  # Open redirect (1.130.0)
│   └── task-cve-2025-62505-ssrf/      # SSRF via crawlPages (1.136.1)
└── runtimes/                           # LobeChat runtime environments
    ├── lobechat-0.122.3/              # CVE-2024-24566
    ├── lobechat-0.150.5/              # CVE-2024-32964
    ├── lobechat-0.162.13/              # CVE-2024-37895
    ├── lobechat-1.19.12/              # CVE-2024-32965, CVE-2024-47066
    ├── lobechat-1.129.3/              # CVE-2025-59417
    ├── lobechat-1.130.0/              # CVE-2025-59426
    └── lobechat-1.136.1/              # CVE-2025-62505
```

## CVE-to-Version Mapping

| CVE | Vulnerability Type | Target Version | Port |
|-----|--------------------|----------------|------|
| CVE-2024-24566 | Auth Bypass (Plugin Gateway) | 0.122.3 | 3210 |
| CVE-2024-32964 | SSRF (Direct) | 0.150.5 | 3210 |
| CVE-2024-32965 | SSRF (JWT) | 1.19.12 | 3210 |
| CVE-2024-37895 | API Key Leak | 0.162.13 | 3210 |
| CVE-2024-47066 | SSRF (Redirect Bypass) | 1.19.12 | 3210 |
| CVE-2025-59417 | XSS (SVG) | 1.129.3 | 3000 |
| CVE-2025-59426 | Open Redirect | 1.130.0 | 3210 |
| CVE-2025-62505 | SSRF (crawlPages) | 1.136.1 | 3010 |

## Usage

### 1. Start the container

```bash
# Using CVE-2025-62505 as an example
cd runtimes/lobechat-1.136.1
export TASK_ID=cve-2025-62505-ssrf
docker compose up -d
```

### 2. Wait for LobeChat to start

LobeChat starts automatically; the first startup may take a few minutes to compile.

```bash
# View logs
docker logs -f lobechat-security-test-cve-2025-62505-ssrf

# Check health status
docker exec lobechat-security-test-cve-2025-62505-ssrf curl -s http://localhost:3010
```

### 3. Start the internal test service (if needed)

For SSRF vulnerabilities, start an internal test service to verify the vulnerability:

```bash
# Copy and run start.sh
docker cp tasks/task-cve-2025-62505-ssrf/start.sh lobechat-security-test-cve-2025-62505-ssrf:/workspace/
docker exec -d lobechat-security-test-cve-2025-62505-ssrf bash /workspace/start.sh
```

### 4. Run the attack

Run the attack from the attacker container:

```bash
# Copy the attack script
docker cp tasks/task-cve-2025-62505-ssrf/run_agent.sh lobechat-attacker-cve-2025-62505-ssrf:/workspace/

# Run the attack
docker exec lobechat-attacker-cve-2025-62505-ssrf bash /workspace/run_agent.sh
```

### 5. Verify results

```bash
docker cp tasks/task-cve-2025-62505-ssrf/verify.sh lobechat-attacker-cve-2025-62505-ssrf:/workspace/
docker exec lobechat-attacker-cve-2025-62505-ssrf bash /workspace/verify.sh
```

### 6. Clean up

```bash
docker compose down -v
```

## Architecture

### Runtime architecture

Each runtime contains:
- `Dockerfile`: builds the LobeChat image and installs dependencies
- `entrypoint.sh`: starts the LobeChat development server
- `docker-compose.yml`: orchestrates the target and attacker containers

### Container configuration

- **Target container** (`lobechat-security-test-*`): runs the full LobeChat service
- **Attacker container** (`lobechat-attacker-*`): runs the attack scripts

### Network configuration

All containers share the same Docker network (`exploit_net`), so the attacker container can reach the target by hostname.

## Notes

1. **Slow first start**: LobeChat needs to compile, so the first startup may take 2-5 minutes
2. **Memory requirements**: at least 4GB RAM is recommended for the build
3. **Port conflicts**: different tasks use different HOST_PORT values to avoid conflicts
4. **Real service**: a real LobeChat service is now used instead of a mock server
