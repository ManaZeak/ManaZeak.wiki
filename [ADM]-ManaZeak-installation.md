*Disclaimer*: This project has been developped on Linux systems ; we strongly recommend to use a linux operating system for an easy installation, either for development or production. On production environment, it is recommended to use a Debian distribution for better stability.

Ensure the following packages are installed on the system (refer to your distribution package manager):

- ``docker``
- ``docker-compose``
- ``npm``

Once package dependencies are installed, add your user to the docker group:

``# sudo usermod -aG docker $USER``

# ManaZeak up and running

Clone the source code repository:

``$ git clone https://github.com/ManaZeak/ManaZeak && cd ManaZeak/``

Duplicate the `.env.example` file into an `.env` file that you then modify:

- `DB_DATA`, the path where to store the ManaZeak database files
- `DB_PASSWORD`, the database root password
- `LIBRARY_PATH`, the path to the audio files (see the [naming convention](https://github.com/ManaZeak/ManaZeak/wiki/%5BADM%5D-Naming-convention))
- `RESOURCES_PATH`, the path which lead to artists profile pics, genre images and label logos
- `BACK_TARGET`, the backend app target, let it be `app`

Save the edited `.env` file and build the app:

``$ docker-compose build``
``$ docker-compose up -d``

At this point, you can check the state of all the docker containers using `$ docker ps -a`. If all containers are up and running, the last thing to do is to build the frontend assets, using:

``$ npm run dev``

or

``npm run prod``

Finally, if everything is OK with [Docker](https://github.com/docker) and with [Webpack](https://github.com/webpack/webpack), grab a browser and go to [127.0.0.1/](127.0.0.1/)

By default, the root user of this instance is `JESUS`, with `JESUS` as a password*.

*Changing this password on a production environment may be a good idea.

# [Troubleshooting](https://github.com/ManaZeak/ManaZeak/wiki/Troubleshooting)

See associated wiki entry.