The Overseer Daemon is the web server application for the Overseer web application. 

### Introduction 

Setting up the Overseer Daemon requires some manual configuration no matter the selected platform, and is considered an advanced use case. If you are not comfortable performing these actions it's recommended that you use the stand alone web application.

The Overseer web application is only accessible by the host device by default. To make the application accessible to other devices on the network a reverse proxy must be configured. 

See the **"Reverse Proxy Setup"** section below for more information.

**WARNING:** It is strongly recommended that you do not make the Overseer web application accessible outside of your local network. 

### Hosting as Linux Service

#### Automated Installation

A script has been created to simplify the initial install. This will install to into a directory named overseer relative to the current directory.

1. Download

    `wget https://github.com/michaelfdeberry/overseer/releases/download/1.0.1/overseer-linux-armv6.sh`

1. Execute

    `chmod 744 ./overseer-linux-armv6.sh && sudo ./overseer-linux-armv6.sh`

#### Manual Installation

The automated installation outline above performs the steps outlined below. However, step by step instructions are provided in case some adjustment is need for your specific configuration.

1.  Ensure the system is up-to-date.
    
    `sudo apt-get update`

1.  Install the required prerequisites by executing each of the following line

    ```
    sudo apt install apt-transport-https dirmngr
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
    echo "deb https://download.mono-project.com/repo/debian stable-raspbianstretch main" | sudo tee /etc/apt/sources.list.d/mono-official-stable.list
    sudo apt update
    sudo apt-get install mono-complete
    ```

1.  Download the archive for the latest version 

    `wget https://github.com/michaelfdeberry/overseer/releases/download/1.0.1/overseer-linux-armv6.zip`

1.  Extract the archive 

    `unzip overseer-linux-armv6.zip`

1.  Open nano to create the service file

    `sudo nano /lib/systemd/system/overseer.service`

    Paste the following into the nano editor

    ````
    [Unit] 
    Description=Overseer Daemon 

    [Service] 
    Restart=on-failure
    WorkingDirectory=/home/pi/overseer
    ExecStart=/usr/bin/mono /home/pi/overseer/Overseer.exe
    ExecReload=/bin/kill -HUP $MAINPID 
    KillSignal=SIGINT 

    [Install] 
    WantedBy=multi-user.target
    ````

    Hit ctrl+x to save the changes, press y when prompted to create the file.

1.  Enable the service

    `sudo systemctl enable overseer`

1.  Start the service

    `sudo service overseer start`

### Hosting On Octopi 

It is possible to host Overseer on an Octopi instance alongside Octoprint. However, this is only recommended for higher end multi-core devices such as the Raspberry Pi 3 family of devices. 

To install Overseer on Octopi instance follow the instructions in **"Hosting as Linux Service"** section above.

The instructions below for configuring HAProxy for use with Overseer can followed with a few caveats.

1. Skip step 1 as HAProxy will already be installed.

2. The ports in the examples below will be in use on Octopi. The recommend port for this use case is 9001, making Overseer available at `http://<OCTOPI_IP_ADDRESS>:9001/`

### Hosting On Other Platforms

The recommended way to add Overseer Daemon to your network is hosting it on a Raspberry Pi or similar device. However, it can run on any platform that supports .Net Framework or Mono. 

#### .Net Framework (Windows)

Ensure .Net Framework version 4.7 or higher is installed. Launch the application by double clicking on the Overseer.exe file.

#### Mono (Linux, macOS)

Ensure the latest version of Mono for your platform is installed. Launch the application from a terminal with the following command.

`mono Overseer.exe`

#### Remarks

Starting the application using the methods outlined above will run the application in the foreground. If there is enough demand additional documentation, scripts, and/or services may be provided. 

### Reverse Proxy Setup

To make the Overseer web application accessible outside of the host device a reverse proxy is required. There are many different reverse proxy servers available with potentially endless configuration options. 

Two basic examples are provided below one using [NGINX](https://www.nginx.com/), and one using [HAProxy](https://www.haproxy.org/). However, both examples are only the bare minimum of what is required to get the reverse proxy functional. Please refer to the documentation for your reverse proxy of choice for more advanced configuration. 

#### NGINX

1.  Install NGINX

    `sudo apt-get install nginx`   

1.  Open the configuration file
    
    `sudo nano /etc/nginx/sites-available/default` 

1.  Replace the contents of the file with the configuration below.
  
    ````
    server {
        listen                      80;
    
        location / {
            proxy_pass              http://localhost:9000;
            proxy_http_version      1.1;
            proxy_cache_bypass      $http_upgrade;        
            proxy_set_header        Upgrade $http_upgrade;
            proxy_set_header        Connection keep-alive;
            proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header        X-Forwarded-Proto $scheme;
        }
    }
    ````

1. Restart NGINX
    
    `sudo service nginx restart`

This configuration will listen for incoming traffic on the default http port, port 80, and will be available at either `http://<DEVICE_HOST_NAME>/` or `http://<DEVICE_IP_ADDRESS>/`.

In cases where port 80 is not available the configuration can be changed to listen on another port. For example, to access the site by either `http://<DEVICE_HOST_NAME>:8080/` or `http://<DEVICE_IP_ADDRESS>:8080/` change the line `listen 80;` to `listen 8080;`.

#### HAProxy

1.  Install HAProxy

    `sudo apt-get install haproxy`   

1.  Open the configuration file
    
    `sudo nano /etc/haproxy/haproxy.cfg` 

1.  Append the configuration below to the bottom of the file
  
    ````    
    frontend overseer-public
            bind *:80 v4v6
            use_backend overseer

    backend overseer
            http-request set-header Host "localhost"
            server overseer1 localhost:9000

    ````

1.  Restart HAProxy

    `sudo service haproxy restart`

This configuration will listen for incoming traffic on the default http port, port 80, and will be available at either `http://<DEVICE_HOST_NAME>/` or `http://<DEVICE_IP_ADDRESS>/`.

In cases where port 80 is not available the configuration can be changed to listen on another port. For example, to access the site by either `http://<DEVICE_HOST_NAME>:8080/` or `http://<DEVICE_IP_ADDRESS>:8080/` change the line `bind *:80 v4v6` in the `overseer-public` section to `bind *:8080 v4v6`.