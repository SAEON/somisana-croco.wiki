This is largely taken from [here](https://github.com/SAEON/deployment-platform), but we only use parts of it. Notably we aren’t implementing the docker swarm, because we only deploy the operational models on the server, not any of the web-related stuff. 

## set up your user on the server

When you are able to `ssh <user>@<domain>`, make your life easier by [allowing password-less ssh access](https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server)

Give your user passwordless-sudo access if you want:
```sh
sudo su

# Optionally set the visudo editor to vim
export EDITOR=vim

visudo # Ensure this line: <name> ALL=(ALL) NOPASSWD:ALL
```

## install docker
The server will need to have docker installed, following the [official instructions](https://docs.docker.com/engine/install/ubuntu/). Then add a user to allow docker to run without having use `sudo` every time:
```sh
sudo usermod -aG docker <user>
```

## create a 'somisana' user
The 'somisana' user will be used for running the models operationally on the server. We also add a 'runners' group (note explicit group ID) which helps with permissions for running our docker images:
```sh
sudo groupadd -g 1999 runners 
sudo adduser --disabled-password --shell /bin/bash --gecos "" somisana
sudo usermod -aG docker somisana
sudo usermod -aG runners somisana
```

## configure ~/.bashrc for non-interactive login

Open `~/.bashrc` for the `somisana` user and delete lines that stop non-interactive users from sourcing this file:

```sh
sudo su
su somisana
vi ~/.bashrc
```

Make sure the following is **_NOT_** present:

```txt
case $- in
    *i*) ;;
      *) return;;
esac
```

## install github runners
To get the repo's github workflows to run on a particular server, you need to set up a new 'self-hosted runner'. From the online github repo (https://github.com/SAEON/somisana-croco), navigate to Settings->Actions->Runners->New self-hosted runner. And follow the instructions.

As per the instructions, the first thing you have to do is create a directory for the runner to be deployed. Each runner needs a new directory, and you can name it whatever you want. But I've followed the convention of `runner<runner-number>`:
```sh
sudo su
su somisana
cd /home/somisana
mkdir runner1
# keep adding directories runner2, runner3 as needed
```

Inside the new directory you just created, follow the instructions to download the installer, unpack it, run ./config.sh with the repo url and your unique token (you will get a new token for each runner you set up). You will get a few prompts:
- Runner group: default
- Runner name: I've been using the `mims<server-number>-runner<runner-number>` convention e.g. mims1-runner1 for the first runner on the first server on mims
- Then add additional labels where it makes sense. For example, I've been adding the `mims1` label for the first server we were given access to. i.e. `mims<server-number>` convention. As the operations expand, we may want to run models on multiple servers on mims, so the naming convention allows for this. 
- Use the default work folder

You can use the same label for different runner names. If your workflow allows for two jobs to be computed at the same time (i.e. one doesn't need to other to first be completed), then having more than one runner with the same label would allow the jobs to be executed in parallel. If the label is only added to a single runner, then you can't use that label to run jobs in parallel (this can actually be used as a strategy to run jobs in series). So the number of runners to add depends on how many workflow jobs you need to be computed in parallel.

The last instruction is to run the `./run.sh` script. This will start the runner and then the repo will be able to run workflows on the server. The problem with this is once you disconnect from the server, the connection to the server is lost. You can get around this by running the `./run.sh` script inside a screen session. But still, the connection to the server is lost if the server gets restarted. The way around this is to configure the self-hosted runner application as a service to automatically start the runner application when the machine starts, as per the [docs](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/configuring-the-self-hosted-runner-application-as-a-service).

To do this, edit the `sudoers` file to allow the `somisana` user to install the runners as a service.

```sh
sudo su
visudo
#add the following line
somisana ALL=NOPASSWD: /home/somisana/runner1/svc.sh
``` 

Then, from the docs, you have to run these lines from inside the `/runner1` directory

```sh
sudo ./svc.sh install
sudo ./svc.sh start
# to see if the runner is connected to the repo you can do
sudo ./svc.sh status
``` 

Once it is runnering as a service, apparently you should comment out the line you added to the `sudoers` files, otherwise the "runner could edit the svc.sh script and run it via sudo" (not entirely sure how this would work?). If you ever want to uninstall the service, you can uncomment the line, and run the commands as shown in the [docs](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/configuring-the-self-hosted-runner-application-as-a-service).

Now you should see your newly created runner on the github repo (https://github.com/SAEON/somisana-croco) if you navigate to Settings->Actions->Runners. And you can run jobs on this server from a github workflow in this repo by using the `runs_on: mims1`, where `mims1` is the label we provided earlier

You'll have to repeat all the steps in this section for adding a self-hosted runner, for every new runner. You'll need as many runners as you need to jobs to be run in parallel. For now I've added four with the `mims1` label. So four jobs with the `mims1` label can be run in parallel. 