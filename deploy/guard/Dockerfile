# Egress guard for the Muse MCP Adapter: installs nftables rules in the network namespace that the
# adapter joins. It needs NET_ADMIN; the adapter does not. The base image is pinned by digest.
FROM alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc
RUN apk add --no-cache nftables
COPY guard.sh /usr/local/bin/mma-guard
RUN chmod 0755 /usr/local/bin/mma-guard
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
  CMD nft list table inet mma_guard >/dev/null 2>&1 && test -f /run/mma-guard.ready
ENTRYPOINT ["/usr/local/bin/mma-guard"]
