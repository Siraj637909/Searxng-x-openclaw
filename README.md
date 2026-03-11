# 🔍 OpenClaw SearXNG Plugin

A privacy-respecting web search plugin for OpenClaw using your own local SearXNG instance.

## Why Use This?

- **No API Keys** - Uses your own local SearXNG instance
- **No Rate Limits** - Your instance, your rules
- **Privacy** - Searches don't go through third-party services
- **Free** - Open source, self-hosted

## ⚡ Quick Install

### Step 1: Install Docker Desktop
Download from: https://www.docker.com/products/docker-desktop/

### Step 2: Run SearXNG Container
```powershell
docker run -d --name searxng -p 8080:8080 -v searxng:/etc/searxng --restart=always searxng/searxng
```

### Step 3: Enable JSON API
1. Open browser: http://localhost:8080
2. Click "Preferences"
3. Find "Output format" section
4. Enable "JSON" format
5. Save

### Step 4: Install Plugin
```powershell
# Create plugin directory
New-Item -ItemType Directory -Path "$env:USERPROFILE\.openclaw\extensions\searxng-search" -Force

# Install dependencies
cd "$env:USERPROFILE\.openclaw\extensions\searxng-search"
npm install @sinclair/typebox typescript
npm run build
```

### Step 5: Configure OpenClaw
Add to `openclaw.json`:
```json
{
  "plugins": {
    "entries": {
      "searxng-search": {
        "enabled": true,
        "config": {
          "baseUrl": "http://localhost:8080",
          "defaultCount": 5
        }
      }
    }
  }
}
```

### Step 6: Restart Gateway
```powershell
openclaw gateway restart
```

## 🎯 Usage

Ask OpenClaw to search:
- "Search for Bitcoin price"
- "Find Python tutorials"
- "Look up React JS documentation"

## 🔧 Troubleshooting

### JSON API Returns 403
- Make sure JSON format is enabled in SearXNG preferences
- Check Docker logs: `docker logs searxng`

### Connection Refused
- Verify SearXNG is running: `docker ps`
- Check port 8080 is accessible: `curl http://localhost:8080`

### Plugin Not Loading
- Check OpenClaw logs for errors
- Verify plugin files exist in extensions folder

## 📝 Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| baseUrl | http://localhost:8080 | Your SearXNG URL |
| defaultCount | 5 | Number of results to return |

## 🐳 Docker Commands

```bash
# Start SearXNG
docker start searxng

# Stop SearXNG
docker stop searxng

# View logs
docker logs searxng

# Restart with new settings
docker restart searxng
```

## 📄 License

MIT License - Feel free to use and modify!

---

**Note:** This plugin requires a local SearXNG instance. For production, ensure your Docker container is properly secured and backed up.
