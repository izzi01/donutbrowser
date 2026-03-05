# Build stage
FROM node:22-alpine AS builder

WORKDIR /app

# Enable pnpm via corepack
RUN corepack enable pnpm

# Copy package files first for better caching
COPY donut-sync/package.json ./

# Install all dependencies (including devDependencies for build)
RUN pnpm install

# Copy source code (after install to preserve node_modules)
COPY donut-sync/tsconfig.json ./
COPY donut-sync/tsconfig.build.json ./
COPY donut-sync/nest-cli.json ./
COPY donut-sync/src ./src

# Build the application using npx to resolve nest CLI
RUN npx nest build

# Prune dev dependencies after build
RUN pnpm prune --prod

# Production stage
FROM node:22-alpine AS production

WORKDIR /app

# Enable pnpm via corepack
RUN corepack enable pnpm

# Create non-root user for security
RUN addgroup -S nestjs && adduser -S nestjs -G nestjs

# Copy built application and production dependencies
COPY --from=builder --chown=nestjs:nestjs /app/dist ./dist
COPY --from=builder --chown=nestjs:nestjs /app/node_modules ./node_modules
COPY --from=builder --chown=nestjs:nestjs /app/package.json ./

# Switch to non-root user
USER nestjs

# Expose the application port
EXPOSE 3929

# Start the application
CMD ["node", "dist/main.js"]
