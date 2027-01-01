# --- Build stage ---
FROM node:26-alpine AS build
WORKDIR /build

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# --- Runtime stage ---
FROM nginx:1.30-alpine
COPY --from=build /build/dist /usr/share/nginx/html
# nginx.conf je template: entrypoint pri startu u njega upisuje DNS resolver
# (15-local-resolvers.envsh) i adresu backenda (16-backend-host.envsh), pa
# rezultat sprema u /etc/nginx/conf.d/default.conf. Filter ograničava envsubst
# samo na te dvije varijable, da ne dira nginx varijable poput $host.
ENV NGINX_ENTRYPOINT_LOCAL_RESOLVERS=1 \
    NGINX_ENVSUBST_FILTER="^(NGINX_LOCAL_RESOLVERS|BACKEND_HOST)"
COPY nginx.conf /etc/nginx/templates/default.conf.template
COPY --chmod=755 nginx-backend-host.envsh /docker-entrypoint.d/16-backend-host.envsh
# nginx worker radi kao korisnik "nginx" - fajlovi (npr. iz public/) s pravima
# 600 bi mu bili nečitljivi (403). Svima dopusti čitanje.
RUN chmod -R a+rX /usr/share/nginx/html

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -qO- http://127.0.0.1/ || exit 1
