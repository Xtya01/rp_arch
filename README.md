# File Manager - Portainer Stack

Static file manager with Archive.org + Portainer integrations.

## Deploy in Portainer

1. Portainer > Stacks > Add stack
2. Name: filemanager
3. Upload this folder as zip, OR use "Web editor" and paste docker-compose.yml
   - If using web editor, you need to host the files elsewhere. Easiest: use Git repo.

4. Deploy. App runs on port 8080.

## Files included
- html/index.html - the app
- nginx.conf - serves app + CORS proxies
- docker-compose.yml

## Archive.org upload without CORS errors
In the app Settings, toggle "Use built-in proxy"
The app will POST to /ia-upload/IDENTIFIER/filename instead of direct s3.us.archive.org

## Portainer self-connection
To let the app talk to Portainer itself without browser CORS:
In Settings > Portainer URL, use: /portainer/
Then add custom headers in nginx.conf:
  proxy_pass https://your-portainer-domain:9443/;

Or just use direct URL if you enabled CORS in Portainer.

## Custom domain + HTTPS
Add Traefik labels in docker-compose.yml:
  labels:
    - traefik.enable=true
    - traefik.http.routers.fm.rule=Host(`files.yourdomain.com`)
    - traefik.http.services.fm.loadbalancer.server.port=80
