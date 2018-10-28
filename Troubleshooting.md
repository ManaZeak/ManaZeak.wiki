Depending on your configuration, ManaZeak can start improperly. If such a situation happen, try first to run ``docker ps -a`` to see if all containers are running. See also the ![ManaZeak usage](https://github.com/Squadella/ManaZeak/wiki/ManaZeak-usage) entry for more commands.


## Problem loading page

If you browser is unable to connect, this means the nginx docker container isn't working properly.

Try to run ``docker start manazeak_nginx`` to fix this.

## 502 Error on 127.0.0.1/

If you get a 502 error when reaching 127.0.0.1/, run ``./mzk.sh repy`` to restart the app.

If the problem persists, try to restart the nginx docker using: ``docker restart manazeak_nginx``.