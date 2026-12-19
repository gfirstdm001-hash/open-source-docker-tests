FROM node:24-slim
RUN npm install -g pnpm
WORKDIR /app
COPY ./ms /app/
RUN pnpm install
CMD ["pnpm", "test"]
