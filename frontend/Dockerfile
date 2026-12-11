#Stage 1: Builder
FROM node:22-alpine AS builder
WORKDIR /src

COPY package*.json .
RUN npm ci --legacy-peer-deps

COPY . .
RUN npm run build

#Stage 2: Runtime
FROM nginxinc/nginx-unprivileged:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /src/dist/ /usr/share/nginx/html

EXPOSE 8081