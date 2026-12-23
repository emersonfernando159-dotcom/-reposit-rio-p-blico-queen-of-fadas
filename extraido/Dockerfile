FROM node:20-alpine
WORKDIR /app
COPY . .
CMD ["sh","-c","exec node \"$(find . -name server.js -not -path '*/node_modules/*' | head -n 1)\""]
