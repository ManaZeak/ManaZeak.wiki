The `mzk.sh` script can be found at the root of ManaZeak, and abstracts a few common commands that are useful. Here is the description of them.

## `mzk.sh init`
This command will ask the user several absolute path, that are required for ManaZeak to perfectly run. It will put those path into the `docker-compose.yml` file.

## `mzk.sh build`
Build will create log files and will also will build the docker containers according to settings that are in `docker-composer.yml`. Finally, it will install all npm dependencies.

## `mzk.sh dev`
This command will compile front assets in development mode (ie not minified). It will also lauch all dockers from the `docker-compose.yml` file.

## `mzk.sh debug`
This command will compile front assets in debug mode. It will also lauch all dockers from the `docker-compose.yml` file.

## `mzk.sh prod`
This command will compile front assets in production mode (ie minified). It will also lauch all dockers from the `docker-compose.yml` file.

## `mzk.sh stop`
This command will stop all containers associated with ManaZeak.

## `mzk.sh clean`
This command will remove docker container (it will not remove images, please do it manually).

## `mzk.sh repy`
Repy will restart the app container, while tailing its logs into the cmd output.

## `mzk.sh gen-translation`
Generate the django translation template file (`.po`) so you can translate keys in HTML templates.

## `mzk.sh compile-translation`
Compile `.po` files into `.mo` files to make translation active for django.

## `mzk.sh doc`
Ths command will generate the JavaScript documentation (`jsDoc`) and will generate the Python documentation.(`Doxygen`).

## `mzk.sh cleandoc`
This command will remove all existing documentation from the repository.

## `mzk.sh test`
This command will run the unit tests (front only so far).

## `mzk.sh plugin [install/uninstall/update] <plugin-name>`
Manage a given plugin on the ManaZeak instance. See [plugin entry](https://github.com/ManaZeak/ManaZeak/wiki/%5BADM%5D-Plugins) for further information and the list of supported plugins.

## `mzk.sh gource`
This command will display the repository gource (it require `gource` to be installed on your system).

## `mzk.sh sonar-scanner *your_api_token*`
This command will perform a sonar-scanner on the repository to check its quality value.