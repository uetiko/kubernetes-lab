FROM nginx:1.27-alpine

# Config de NGINX
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Sitio estático en raíz del docroot
COPY public/ /usr/share/nginx/html

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget -qO- http://localhost/healthz || exit 1
