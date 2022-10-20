## *Prerequisite*

*Have you read the [features list](https://github.com/ManaZeak/ManaZeak/wiki/%5BADM%5D-Features-list) to know how ManaZeak works and how to prepare your data to experience the best?*

As ManaZeak is a website, you must have both a server, with a Debian distribution installed on and a domain name, with a proper DNS record to match the server IP adress, so you can either reach the server in a web browser and using `ssh`. This machine will be referenced as **SERVER** in the following article.

You also need another machine that contains your audio library, with files named and tagged according to the [audio naming convention](https://github.com/ManaZeak/ManaZeak/wiki/%5BPRJ%5D-Audio-Naming-convention). On this machine, ensure [SyncThing](https://github.com/syncthing/syncthing) is installed. Then, start [SyncThing](https://github.com/syncthing/syncthing) and click on the *Add Folder* button in the GUI, and set the label/path of your audio library folder, so you're able to sync those audio files with the **SERVER** automatically, without the need of a FTP interface. This machine will be referenced as **LOCAL** in the following article.

In the following article, we assume that you own `mydomain.org` and demonstrate how to install ManaZeak on a production environment (even if we strongly discourage to host a production instance yet), aka **SERVER**. For development use, refer to this [article](https://github.com/ManaZeak/ManaZeak/wiki/%5BDEV%5D-Local-environment).

## Preparing the server

Remotely connect to the **SERVER** and install `nginx`, `docker`, `docker-compose` and `npm` on it. When those requirements are met, add your user to the docker group (`sudo usermod -aG docker $USER`).

Configure the nginx's `sites-enabled` so it contains the two following entries, to expose both ManaZeak and its SyncThing instance :

```Nginx
# /etc/nginx/sites-enabled/

# Expose ManaZeak on mydomain.org
# Ensure you've created a DNS record for it on your domain
server {
    server_name mydomain.org;
    location / {
        proxy_pass http://127.0.0.1:8080/;
    }
}
# Expose the associated SyncThing instance on syncthing.mydomain.org
# You must create a DNS record for this subdomain as well
server {
    server_name syncthing.mydomain.org;
    location / {
        proxy_pass http://127.0.0.1:8384/;
    }
}
```

On the **SERVER**, prepare one folder for the repository, another for its database, another for the audio files and a last one for the library assets. The location doesn't really matter but avoid to put the database folder in the source code folder, as well as `audio/` and `assets/`. Here is an example folder structure, in `/home/foobar/`, that we'll use along this article:

```
manazeak/
    assets/
    audio/
    database/
    logs/
    source/
```

Clone the [ManaZeak](https://github.com/ManaZeak/ManaZeak) repository in the `source/` folder you've created to fetch the source code. The **SERVER** is now ready for ManaZeak to install itself.

## Installing ManaZeak

The repository provides a bash script for administator operations. To create an instance, `cd` in the `source/` folder and execute `mzk.sh --install` and fill all the required information ManaZeak needs:

- `DB_DATA` leading to the `database/` folder ;
- `DB_PASSWORD` with a strong password ;
- `LIBRARY_PATH` leading to the `audio/` folder ;
- `ASSETS_PATH` leading to the `assets/` folder, external assets (artist picture, genre image etc) ;
- `RESOURCES_PATH` leading to the `source/` folder, internal assets (image thumbs etc) ;
- `LOGS_PATH` leading to the `logs/` folder ;

You can now start ManaZeak, using `mzk.sh --start prod`. For more information about this administrator script, check the [mzk.sh script](https://github.com/ManaZeak/ManaZeak/wiki/%5BADM%5D-Script-mzk.sh) entry of the wiki.

## Loading the audio library

At this point, ManaZeak is running, but has no audio file to scan. Start SyncThing on **LOCAL** which will open a browser tab, and open `syncthing.mydomain.com` in another tab. It is highly recommended that you set a username and a password to access the **SERVER**'s SyncThing GUI, as it contains critical information about your audio library. As for the database password, choose a strong and different one.

In the **LOCAL** GUI, click on *Add Remote Device*, and paste the **SERVER** SyncThing ID into the appropriated modal field. Then go in the *Sharing* tab of that modal, and check the shared audio library folder you've made in *prerequisite*.

Now, in the **SERVER** GUI, wait a few minutes to see the invitation to link **LOCAL** to **SERVER**. Accept it, and wait again for the **SERVER** GUI to display the invitation to share the audio library folder. Accept it, and fill the folder path with the one that leads to `audio/`.

You can leave your machines for a few times (depending on your audio library size and internet connection) so they can synchronize the shared folder. When those machines are *Up to Date*, it means that all the audio library is both on the **SERVER** and the **LOCAL** machine. You're now almost ready to start using ManaZeak.

## Scanning the audio library

Open a web browser at `mydomain.org`, and in the login page, use *JESUS* as username, and *admin* as password. It is the super user of the instance, so the first thing you need to do, is to go in the **Menu > User Profile** page, so you can change the super user password. As for databse and SyncThing **SERVER** GUI, choose a strong and different one.

Now that it's done, go in the **Menu > Administration** page, in the **Library** tab, in order to perform a scan on the audio library freshly downloaded. This operation may take a while depending on your **SERVER** configuration, and the amount of files you have. The user interface will be partially available during this operation, to avoid any ungraceful bug.

When the scan is done, you'll be able to browse the audio library straight into the ManaZeak interface. You're now good to go, and invite user!

## Inviting user

While still logged in with **JESUS**, go in the **Menu > User Profile** page. In this page, you have a field with an invitation code; this code is required when registering a new user, to avoid publicness of your audio library. This code change each time a new user consumes it to ensure they are not reusable. The user which consumed it will become your godchild.

Share this invitation code as a text, or use the quick link button to generate an url that will autofill the invitation field of the registration page.

Because ManaZeak is meant to be used by your closed friends, this system allows a maximum depth of 3 from **JESUS**. Meaning that users that are **JESUS**'s godchild, or users that have as godfather, one of **JESUS**'s godchild will have an invitation code in their User Profile page. Otherwise, they wont be allowed to invite anyone to the instance. If however, you want to modify this depth, modify the value in the `/back/src/main/resources/application.properties` file, then rebuild the instance.

---

If for any reasons, you encounter an issue in the previous states, check the [troubleshooting](https://github.com/ManaZeak/ManaZeak/wiki/%5BADM%5D-Troubleshooting) wiki article to see those issues can be easily corrected. Feel free to contact [support@manazeak.org](support@manazeak.org) if this article doesn't help you go through the installation process.