FROM node:22-alpine AS frontend
WORKDIR /app/frontend
COPY frontend/package*.json ./
RUN npm ci
COPY frontend/ ./
ENV VITE_API_URL=/api
RUN npm run build

FROM node:22-alpine
WORKDIR /app
RUN apk add --no-cache openssl
COPY backend/package*.json ./
RUN npm ci
COPY backend/prisma/ ./prisma/
RUN npx --no-install prisma generate
COPY backend/src/ ./src/
COPY --from=frontend /app/frontend/dist/ ./public/
ENV SPORT_FRONTEND_DIR=/app/public
ENV NODE_ENV=production
EXPOSE 3000
USER node
CMD ["sh", "-c", "npx --no-install prisma migrate deploy && exec node src/app.js"]
