FROM node:20-alpine

WORKDIR /app

COPY Microservices/order-service/package*.json ./

RUN npm install --omit=dev

COPY Microservices/order-service/ .

EXPOSE 3002

CMD ["node", "app.js"]
