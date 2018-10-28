Depending on your configuration, ManaZeak can start improperly. If such a situation happen, try first to run ``docker ps -a`` to see if all containers are running.



## 502 Error on 127.0.0.1/

This means the nginx docker container isn't working properly.

Try to run ``docker start manazeak_nginx``.

If the problem persists, try to run ``./mzk.sh repy`` to restart the app and make the migration if needed, then start again the nginx container.