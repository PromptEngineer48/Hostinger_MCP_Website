# Build a Blog That Publishes Itself with AI 🦅

Give Claude a YouTube link → it writes the post → it's **live on your own domain in ~1 second**.
No WordPress, no dashboard, no per-post fees. It all runs on a VPS you own.

```
You talk to Claude ──HTTPS+token──►  your VPS  ──►  yourdomain.com/your-post
                                   (Nginx + a tiny publish server)
```

## What you need

- A **VPS** with root access + Ubuntu (I use **Hostinger** — link in the description)
- A **domain**
- **Claude** (desktop app or Claude Code)
- Python 3.11+ on the VPS

> Replace `YOUR_VPS_IP`, `yourdomain.com`, and `YOUR_TOKEN` with your own values below.

---

## 1. Point your domain (DNS)

In your domain's DNS settings add two records:

| Type | Name | Value |
|------|------|-------|
| A | `@` | `YOUR_VPS_IP` |
| A | `mcp` | `YOUR_VPS_IP` |

`@` serves the blog. `mcp` is the publish endpoint Claude talks to.

## 2. Get the code onto the VPS

```bash
git clone https://github.com/PromptEngineer48/<your-repo>.git /root/site
cd /root/site
pip install -r requirements-server.txt
```

## 3. Build the blog (static files)

```bash
mkdir -p /var/www/blog
python build.py --out /var/www/blog
```

This turns the markdown in `posts/` into a styled site in `/var/www/blog`.

## 4. Serve the blog with Nginx + free SSL

Create `/etc/nginx/sites-available/yourdomain.com`:

```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;
    root /var/www/blog;
    index index.html;
    location / { try_files $uri $uri/ =404; }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/yourdomain.com /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

Your blog is now live with HTTPS. 🎉

## 5. The publish server (the AI part)

**a) A secret token** (Claude's password to publish):

```bash
echo "PE48_PUBLISH_TOKEN=$(openssl rand -hex 32)" | sudo tee /etc/site-mcp.env
echo "PE48_WEBROOT=/var/www/blog" | sudo tee -a /etc/site-mcp.env
sudo chmod 600 /etc/site-mcp.env
```

**b) Run it as a background service.** Create `/etc/systemd/system/site-mcp.service`:

```ini
[Unit]
Description=Publish MCP server
After=network.target
[Service]
WorkingDirectory=/root/site
EnvironmentFile=/etc/site-mcp.env
ExecStart=/usr/bin/uvicorn server_mcp:app --host 127.0.0.1 --port 8011
Restart=always
[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now site-mcp
```

**c) Expose it at `mcp.yourdomain.com`.** Create the Nginx block (proxy `/mcp` → `127.0.0.1:8011`), enable it, then:

```bash
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d mcp.yourdomain.com
```

## 6. Connect Claude

**Claude desktop:** Settings → Connectors → Add custom connector
- URL: `https://mcp.yourdomain.com/mcp?token=YOUR_TOKEN`

**Claude Code:** add to `.mcp.json`:
```json
{ "mcpServers": { "blog": {
  "type": "http",
  "url": "https://mcp.yourdomain.com/mcp",
  "headers": { "Authorization": "Bearer YOUR_TOKEN" }
}}}
```

The tools `publish_post`, `list_posts`, `delete_post`, `upload_image` now appear. ✅

## 7. Publish your first post

Just tell Claude:

> "Publish a blog post for this video: `https://youtu.be/...`"

Claude reads the video's description + transcript, writes the post, and publishes it.
Open `yourdomain.com/<slug>` — it's live.

---

## Everyday use

- **New post:** "publish a post for `<youtube url>`"
- **List posts:** "list my posts"
- **Delete:** "delete the `<slug>` post"
- **Update:** publish again with the same slug

## Safety

- **Never share or commit your token.** Anyone with it can post to your site.
- To rotate it: change `/etc/site-mcp.env`, `sudo systemctl restart site-mcp`, update your Claude connector.

---

Built by **[PromptEngineer48](https://youtube.com/@PromptEngineer48)** · running on a Hostinger VPS.
⭐ the repo if this helped, and subscribe for more AI builds.
