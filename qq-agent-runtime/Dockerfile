FROM node:22-bookworm-slim

ENV NODE_ENV=production
ENV QQ_AGENT_HOST=0.0.0.0

RUN apt-get update \
    && apt-get install -y --no-install-recommends chromium xvfb ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm install --omit=dev --no-audit --no-fund

COPY . .
COPY qq-agent-runtime/start.sh /usr/local/bin/start-qq-agent
RUN chmod +x /usr/local/bin/start-qq-agent

EXPOSE 3210
VOLUME ["/app/data"]

ENTRYPOINT ["start-qq-agent"]
