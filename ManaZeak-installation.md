#### Dependencies

To install, refer to your distribution package manager.

- ```docker```
- ```docker-compose```
- ```npm```

#### Installation


In order to make an instance work, run the following commands on a Linux system :
- ```$ git clone https://github.com/Squadella/ManaZeak```
- ```$ cd ManaZeak; cp docker-compose.yml.example docker-compose.yml```

Open the newly created  ```docker-compose.yml``` and replace all ```/PATH/TO/LIBRARY``` inside it with the path of your musical collection root directory (absolute path). Also, replace ``/PATH/TO/DB_DATA`` with the path you want ManaZeak to save its database in (absolute path, please don't ``./db_data``). Then keep going with :

- ```$ ./mzk.sh init``` (This may take a while, go grab some coffee...)
- ``$ ./mzk.sh dev`` or ``$ ./mzk.sh prod``

You can now check that all containers have been launched correctly by using :
- ```$ docker ps -a```

If everything is OK with [Docker](https://github.com/docker) and with [Webpack](https://github.com/webpack/webpack), grab a browser and go to [127.0.0.1/](127.0.0.1/) (or a production address, but keep in mind that this is an experimental  software).

#### Setup
- You can now create an user : it will be an admin acount.
- You have to declare your libraries from this admin acount.
- It's cooked, go check the admin panel to tune the app!

**NB**: *When declaring your libraries in ManaZeak, don't forget to prefix your path with ```/library/```. Those declared libraries will be declared for every user (already registered or new ones) in the app.*