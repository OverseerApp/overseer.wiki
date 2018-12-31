## Manual Update Process

The recommended steps to update are as follows.

1.  Run the command `sudo service overseer stop` **NOTE: Only Applies when updating from 1.0.0 and above**
2.  Rename the existing `overseer` directory to `overseer_old`
3.  Extract the archive with should create a new overseer directory
4.  Copy the `overseer.db` file from `overseer_old` to `overseer`. **NOTE: Only applies to the Overseer Daemon**
5.  Delete the `overseer_old` directory.
6.  Run the command `sudo service overseer start`. **NOTE: Only Applies when updating from 1.0.0 and above**

## Updating To Version 1.0.0

The shape of the data changed with version 1.0.0, which is a breaking change. However, version 1.0.0 added support for data migrations on initial launch after an update. For this to work make sure that the `overseer.db` file is in the overseer directory before running the application. 

The update process will attempt to connect to existing machines to gather information on the initial update, so make sure all machines are online and accessible before starting the service.

### Migrating from crontab to a service

#### Remove the crontab configuration
If you are hosting Overseer on linux and used the `sudo crontab -e` to configure it to run at startup it is recommended to run the `sudo crontab -e` command again, remove line for Overseer, and reboot the device before updating. 

#### Relocate the database file
When using crontab to start Overseer the working directory was not the overseer directory, so the overseer.db file will either exist in the home directory for the default user, typically `/home/pi` on Raspbian/Octopi, or in the `/etc/` directory. Please move the file to the overseer directory before starting the service to migrate any existing data.

#### Setup a service
There are currently 2 versions of the Overseer daemon, the [.Net Framework with Mono](https://github.com/michaelfdeberry/overseer/wiki/Overseer-Daemon-%28Mono%29) and the [.Net Core](
https://github.com/michaelfdeberry/overseer/wiki/Overseer-Daemon-%28.Net-Core%29). Please review the referenced documentation to configure the service.
