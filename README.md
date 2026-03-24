# V-Server Setup Guide

This README documents the step-by-step setup of a V-Server. The goal is to establish secure SSH access using key-based authentication, install and configure the NGINX web server, and correctly set up Git and GitHub integration.

---

## Prerequisites

* Local computer with SSH (macOS / Linux / Windows with WSL)
* Access to a V-Server (Linux, e.g. Ubuntu)
* A user account on the server (non-root)
* GitHub account

---

## Table of contents

1. [Generate an SSH key locally](#1-generate-an-ssh-key-locally)
2. [Add the public key to the server](#2-add-the-public-key-to-the-server)
3. [Test SSH key login](#3-test-ssh-key-login)
4. [Disable password-based login](#4-disable-password-based-login)
5. [NGINX install](#5-nginx-install)
6. [Testing the reachability of the Web Server and configuration](#6-testing-the-reachability-of-the-web-server-and-configuration)

---

## 1. Generate an SSH key locally

> [!WARNING] 
> The SSH key pair used to access the server must be generated **on the local machine**, not on the server.

```bash
ssh-keygen -t ed25519
```

* Storage location: default (`~/.ssh/id_ed25519`)
* Passphrase: recommended

---

## 2. Add the public key to the server

The public key must be added to the user's `authorized_keys` file on the server.

```bash
ssh-copy-id -i `~/.ssh/id_ed25519`(or your custom location) <user>@<server_ip>
```

Verify permissions:

```bash
cat ~/.ssh/authorized_keys
```

---

## 3. Test SSH key login

```bash
ssh <user>@<server_ip>
```

---

## 4. Disable password-based login

> [!WARNING]
> Only perform this step after verifying that SSH key login works correctly.

### Edit SSH configuration

```bash
sudo nano /etc/ssh/sshd_config
```

Ensure the following settings are present:

```conf
PasswordAuthentication no
PubkeyAuthentication yes
```

Restart the SSH service:

```bash
sudo systemctl restart ssh.service
```
---

## 5. NGINX install

First of all you need to update the repositories on the server

```bash
sudo apt update
```

After the update you can install NGINX

```bash
sudo apt install nginx -y
```

Check if NGINX started

```bash
systemctl status nginx.service
```
---

## 6. Testing the reachability of the Web Server and configuration

> [!NOTE]
> Go to your browser and enter the IP Address of your server. If it is successfull you need to see now the welcome page of nginx.

### After the configuration of the Webserver

After installing and testing the webserver, you now want to configure it to render an alternative `index.html` instead of the default `nginx` start page.

Follow these steps to reconfigure the ngnx installation on your cloud vm:

1. create a new file `alternate-index.html` in the location `/var/www/alternatives/`
    - Ensure this directory exists by running `ls /var/www/alternatives`
    - Create the directory if it does not yet exist with: `mkdir /var/www/alternatives/`

2. add a configuration for the enabled sites for nginx under `/etc/nginx/sites-enabled/`, named `alternatives`
    - run `sudo nano /etc/nginx/sites-enabled/alternatives`
    - add the configuration below: 
    ```bash
    server {
        listen 8081;
        listen [::]:8081;

        root /var/www/alternatives;
        index alternate-index.html;

        location / {
                try_files $uri $uri/ =404;
        }
    }
    ```
    3. Create the `alternate-index.html` file using `sudo nano /var/www/alternatives/alternate-index.html` and put this example html:
    ```html
    <!doctype html>
    <html>
    <head>
        <meta charset="utf-8">
        <title>Hello, Nginx!</title>
    </head>
    <body>
        <h1>Hello, Nginx!</h1>
        <p>I have just configured our Nginx web server on Ubuntu Server!</p>
    </body>
    </html>
    ```
    save and exit the editor.

    4. Restart the `nginx` service with: `sudo service nginx restart`
        - Open your browser with `<your_ip>:8081` to see your configured alternative start page for the ngnx webserver.

    ## Git and GitHub configuration

    1. Check if git is already installed by checking its version `git --version`. If you don't see your git version you can install git using following command:

    ```bash
    sudo apt install git -y
    ```

    2. Set the Git User & Email 

    Global

    ```bash
    git config --global user.name "<your username>"
    git config --global user.email "<your_email@example.com>@<your email address>"
    ```

    Check:

    ```bash
    git config --global --list
    ```
    3. Generate SSH-Key 

    - Generate SSH-Key analog to the first step but this time on the server.
    - Copy the public SSH-Key and go to `GitHub → Settings → SSH and GPG keys → New SSH key`, paste it there and save.

    4. Test GitHub connection

    ```bash
    ssh -T git@github.com
    ```

    Expected response:

    ```bash
    Hi <github-username>! You've successfully authenticated, but GitHub does not provide shell access.
    ```


