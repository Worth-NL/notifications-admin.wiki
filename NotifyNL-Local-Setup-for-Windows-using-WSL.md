# NotifyNL local setup on Windows with WSL and Ubuntu

This guide was largely based on the first version made by Ernout, [which can be found on the google drive](https://docs.google.com/document/d/1w5GA5tx1vqUuEml0SpN-ykXffJRWOxO7kFLaiZRMS24/edit?pli=1)

This guide was written with Windows end-users in mind, but should largely work for Linux users as well, as the bulk of the work happens in Windows Subsystem for Linux anyway. If your main os is Ubuntu already, skip to step 2.1

In case you are wondering why not simply run the app in Windows itself: while it's probably possible to do so, developing Python projects on Windows is usually just a hassle to avoid. With WSL we can benefit from the unix-native design of a lot of components that are being used by Notify and connect to them through Windows tools like Docker and Visual Studio Code.

### 1. Setting up WSL for Windows** (10 min):
1. This guide assumes you use [Terminal](https://apps.microsoft.com/store/detail/windows-terminal/9N0DX20HK701) for windows to connect to WSL. Install it through your favorite package manager, the Windows store, or the MSI package.
2. Open "Windows Features" (win key and type). Look for "Windows Subsystem for Linux" and check the box if necessary. A reboot may be required after this.
3. Open Terminal (win key "terminal"). This should open a PowerShell CLI for you. 
4. `wsl --list` 
to verify Windows Subsystem for Linux is working. You will see a list of installed distributions/packages. If this is your first time using WSL it will show you no active distros, but a link to the ms store. 
5. `wsl --update` 
to get the latest version of WSL. This is required to retrieve the latest WSL2 kernel needed for Ubuntu
6. `wsl --list --online` 
to see what current packages are really available and maintained by MS. 
7. This guide assumes you will be using Ubuntu 22.04 LTS so type \
`wsl --install -d Ubuntu-22.04`
You can try to use your own preferred distro instead, but this guide may not work for you in that case.
8. You should get prompted to enter a username and password for your user in Ubuntu. This is a new user with sudo rights. It's technically allowed to not use a password but considered bad practice so please do so.
9. Go to Terminal's setting by pressing the chevron next to the PowerShell tab(s) you have open and select the default shell to open to be your Ubuntu distribution and click 'save'.
10. Open a new terminal by clicking the '+' icon next to your PowerShell tab to open a CLI shell to Ubuntu. If this does not happen. wrow-wrow.. call me, maybe. 

### 2. Setting up the correct version of Python, AWS CLI tools, and PostgreSQL**
This part is hairy because the solution expects some very specific versions of certain packages in order to run. This is where using Linux comes in handy. One important concept to understand is that Python can be installed using different versions at the same time, and Ubuntu as an OS will be using one of those internally.
1. Check the current version of Python by typing \
`python --version`
This should result in telling you no version of Python is installed as such, or at least not linked to the Python CLI command.
2. `python3 --version`
should return '3.10.6' (or similar), which tells us Ubuntu came with this version of Python installed out of the box and will be using that for internal processes. We can leave this for now, uninstalling will not help, as Ubuntu will reinstall it whenever it needs to underwater anyway.
3. `sudo apt update`
This will prompt you for your user's password. It will remember for this CLI session after.
4. The notifyUK project is currently expecting us to run Python 3.9.x, but that won't be available on the usual package lists as it is an older version. Manually add the following PPA repository to the system by typing \
`sudo add-apt-repository ppa:deadsnakes/ppa` and hitting [enter] when prompted to do so.
5. Install Python 3.9 by running \
`sudo apt install python3.9 python3.9-distutils` and hitting Y when prompted to install python and the utilities for this older version
6. We now have two versions of Python installed, 3.10.x which came with the system, and 3.9.x. 3.10.x is bound to the python3 CLI command (whenever you type `python3` into the command line it will use that version). This is fine for us, as our repository uses the `python` command, so let's bind that to version 3.9.x by writing an alias. \ 
`sudo nano ~/.bashrc` to open the bash config file and navigate all the way to the bottom.
7. Add the alias `alias python='python3.9'` a comment to the document containing what we are trying to do and why so we will remember when we run into this why this magic is happening in this distro:
    ``` 
    # Added by Frank on 24/07/2023 to use python3.9 to be used for development
    # of NotifyNL which currently depends on this version
    alias python='python3.9' 
    ```
    CRTL + X and YES to save the file
8. restart your terminal to reload the bash config by typing `exit`. Either hit [enter] to start a new session or open up a new terminal altogether and \
`python --version`
This should now show version 3.1.x to be tied to the Python command. If not, check the above steps again.
9. Next we'll need pip, the Python package manager utility, but we'll need a specific version for this one too. Download the installation script for this version \
`curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py` and run it \
`python get-pip.py` to install pip. \
Verify the install \
`python -m pip --version` \
and make sure your version has "(python3.9)" at the end. 
10. Next we'll need the AWS CLI tools and add the correct keys to connect to our AWS account in order to be able to send notifications later: \
`curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"`
11. `apt-get update && sudo apt install unzip` to install Unzip and Run \
`unzip awscliv2.zip` to unzip the AWS package and \
`sudo ./aws/install` to install it. 
12. `aws configure` and enter \
AWS Access Key Id:     `xxx` \
aws_secret_access_key: `xxx` \
region: leave empty (hit [enter]) \
output: leave empty (hit [enter])
13. run \
`curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc|sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/postgresql.gpg` to add the gpg for PostgreSQL Package \
``sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" >> /etc/apt/sources.list.d/pgdg.list' `` to add the older PostgreSQL packages \
`sudo apt update` to update the package lists 
`sudo apt install postgresql-11` to install PostgreSQL v11 and net-tools
14. `ss -ntlp` \
This shows all services and ports listening for traffic. This should include a line including `127.0.0.1:5432`. This is the PostgreSQL db listening on port 5432. If it is not running, try \
`sudo systemctl postgresql start` 
15. PostgreSQL comes with a user 'postgres', we should give that user a password: \
`sudo su - postgres` to log in as the postgres user \
`psql -c "alter user postgres with password 'postgres'"` setting PostgreSQL password to 'postgres'. \
`createdb notify` to create an empty notify database \
`exit` log out of the PostgreSQL user.

### 3. Running the projects
1. We'll be running the solution using docker, so make sure you have docker-desktop installed in Windows. Use your favorite package manager [or download it here](https://www.docker.com/products/docker-desktop/). You may have to sign out of and sign in to Windows to have your user added to the docker for desktop users group. 
2. To edit code in the projects this guide assumes we'll be using vscode with the [wsl extension installed](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl). If necessary, install these.
3. Back in the Ubuntu CLI, run \
`git clone https://github.com/Worth-NL/notifications-api.git` and \
`git clone https://github.com/Worth-NL/notifications-admin.git` to clone the API and Admin projects.
4. `code notifications-api/ && code notifications-admin/` to open both projects in VS Code.
5. In the API project open `app/config.py` and find the line `NOTIFY_EMAIL_DOMAIN = "notify.tools"`. Comment it out and change it to `NOTIFY_EMAIL_DOMAIN = "gmail.com"`
6. In the root of both projects create a shell script named `environment.sh` and the following contents
    ```
    export NOTIFY_ENVIRONMENT='development'
    export SQLALCHEMY_DATABASE_URI='postgresql://postgres:postgres@host.docker.internal/notify'
    export MMG_API_KEY='MMG_API_KEY'
    export FIRETEXT_API_KEY='b5ag8nHnwdZ059oLajrCtxmw'
    export FIRETEXT_INTERNATIONAL_API_KEY='aOwsxr8agBhvTI2zrw'
    export NOTIFICATION_QUEUE_PREFIX='YOUR_OWN_PREFIX'
    export FLASK_APP=application.py
    export FLASK_DEBUG=1
    export WERKZEUG_DEBUG_PIN=off
    ```
> NOTE 1: Do not use empty newlines between export commands to avoid such error: `'\r': command not found`

> NOTE 2: The actual _firebase key_ is incorrect. Ernout has the correct one which will be necessary to send SMS messages. Get it now, or add it here later whenever you want/need to test the sms functionality  
7. `sudo apt update` and `sudo apt install make` to install _make_ (if necessary).
8. Your Docker integration with WSL might not work yet: \
Example: \
![image](https://github.com/Worth-NL/notifications-admin/assets/22969536/24e9df48-f5c6-4c9c-b052-1a6e62363406)
In this case, the instruction from another step will not work. \
Go to the link mentioned in the error message and do the following (in your Docker desktop application): \
![image](https://github.com/Worth-NL/notifications-admin/assets/22969536/64613ab6-f306-4918-b10d-26464691f22b) \
![image](https://github.com/Worth-NL/notifications-admin/assets/22969536/2908ae63-1707-4f66-b712-ac73cda703f7) \
Result: \
![image](https://github.com/Worth-NL/notifications-admin/assets/22969536/8505d6d8-3c86-4cf2-bd8a-b04d5fcfdff4) \
Now, you can continue reading. 👍
9. List files and catalogs from your Ubuntu "~" root directory: `ls` \
and then go to the previously cloned API project folder `cd notifications-api`. \
Now, start building an API Docker image (its definition is already located in [docker] folder): \
`sudo make bootstrap-with-docker`
10. Do not leave _notifications-api_ folder and run: \
`make run-migrations-with-docker` to set up the database
11. `run-flask-with-docker` to spin up the API Docker container
12. Check the Docker desktop back in Windows to verify you have a Docker container running that exposes itself on localhost
13. Open a new terminal and \
`make run-celery-with-docker` in the first to start the celery worker docker container
14. `sudo apt install nvm` to install node version manager, as the admin app will run in nodejs
15. restart your shell and run \
`nvm install 16.14.0` to install the specific version the admin project is built on
16. navigate to the /notifications-admin folder and \
`make bootstrap` to compile the admin app and \
`make run-flask` to run the app itself 
17. you should now have all necessary docker containers running!