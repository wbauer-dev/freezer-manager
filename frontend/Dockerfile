# syntax=docker/dockerfile:1

# ---- Build: the Angular app ----
FROM node:26-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN npm run build

# ---- Serve: the app, with /api and Keycloak behind the same HTTPS address ----
FROM nginx:1.31-alpine
# The base image lags behind Alpine's security fixes between its releases: take those published since.
# nginx runs as user nginx, not root: it listens on unprivileged ports (8080, 8443) and writes only to its cache,
# the configuration rendered from the template at start, its pid file in /tmp and the certificate directory.
RUN apk upgrade --no-cache \
 && apk add --no-cache openssl \
 && sed -i -e '/^user /d' -e 's#^pid .*#pid /tmp/nginx.pid;#' /etc/nginx/nginx.conf \
 && mkdir -p /etc/nginx/certs \
 && chown -R nginx:nginx /var/cache/nginx /etc/nginx/conf.d /etc/nginx/certs
ENV FREEZER_URL=https://localhost:8443
COPY nginx/default.conf.template /etc/nginx/templates/default.conf.template
COPY nginx/security-headers.conf /etc/nginx/snippets/security-headers.conf
COPY --chmod=755 nginx/15-certificate.sh /docker-entrypoint.d/15-certificate.sh
COPY --from=build /app/dist/freezer-frontend/browser /usr/share/nginx/html
USER nginx
EXPOSE 8080 8443
