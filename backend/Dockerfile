FROM node:20-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY server.js ./
COPY config ./config
COPY models ./models
COPY routes ./routes
COPY views ./views
COPY public ./public
COPY db ./db

RUN npm prune --omit=dev

FROM node:20-alpine AS runtime

WORKDIR /app

ENV NODE_ENV=production
ENV PORT=8080

COPY --from=build --chown=node:node /app ./

USER node

EXPOSE 8080

CMD ["node", "server.js"]
