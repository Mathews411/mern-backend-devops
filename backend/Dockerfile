# Use Node LTS
FROM node:18

# Working directory inside container
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy everything
COPY . .

# Expose backend port
EXPOSE 5000

# Start server
CMD ["npm", "start"]
