FROM node:20-alpine

WORKDIR /app

COPY Microservices/product-service/package*.json ./

RUN npm install --omit=dev

COPY Microservices/product-service/ .

EXPOSE 3001

CMD ["node", "app.js"]
