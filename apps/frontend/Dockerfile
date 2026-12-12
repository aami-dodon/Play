# Production image: Vite builds static files, nginx serves them.
# The Vite dev server is for local development only and must never be
# published (it exposes /@fs/ and /@id/ and allowed remote code execution).
# Build context is the repo root (see docker-compose.yml).
FROM node:20-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
COPY apps/frontend/package.json apps/frontend/
COPY apps/backend/package.json apps/backend/
RUN npm ci --workspace apps/frontend --ignore-scripts
COPY apps/frontend apps/frontend
ARG VITE_API_URL=/api
ENV VITE_API_URL=${VITE_API_URL}
RUN npm --workspace apps/frontend run build

FROM nginxinc/nginx-unprivileged:1.27-alpine
COPY apps/frontend/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/apps/frontend/dist /usr/share/nginx/html
EXPOSE 8080
