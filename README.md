# Awesome Obot MCPs

In **Admin → MCP Servers → Git Source URLs**, add
`https://github.com/Rubilmax/awesome-obot-mcps`. Create a **Managed** vMCP,
preconfigure the URLs, and select read tools. In Open WebUI, connect to the
vMCP's Streamable HTTP URL with **OAuth 2.1**.

- **Nextcloud**. Enable MCP for Cloud and grant **Read** access. Register `https://<obot>/oauth/mcp/callback` under **Self-hosted clients**. In Obot, enter the client ID under **Configure OAuth Credentials** and leave the secret empty. Use `https://<nextcloud>/index.php/apps/mcp/`. Each user signs in. [Setup](https://github.com/sintax-tech/mcp-for-nextcloud#self-hosted-harnesses-custom-redirect-uri)
- **TREK**. Set `APP_URL` to the public HTTPS origin. Use `https://<trek>/mcp`, sign in with OAuth, and grant scopes such as `trips:read` and `places:read`. [Setup](https://github.com/liketrek/TREK/wiki/MCP-Setup)
- **Reactive Resume**. Use `https://<resume>/mcp`. Create a read-only key in **Settings → Developer** and set it to **Provided at connection**. [Setup](https://docs.rxresu.me/guides/using-the-mcp-server)
- **Beszel**. Provide the hub base URL and a PocketBase token for a user with the `readonly` role. Share the intended systems with that user. [Setup](https://github.com/sapientsai/mcp-servers/tree/main/servers/beszel#configuration)
- **Matrix Synapse**. Use `https://<matrix-mcp>/mcp`. Each user authorizes their Matrix account and can supply a recovery key for older encrypted messages. [Server setup](https://github.com/Rubilmax/matrix-mcp#running)

## Matrix MCP in Cloud Compose

Point `matrix.mcp.<domain>` at Traefik. Use `AI_DOMAIN` when set. In `.env`, set
`SYNAPSE_MCP_PICKLE_KEY` and `SYNAPSE_MCP_DATABASE_KEY` to separate
`openssl rand -hex 32` values. Keep both keys with the data. On the Docker host,
export `CLOUD_DIR` with the same path as in `.env`.

```bash
sudo install -d -m 0700 -o 10001 -g 10001 "${CLOUD_DIR:?Set CLOUD_DIR}/matrix-mcp"
git submodule update --init -- dockerfiles/matrix-mcp
docker compose -f compose.cloud.yml up -d --build matrix-mcp
```

Edit `catalog.yaml` to update the catalog. Validate changes with
`obot mcp validate-catalog --require-entry-key catalog.yaml`.
