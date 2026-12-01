# Node major comes from ui/.node-version (CI checks they agree).
FROM node:24-alpine@sha256:8a32c8cf649a49915a66e81e7a609223c708d0adabf288ee3f4077d765542f85 AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY ./ ./
RUN npm run build

FROM nginx:1.31.10-alpine@sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae

# envsubst (gettext) renders ${API_URL} into the config at startup; jq powers
# the entrypoint's optional BRANDING_* overlay (standalone runs only).
# `apk upgrade` picks up Alpine security fixes released since the base tag.
RUN apk upgrade --no-cache && \
    apk add --no-cache gettext jq && \
    rm -rf /usr/share/nginx/html/* && \
    mkdir -p /tmp/nginx /var/cache/nginx && \
    chown -R 1000:1000 /tmp/nginx /var/cache/nginx /var/log/nginx /usr/share/nginx/html

# Includes public/config.json - the placeholder branding config, overridden
# in-cluster by the Helm-rendered ConfigMap mounted over it.
COPY --from=builder /app/dist /usr/share/nginx/html
# The template lives outside /tmp/nginx: in-cluster that directory is the
# only writable path (an emptyDir under a read-only root filesystem) and would
# hide anything baked into it.
COPY nginx.conf /etc/nginx/nginx.conf.template

# Applies BRANDING_* env-var overrides to config.json at startup (rebranding
# outside Kubernetes). A no-op unless one of those vars is set, so the read-only
# ConfigMap mount used in-cluster is left untouched.
COPY --chmod=755 docker-entrypoint.sh /usr/local/bin/apply-branding.sh

ENV API_URL=http://localhost:8000
ENV MCP_URL=http://localhost:8001
# CSP connect-src beyond 'self': the chart narrows this to the Keycloak origin
# keycloak-js talks to. The default keeps login working under a chart that
# predates the variable. HSTS is empty (no header) unless the chart serves TLS.
ENV KEYCLOAK_ORIGIN="https:"
ENV HSTS=""

EXPOSE 8080
USER 1000

CMD ["/bin/sh", "-c", \
  "/usr/local/bin/apply-branding.sh; envsubst '${API_URL} ${MCP_URL} ${KEYCLOAK_ORIGIN} ${HSTS}' < /etc/nginx/nginx.conf.template > /tmp/nginx/nginx.conf && nginx -c /tmp/nginx/nginx.conf -g 'daemon off;'"]
