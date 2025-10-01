# to run this docker file use command: docker build -t react-docker .
# to run the container use command: docker run -p 5173:5173 react-docker
# docker run -p 5173:5173 -v "$(pwd):/app" -v /app/node_modules react-docker 

# Use the official Node.js image as the base
FROM node:20-alpine

# Set the working directory
WORKDIR /app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the rest of the application code
COPY . .

# Expose the application port
EXPOSE 5173

# Start the application
CMD npm run dev