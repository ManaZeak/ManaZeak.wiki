ManaZeak shall be installed on a Linux distribution with the following packages installed (refer to your distribution package manager for installation):

``docker``
``docker-compose``
``npm``

Once dependencies requirements are met, clone the project to your machine and init the ManaZeak app:

``git clone https://github.com/Squadella/ManaZeak``

``cd ManaZeak``

`` ./mzk.sh init``

This will prompt you a wizard, to fill the database path and the library root path. Then you can run the app:

``./mzk.sh dev`` or ``./mkz.sh prod``

Finally, if everything is OK with [Docker](https://github.com/docker) and with [Webpack](https://github.com/webpack/webpack), grab a browser and go to [127.0.0.1/](127.0.0.1/)

The first user that will sign in into the app will be the app administrator. When the first user log in ManaZeak, he will be ask to create a library. 

When declaring your libraries, prefix your path with ```/library/``` since ``/library/`` is equal to the path you gave in the ``./mzk.sh init`` wizard. Those declared libraries will be declared for every user in the app.

However, if not everything went as expected, you might check the [Troubleshooting](https://github.com/Squadella/ManaZeak/wiki/Troubleshooting) entry to get some help.

## ManaZeak script options

```
#  ./mzk.sh init : Run the initialisation wizard
#  ./mzk.sh build : Build ManaZeak
#
#  ./mzk.sh dev : Run a dev environment
#  ./mzk.sh debug : Run a dev environment with frontend debug info
#  ./mzk.sh prod : Run a production environment
#
#  ./mzk.sh stop : Stop ManaZeak application
#  ./mzk.sh clean : Remove ManaZeak containers
#  ./mzk.sh repy : Run the manazeak container in interactive mode
#
#  ./mzk.sh doc : Generates both the Python and JavaScript documentations
#  ./mzk.sh test : Run all unit tests
#  ./mzk.sh sonar-scanner xxx: Perform a sonare-scanner on the folder. Require an API key (xxx) as second parameter
#
#  ./mzk.sh --help : Display the script usage  (or -h)
#  ./mzk.sh --version : Display the version number (or -v)
```