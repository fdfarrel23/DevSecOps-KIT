# Minimal non-root web image used by the self-test pipeline.
FROM nginxinc/nginx-unprivileged:1.27-alpine

COPY --chown=101:101 index.html /usr/share/nginx/html/index.html

USER 101
EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget -qO- http://127.0.0.1:8080/ >/dev/null || exit 1
