# Production image: no nodemon, runs as the unprivileged "node" user.
# Build context is the repo root (see docker-compose.yml).
FROM node:20-slim
WORKDIR /app
RUN apt-get update -y && \
    apt-get install -y openssl && \
    rm -rf /var/lib/apt/lists/*
COPY package.json package-lock.json ./
COPY apps/frontend/package.json apps/frontend/
COPY apps/backend/package.json apps/backend/
COPY apps/backend/prisma apps/backend/prisma
RUN npm ci --workspace apps/backend
COPY apps/backend apps/backend
WORKDIR /app/apps/backend
RUN npx prisma generate
ENV NODE_ENV=production PORT=3000
EXPOSE 3000
USER node
CMD ["sh", "-c", "npm run migrate:deploy && node server.js"]
