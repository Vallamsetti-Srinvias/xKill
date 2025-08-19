# Frontend Dockerfile
FROM node:18-alpine

# Install dependencies required to build some packages
RUN apk add --no-cache python3 g++ make

WORKDIR /app

# Copy package.json and package-lock.json (if exists)
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy source code
COPY . .

EXPOSE 5173

# Run Vite in dev mode accessible from host
CMD ["npx", "vite", "--host"]
