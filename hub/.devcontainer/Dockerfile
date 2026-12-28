FROM docker.io/library/node:26-bookworm-slim@sha256:91800df00693b328158b9ed5ed77eb28d63afdba500fed37789eed57dc17e214

# Install base packages and require the CVE-2026-111497 Brotli fix.
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates git libbrotli1 openssl \
    && dpkg --compare-versions "$(dpkg-query -W -f='${Version}' libbrotli1)" ge "1.0.9-2+deb12u1" \
    && rm -rf /var/lib/apt/lists/*

USER node
