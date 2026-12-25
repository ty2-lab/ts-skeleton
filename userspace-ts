#!/bin/sh
set -e
mkdir -p /var/lib/tailscale /tmp/ts
tailscaled --tun=userspace-networking --state=/tmp/ts/state \
  --socket=/tmp/ts/sock --socks5-server=localhost:1055 &
sleep 3
tailscale --socket=/tmp/ts/sock up \
  --authkey="${TS_AUTHKEY}" \
  --hostname="${TS_HOSTNAME:-render-sg}" \
  --advertise-exit-node --ssh --accept-dns=false || true
exec ttyd -p "${PORT:-10000}" -c "${TTYD_USER:-admin}:${TTYD_PASS:?set TTYD_PASS}" -W bash
