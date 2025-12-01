FROM nginx:1.27-alpine

RUN apk add --no-cache bash curl ca-certificates

WORKDIR /var/www/html

COPY nginx.conf /etc/nginx/nginx.conf

RUN chown -R 82:82 /var/www
RUN chmod -R 755 /var/www

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]
