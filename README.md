# parametrizable-watch-tower
```
#!/bin/bash
# ---------------------------------------------
# Watchtower runner (parametrizable)
# ---------------------------------------------

# 🔧 Variables configurables
WATCHTOWER_NAME=${WATCHTOWER_NAME:-watchtower}
WATCHTOWER_INTERVAL=${WATCHTOWER_INTERVAL:-30}             # segundos
WATCHTOWER_URL=${WATCHTOWER_URL:-http://<IP>:9002}
WATCHTOWER_TOKEN=${WATCHTOWER_TOKEN:<TOKEN>} # <- Token de gotify

# 🐳 Ejecutar Watchtower
docker run -d \
  --name "$WATCHTOWER_NAME" \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower \
  --include-stopped \
  --cleanup \
  --interval "$WATCHTOWER_INTERVAL" \
  --notifications gotify \
  --notification-gotify-url "$WATCHTOWER_URL" \
  --notification-gotify-token "$WATCHTOWER_TOKEN" \
  --notification-gotify-tls-skip-verify

```
