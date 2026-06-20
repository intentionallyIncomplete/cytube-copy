FROM node:20-bookworm-slim

WORKDIR /app

# bcrypt and other native addons
RUN apt-get update \
  && apt-get install -y --no-install-recommends python3 make g++ ffmpeg \
  && rm -rf /var/lib/apt/lists/*

COPY package.json package-lock.json postinstall.sh ./
COPY bin ./bin
COPY player ./player
COPY src ./src
COPY www ./www
COPY templates ./templates

RUN npm ci

COPY . .

RUN test -f www/js/player.js && test -d lib

EXPOSE 8080 1337

CMD ["node", "index.js"]
