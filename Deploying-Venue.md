# Step-by-step Deployment

### Dependency Installation

- Install `bash`
- Install `git`, on ubuntu this can be done with `sudo apt-get install git`
- Install `docker`, see [installing docker on ubuntu](https://docs.docker.com/engine/installation/linux/ubuntulinux/)

### Clone the venue repository

`git clone -b rpi https://github.com/rcos/venue.git`

We recommend adding `/path/to/venue/scripts` to your `$PATH`. We'll assume that this has been done for the remainder of the guide. If you'd prefer not to add the `scripts` directory to your path, execute the scripts using `/path/to/venue/scripts/<script name>`.

### Setup certs directory

Generate SSL certs. This can be done easily with [let's encrypt](https://letsencrypt.org/getting-started/).

Create a directory on your system for certifications and place your cert within it as `cert.crt`. Now place your private key within it as `cert.key`.

Add an environment variable to your startup shell (typically `.bashrc`) or manually export `CERTS_DIRECTORY` with the path to your newly created certs directory.

e.g.

`export CERTS_DIRECTORY=/home/ubuntu/certs`

### Pull the latest docker image for `rcos/venue`

`docker pull rcos/venue:rpi`

### 

# Updating Venue