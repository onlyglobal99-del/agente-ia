FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package.json package-lock.json ./

# Install dependencies
RUN npm install

# Copy the rest of the application code
COPY . .

# Expose any required ports (change if the proxy/services need specific ports)
EXPOSE 4000

# Start the application
CMD ["npm", "start"]
