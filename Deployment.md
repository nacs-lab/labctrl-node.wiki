# Installation

The project installs all the files that's needed to run the server, including all the files for the website and the system configure files to create the necessary user and directories.

The project should be installed as a package. On a Debian based system, this can be accomplished simply by running `cpack .` after running `make deploy` in the build directory. Note that due to the multiarch directory structure on Debian, a few directories needs to be specified manually. The following command should be a good reference.

```sh
cmake .. -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Release \
    -DSYSTEMD_TMPFILES_DIR='/usr/lib/tmpfiles.d' \
    -DSYSTEMD_SERVICE_DIR='/usr/lib/systemd/system' \
    -DSYSTEMD_SYSUSERS_DIR='/usr/lib/sysusers.d'
```

Before the website can run, the user and the working directory must be created. This can be accomplished either by running `systemd-sysusers` and `systemd-tmpfiles` or by rebooting the system.
Starting the website and making it start automatically on startup can be done using

```sh
# systemctl start labctrl-node # Start now
# systemctl enable labctrl-node # Auto start on boot
```

# Configure

The main configure file is located at `/srv/labctrl/conf/production.yml`.

## Email

The website use email for password reset, email verification and invitation.
The following config should work with a default postfix installation on ubuntu.

```
email:
  account:
    host: localhost
    port: 25
    tls: { rejectUnauthorized: false }
```

## Trust IP range

We would like access from inside the lab to not require login, this is configured using the `trust_ips` in the configure file.

# NGNIX reverse proxy

We use NGINX as reverse proxy to suport HTTPS and automatic redirection.
The `trust_proxy` setting should be set to `true` in the configure file so that our server can get the correct source IP address. The repo includes an [example config file](https://github.com/nacs-lab/labctrl-node/blob/a103bdc9b9d6487868cf78533e0853b7c2ed44ba/data/labctrl-node.nginx). The server name needs to be changed to match the domain name used for the server. The file should be copied to `/etc/nginx/site-available` and then symlink to `/etc/nginx/site-enabled`.

# HTTPS

The simplest way to get HTTPS on our website is to use letscript. There are plenty of document to show how this works, e.g. [here](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-20-04). As a brief summary, the steps are

1. Install certboot

    ```sh
    # apt install certbot python3-certbot-nginx
    ```

2. Obtain the certificate

    ```sh
    # certbot --nginx
    ```

    The script should automatically pick up the site names from the enabled websites. Note that public port forwarding needs to be setup before this step since the remote server needs to access our server in this step.

3. Verify or enable auto-renewal

    ```
    # systemctl status certbot.timer # or systemctl enable certbot.timer
    ```

# Admin user

An admin account needs to be created before other accounts can be added using the web interface.
This can be done using the `create_admin` script under `/src/labctrl`.