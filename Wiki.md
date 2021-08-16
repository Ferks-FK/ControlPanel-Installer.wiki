## **Hello, welcome to the ControlPanel.gg-Installer WIKI**

### Important Information

- Before using this installation script, you must have the [Pterodactyl](https://github.com/pterodactyl/panel) panel Installed on the same machine, if you don't, you will have some problems with this script.
- Please note that this script was recently written using **Ubuntu 20.04 LTS** as a test, if you use another Linux distribution, test the script, and report if there are any problems.


### Before running this script

Go to your Pterodactyl Panel, in the administration menu, click on `Application API`, and create a new API with all permissions to be used later.

### Example
![API IMAGE](https://github.com/Ferks-FK/ControlPanel.gg-Installer/blob/main/wiki-Images/api.png)


- At the end of the panel installation, you can run the following command `nano /var/www/dashboard/.env` you will search for `PTERODACTYL_TOKEN=` 
and finally, put the generated API at the beginning of the tutorial in this command.

- If you want to set up an **Email**, **Discord Auth** or **ReCAPTCHA** server, see the [Official Tutorials](https://controlpanel.gg/docs/Installation/additional-configuration).