FROM node:24-slim
RUN apt-get update && apt-get install -y git
WORKDIR /app
COPY ./axios /app/
RUN npm install
CMD ["npm", "test"]
