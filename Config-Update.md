## Version 1.001
### Config usage
In this update a config file was added.  
This file i being managed automatically.  
Editing this file is **OPTIONAL**.  
In the file `wemod.conf` you can add the following under `[Settings]`
- Use SteamCompatDataPath=$SPATH to override you steam compat folder
- Use VirtualEnvironment=$VPATH to set a custom path for the venv eg. wemod_venv
- Use RepoUser=$GITHUB_USERNAME to set the github user,  
  to get prefix downloads from eg. DaniAsh551
- Use RepoName=$NAME_OF_REPO to set the github repo,  
  to get prefix downloads from eg. wemod-launcher
- WeModLog=$LOG_PATH to set the wemod log file path eg. wemod.log

Keep in mind if you use this you don't want to use the environment variable equivalent  
eg. WEMOD_LOG=$LOG_PATH in front of the steam command,  
SteamCompatDataPath is exluded from this, since it has to be set manually.

### The Version sting is new
This update includes a name and version sting in the config file,  
therefore this is the fist release with a version.