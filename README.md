# Module 7.8 - Docker for local development

## Demo project for DevOps Bootcamp by [TechWorld with Nana](https://www.techworld-with-nana.com/):
Use Docker for local development

## Technologies used:
- Docker
- Node.js
- MongoDB
- MongoExpress

## Project description:
- Create Dockerfile for Node.js application and build Docker image
- Run Node.js application in Docker container and connect to MongoDB database container locally
- Also run MongoExpress container as a UI of the MongoDB database

## Implementation steps:
1. Clone [starting code](https://gitlab.com/twn-devops-bootcamp/latest/07-docker/js-app/-/tree/feature/starting-code) of demo project
2. Pull image for MongoDB with `docker pull mongo`
3. Pull image for mongo-express with `docker pull mongo-express`
4. Create new Docker network with `docker network create mongo-network`
5. Run MongoDB container in detached mode with configuration of port, environment variables, name and network:
   ```
    docker run -d \
     -p 27017:27017 \
     -e MONGO_INITDB_ROOT_USERNAME=admin \
     -e MONGO_INITDB_ROOT_PASSWORD=password
     --name mongodb \
     --net mongo-network \
     mongo
   ```
6. View logs of the new container to verify that all runs well with `docker logs <container-id>`
7. Run mongo-express container:
   ```
    docker run -d \
     -p 8081:8081 \
     -e ME_CONFIG_MONGODB_ADMINUSERNAME=admin \           # Username of mongo admin user from last step
     -e ME_CONFIG_MONGODB_ADMINPASSWORD=password \        # Password of mongo admin user from last step
     -e ME_CONFIG_BASICAUTH_USERNAME=user \               # New user for login to mongo-express UI
     -e ME_CONFIG_BASICAUTH_PASSWORD=pass \
     -e ME_CONFIG_MONGODB_SERVER=mongodb \                # Name of MongoDB container
     -e ME_CONFIB_MONGODB_URL=mongodb://mongodb:27017 \   # see documentation [here](https://github.com/mongo-express/mongo-express-docker)
     --name mongo-express \
     --net mongo-network
     mongo-express
   ```
8. Check logs of mongo-express container
9. Open browser and navigate to mongo-express UI at `localhost:8081`
10. Login with UI user configured in docker run command
11. Create new DB `user-account` in mongo-express UI
12. Inside the new DB create two collections `delete_me` and `users`
13. In demo-project execute `npm install` to install dependencies
14. Execute `node server.js` to run Node application
15. In browser open application at `localhost:3000`
16. Click 'Edit Profile' button and edit profile data
17. Click 'Update Profile' button
18. In mongo-express UI navigate to users collection and verify that there is a new entry with the user data just submitted
