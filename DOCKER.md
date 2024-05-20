**1.Introduction:**
Docker is an open-source platform that automates the deployment of applications inside lightweight, portable containers. By using Docker, developers can ensure consistency across different environments, streamline the development workflow, and improve scalability.
We choose docker for cron job and also to solve issues related to environment consistency and dependency management. By containerizing the application, we can ensure that it runs reliably across different development and production environments. Additionally, Docker simplifies the deployment process and enables easier scaling of the application components. 

**2.Setting up Docker:**
Creating a Dockerfile:
Each component of the application has its own Dockerfile.
1.1Docker file for ai-chatbot-backend-api
# Use an official Node.js runtime as a base image
FROM node:latest

# Set the working directory in the container
WORKDIR /src/project

RUN npm install -g typescript tsc ts-node nodemon 
# Copy package.json and package-lock.json to the container
COPY package.json ./

# Install dependencies
RUN npm install

# Copy the rest of the application code to the container
COPY . .

EXPOSE 3000

# Define the command to run your application
CMD ["npm", "run","dev"]




1.2 Dockerfile for ai-chatbot-crawler:
FROM python:3.11.5

WORKDIR /app

COPY ./src/required.txt /app/
RUN pip install -r required.txt 

COPY ./src /app

EXPOSE 5000

1.3 Dockerfile for ai-chatbot-frontend:
FROM node:latest
RUN npm install -g serve

WORKDIR /app

COPY ./package.json ./package-lock.json ./

RUN npm install

COPY . .

EXPOSE 3000

RUN npm run build
CMD [ "serve", "-s", "build" ]

1.4 Dockerfile for ai-chatbot-response-predictor:
FROM pytorch/pytorch:2.3.0-cuda12.1-cudnn8-runtime
RUN pip install --upgrade transformers flask huggingface_hub peft bitsandbytes

ENV TRANSFORMERS_CACHE='/cache'

WORKDIR /app

COPY ./lora /lora
COPY ./llama-3-8b /llama-3-8b

RUN apt update -y
RUN apt install -y curl

COPY ./api.py /app/
EXPOSE 5000
CMD [ "python", "/app/api.py" ]

1.5 Dockerfile for reverse-proxy:
FROM nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE  80


2.Building the Docker Image:
Bash
docker build -t 
3. Running Containers:
Bash
docker run -d -p 3000:3000 my-node-app

4.Using Docker Compose:
4.1 ai-chatbot-backend-api
version: '3.8'

services:
  # PostgreSQL service
  postgres:
    image: postgres:latest
    restart: always
    volumes:
      - ./pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: bot
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: Sagars123
    ports:
      - "5432:5432"

  # Node.js service
  node_app:
    build:
      context: .
      dockerfile: Dockerfile
    volumes:
      - .:/app
    ports:
      - "3000:3000"
    depends_on:
      - postgres


4.2 ai-chatbot-crawler:
version: '3.8'

services:
  # PostgreSQL service
  postgres:
    image: ankane/pgvector:latest
    restart: always
    volumes:
      - ./pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: bot
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: Sagars123
    ports:
      - "5432:5432"
    

  # Crawler Service    
  crawler:
    depends_on:
      - postgres
    build: .
    command: python crawler.py
    env_file:
      - .env.docker

# SCRAPPER Service
  scrapper:
    depends_on:
      - postgres
    build: .
    command: python scrapper.py
    env_file:
      - .env.docker
# embedding Service  
  embedding:
    depends_on:
      postgres:
        condition: service_started
      embedding_api:
        condition: service_healthy
    build: .
    command: python embedding.py
    env_file:
      - .env.docker

# embedding_api Service  
  embedding_api:
    depends_on:
      - postgres
    build: .
    command: python embedding_api.py
    ports:
      - "5000:5000"
    env_file:
      - .env.docker 
    healthcheck:
        test: ["CMD", "curl", "-f", "http://localhost:5000"]
        interval: 10s
        timeout: 10s
        retries: 5  
        

  

4.3 ai-chatbot-frontend:
version: '3'

services:
  web:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "3001:3000"
    



# To start the services, run: 
Docker compose up -- build.
