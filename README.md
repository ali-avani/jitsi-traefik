# Install Jitsi with Docker Behind Traefik

This guide installs Jitsi Meet with Docker and exposes it through Traefik. It assumes you already have a working Traefik instance.

## 1. Download the latest Docker Jitsi package

```bash
wget $(wget -q -O - https://api.github.com/repos/jitsi/docker-jitsi-meet/releases/latest | grep zip | cut -d\" -f4)
```

## 2. Unzip the downloaded file

Replace `<filename>` with the downloaded zip file name.

```bash
unzip <filename>
```

## 3. Enter the extracted directory

```bash
cd docker-jitsi-meet-*
```

## 4. Create the environment file

```bash
cp env.example .env
```

## 5. Update required values in `.env`

Open `.env` and set these values:

- `PUBLIC_URL=https://DOMAIN`
- `JVB_ADVERTISE_IPS=SERVER_IP`
- `JWT_APP_ID=your_app_id`
- `JWT_APP_SECRET=your_jwt_secret`
- `ENABLE_LETSENCRYPT=0`

Notes:

- Replace `DOMAIN` with your real domain, for example `meet.example.com`
- Replace `SERVER_IP` with the real reachable public IP of the server
- `ENABLE_LETSENCRYPT` must be `0` because Traefik will be used

## 6. Generate passwords

```bash
./gen-passwords.sh
```

## 7. Create Jitsi config directories

```bash
mkdir -p ~/.jitsi-meet-cfg/{web,transcripts,prosody/config,prosody/prosody-plugins-custom,jicofo,jvb,jigasi,jibri}
```

## 8. Update the `web` service in `docker-compose.yml`

In the `web` service, change the ports to:

```yaml
ports:
    - '127.0.0.1:${HTTP_PORT}:80'
    - '127.0.0.1:${HTTPS_PORT}:443'
```

Then make sure these environment values are present in the `web` service:

```yaml
environment:
    - DISABLE_HTTPS=1
    - ENABLE_HSTS=0
    - ENABLE_HTTP_REDIRECT=0
    - ENABLE_LETSENCRYPT=0
    - WHITEBOARD_COLLAB_SERVER_PUBLIC_URL=DOMAIN
```

Replace `DOMAIN` with your real domain.

## 9. Add Traefik labels to the `web` service

Add these labels under the `web` service:

```yaml
labels:
    - "service=jitsi-web"
    - "traefik.enable=true"
    - "traefik.http.routers.jitsi.rule=Host(`DOMAIN`)"
    - "traefik.http.services.jitsi.loadbalancer.server.port=80"
```

Replace `DOMAIN` with your actual domain.

## 10. Start Jitsi

Run:

```bash
docker compose -f docker-compose.yml -f whiteboard.yml up -d
```

## 11. Allow UDP port 10000 in the firewall

Jitsi media uses UDP port `10000`. Open it in the firewall.

Examples:

### UFW
```bash
sudo ufw allow 10000/udp
```

## 12. Open the site

Open this in your browser:

```text
https://DOMAIN
```

If Traefik is configured correctly and UDP `10000` is reachable, Jitsi should load on your domain and media should work.
