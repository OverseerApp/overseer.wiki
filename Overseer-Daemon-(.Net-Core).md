# Overseer Daemon (.Net Core)

The Overseer Daemon is the host application for the Overseer web application. 

### Introduction 

Setting up the Overseer Daemon requires some manual configuration no matter the selected platform, and is considered an advanced use case. If you are not comfortable performing these actions it's recommended that you use the stand alone web application.

The Overseer web application is only accessible by the host device by default. To make the application accessible to other devices on the network a reverse proxy must be configured. 

See the **"Reverse Proxy Setup"** section below for more information.

**WARNING:** It is strongly recommended that you do not make the Overseer web application accessible outside of your local network. 

### Hosting On ARM Based Computers Running Linux

The contents of the overseer zip archive should work on any single-board computer with an ARMv7, or better, processor running a Debian based Linux distro. This includes some devices from Raspberry Pi, Orange Pi, Beagle Bone, etc.

#### Automated Installation

A script has been created to simplify the initial install. This will install to into a directory named overseer relative to the current directory.

1. Download

    `wget https://github.com/michaelfdeberry/overseer/releases/download/1.0.0/overseer-linux-armv7.sh`

1. Execute

    `chmod 744 ./overseer-linux-armv7.sh && sudo ./overseer-linux-armv7.sh`

#### Manual Installation

The automated installation outline above performs the steps outlined below. However, step by step instructions are provided in case some adjustment is need for your specific configuration.

1.  Ensure the system is up-to-date.
    
    `sudo apt-get update`

1.  Install the required prerequisites.

    `sudo apt-get install curl libunwind8 gettext apt-transport-https`

1.  Download the archive for the latest version 

    `wget https://github.com/michaelfdeberry/overseer/releases/download/1.0.0/overseer-linux-armv7.zip`

1.  Extract the archive 

    `unzip overseer-linux-armv7.zip`

1.  Change the permission of the executable

    `chmod 744 ./overseer/Overseer.Daemon`

1.  Open nano to create the service file

    `sudo nano /lib/systemd/system/overseer.service`

    Paste the following into the nano editor

    ````
    [Unit] 
    Description=Overseer Daemon 

    [Service] 
    Restart=on-failure
    WorkingDirectory=/home/pi/overseer
    ExecStart=/home/pi/overseer/Overseer.Daemon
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

To install Overseer on Octopi instance follow the instructions in **"Hosing On ARM Based Computers Running Linux"** section above.

The instructions below for configuring HAProxy for use with Overseer can followed with a few caveats.

1. Skip step 1 as HAProxy will already be installed.

2. The ports in the examples below will be in use on Octopi. The recommend port for this use case is 9001, making Overseer available at `http://<OCTOPI_IP_ADDRESS>:9001/`

### Hosting On Other Platforms

The recommended way to add Overseer Daemon to your network is hosting it on a Raspberry Pi or similar device. However, it can run on any platform that supports .Net Core. 

The multi-platform build is available in the overseer.xplat.zip archive in the release section. It requires .Net Core version 2.1 or higher to be installed on the system.

Once extracted launch the Overseer Daemon from a command line using the command:

`dotnet Overseer.Daemon.dll`

The web application will be available at `http://localhost:9000/`

Please refer to the following documentation to learn how to install .Net Core for your platform. 

[Linux](https://docs.microsoft.com/en-us/dotnet/core/linux-prerequisites?tabs=netcore21) - 
[MacOS](https://docs.microsoft.com/en-us/dotnet/core/macos-prerequisites?tabs=netcore2x) - 
[Windows](https://docs.microsoft.com/en-us/dotnet/core/windows-prerequisites?tabs=netcore21)

As mentioned, this will only be accessible to the local device. Please refer to the ["Hosting and Deployment"](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/?view=aspnetcore-2.1&tabs=aspnetcore2x) documentation to find the hosting solution that best fits your specific needs.

### Reverse Proxy Setup

To make the Overseer web application accessible outside of the host device a reverse proxy is required. There are many different reverse proxy servers available with potentially endless configuration options. 

Two basic examples are provided below one using [NGINX](https://www.nginx.com/), and one using [HAProxy](https://www.haproxy.org/). However, both examples are only the bare minimum of what is required to get the reverse proxy functional. Please refer to the documentation for your reverse proxy of choice for more advanced configuration. 

#### NGINX

1.  Install NGINX

    `sudo apt-get nginx`   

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
            proxy_set_header        Host $host;
        }
    }
    ````

1. Restart NGINX
    
    `sudo service nginx restart`

This configuration will listen for incoming traffic on the default http port, port 80, and will be available at either `http://<DEVICE_HOST_NAME>/` or `http://<DEVICE_IP_ADDRESS>/`.

In cases where port 80 is not available the configuration can be changed to listen on another port. For example, to access the site by either `http://<DEVICE_HOST_NAME>:8080/` or `http://<DEVICE_IP_ADDRESS>:8080/` change the line `listen 80;` to `listen 8080;`.

#### HAProxy

1.  Install HAProxy

    `sudo apt-get haproxy`   

1.  Open the configuration file
    
    `sudo nano /etc/haproxy/haproxy.cfg` 

1.  Append the configuration below to the bottom of the file
  
    ````    
    frontend overseer-public
            bind *:80 v4v6
            use_backend overseer

    backend overseer
            server overseer1 localhost:9000

    ````

1.  Restart HAProxy

    `sudo service haproxy restart`

This configuration will listen for incoming traffic on the default http port, port 80, and will be available at either `http://<DEVICE_HOST_NAME>/` or `http://<DEVICE_IP_ADDRESS>/`.

In cases where port 80 is not available the configuration can be changed to listen on another port. For example, to access the site by either `http://<DEVICE_HOST_NAME>:8080/` or `http://<DEVICE_IP_ADDRESS>:8080/` change the line `bind *:80 v4v6` in the `overseer-public` section to `bind *:8080 v4v6`.