FROM node:20-alpine

WORKDIR /app

COPY Microservices/gateway-service/package*.json ./

RUN npm install --omit=dev

COPY Microservices/gateway-service/ .

EXPOSE 3003

CMD ["node", "app.js"]
