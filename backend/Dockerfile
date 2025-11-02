FROM node:20-bullseye AS build

WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm install
RUN npm install -g @nestjs/cli
RUN npm i --save-dev @types/node

# Copy source code
COPY . .

# Build Angular app
RUN npm run build --dev


CMD ["npm", "run", "start:dev"]

