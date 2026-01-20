# Stage 1: Builder
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

# Stage 2: Production
FROM node:18-alpine

WORKDIR /app

# Copy only production dependencies and source
COPY --from=builder /app/package*.json ./
RUN npm install --only=production

COPY --from=builder /app/server.js ./
# Create logs directory
RUN mkdir -p logs

EXPOSE 3000

# Healthcheck
HEALTHCHECK --interval=30s --timeout=3s \
  CMD node -e "require('http').get('http://localhost:3000/api/demo', (res) => { if (res.statusCode === 200) process.exit(0); else process.exit(1); })"

CMD ["node", "server.js"]
