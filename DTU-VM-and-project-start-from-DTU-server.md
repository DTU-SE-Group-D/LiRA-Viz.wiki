### Open VPN

Open OpenVPN and tunnel TunnelBlick to connect to DTU Compute

### Access VM

To access our VM using a _ssh connection_ open terminal/command prompt and type

`ssh s123456@se2-d.compute.dtu.dk`

then access using your DTU password

### Configuring the Server

This is required in order to install Node.js (version 18, _NODE_MAJOR=18_) and create the correct directories.
_This has already been configured and there is no need to repeat._

```bash
    curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -
    sudo apt-get update
    sudo apt-get install -y ca-certificates curl gnupg
    sudo mkdir -p /etc/apt/keyrings
    curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
    NODE_MAJOR=18                                 //to set NodeJS version 18

    echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_$NODE_MAJOR.x nodistro main" | sudo tee /etc/apt/sources.list.d/nodesource.list
    sudo apt-get update
    sudo apt-get install nodejs -y
    node -v                                       //to check the installed version
```

#### Configuring git

Now we need to clone our Repo to the server. 
_This has already been configured_.

`git clone https://github.com/DTU-SE-Group-D/LiRA-Viz.git`

Then access to the correct folder using `ls` and `cd` commands.

Then type
`git status` to see in which branch we are located.

If needed `git checkout dev` to checkout to the dev-branch

Then by using the **npm** command (it is a software registry installed with Node.js) we can download the **pm2** manager (it is an advanced process manager for NodeJS applications that allows you quickly start, control, or stop your node processes). Type:

` sudo npm i -g pm2`

and manage all the dependencies needed for our project. Type:

`npm i`

