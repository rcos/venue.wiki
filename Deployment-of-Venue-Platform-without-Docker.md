Deploying the venue platform without docker is not recommended, but is supported.

## Prerequisites 
* Install Node.js from [here](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)
  * (see the project `Dockerfile` for the up-to-date recommended version).
* Install MongoDB from [here](https://docs.mongodb.com/manual/administration/install-on-linux/)

## Setup
* Make sure a mongodb server is running and is accessible at the default mongodb ports. Ensure that the mongodb ports are only exposed local to the server.
  * If mongodb fails to start, run `sudo mkdir -p /data/db`
* (Optional) Run `pm2` to start venue upon launch
* (Optional) Run an nginx reverse proxy to configure HTTPS and HTTP, this is often specific to the deployment practices of the server administrator (you may have to integrate with an existing configuration)
  * Detailed instructions for pm2 and ngix are [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-16-04)
  * By default, Venue will run on port 9000 in production. Ngix should forward port 80 and 443 requests to http://localhost: 9000. [About using https with nginx](http://nginx.org/en/docs/http/configuring_https_servers.html)

## Configuration

See [instructions for cloning and prequisites](https://github.com/rcos/venue/wiki/Deploying-Venue#dependency-installation) [setting up environment variables](https://github.com/rcos/venue/wiki/Deploying-Venue#set-appropriate-environment-variables).

Your server should reverse proxy from the venue platform running on port `9000`.

## Installing Server Dependencies
* Install gulp globally using `sudo npm install --global gulp-cli`
* Run `npm install` within the cloned venue directory

## Running the venue instance

* [If using pm2]: `gulp build`, `cd dist`, and `pm2 start server/app.js --name "venue" `
  * You can then kill the server using `pm2 delete venue`
  * To make sure that it will start automatically upon server restart, run: `pm2 startup` and follow any commands given, then run `pm2 save`

* [otherwise] Run  `gulp serve:dist` within the venue directory.
* If you get the error `Cannot find module './undefined.js'`, make sure that the environment variables were setup properly in the [configuration](#configuration) step


## Creating the admin user

Connect to mongodb via a mongo client and execute the following command to convert a user to an admin.

`db.getCollection('users').update({"email": "<ADMIN EMAIL>"}, { "$set": { "role": "admin" } })`