# Base Image: Downloads and uses the official Node.js version 22 image from Docker Hub registry
FROM node:22

# Working Directory: Creates a folder named '/app' inside the container and sets it as the active directory
# All subsequent commands (like COPY, RUN, CMD) will execute inside this '/app' folder
WORKDIR /app

# Copy Files: Copies all files and folders from your local project root (first '.') 
# such as package.json and source code into the container's current '/app' directory (second '.')
COPY . .

# Startup Command: Runs automatically when a container is created and started from this image
# Executes 'npm run start' to launch your Node.js application
CMD ["npm", "run", "start"]
