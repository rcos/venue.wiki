Deploying the venue platform without docker is not recommended, but is supported.

## Prerequisites 

* Make sure a mongodb server is running and is accessible at the default mongodb ports. Ensure that the mongodb ports are only exposed local to the server.
* (Optional) Run an nginx reverse proxy to configure HTTPS and HTTP, this is often specific to the deployment practices of the server administrator (you may have to integrate with an existing configuration)

## Configuration

See [instructions for cloning and prequisites](https://github.com/rcos/venue/wiki/Deploying-Venue#dependency-installation) [setting up environment variables](https://github.com/rcos/venue/wiki/Deploying-Venue#set-appropriate-environment-variables).

Your server nginx configuration should reverse proxy from the venue platform running on port `3000`.

## Installing Server Dependencies

Run `npm install` within the cloned venue directory (this requires a nodejs installation, see the project `Dockerfile` for the recommended version).

## Running the venue instance

Run  `gulp serve:dist` within the venue directory.

## Creating the admin user

Connect to mongodb via a mongo client and execute the following command to convert a user to an admin.

`db.getCollection('users').update({"email": "<ADMIN EMAIL>"}, { "$set": { "role": "admin" } })`
