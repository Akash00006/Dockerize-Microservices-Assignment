FROM node:20-alpine

WORKDIR /app

COPY Microservices/user-service/package*.json ./

RUN npm install --omit=dev

COPY Microservices/user-service/ .

EXPOSE 3000

CMD ["node", "app.js"]
