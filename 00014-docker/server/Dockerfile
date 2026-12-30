FROM node:22-alpine as BUILDER

WORKDIR /home/app

COPY package*.json .
RUN npm install

COPY . .

RUN npm run build

FROM node:22-alpine AS RUNNER
