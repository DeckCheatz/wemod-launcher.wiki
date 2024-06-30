### Version 1.092 - now
This update adds auto updating,
If you are not above or on this version run:
```
cd /home/$USER/wemod-launcher
git reset --hard origin
git pull
sudo chmod -R ug+x .
```
To update to the newest version

In Addition:
- Any exit will now use exit_with_message to provide some info on why the program closed
- A simple troubleshooter was added
- If the game closes to fast it will be send back to the main python script.

### Blocking Updates
If you want to block auto updates you will have to add:
- SelfUpdate=False , in the config or have to add
- SELF_UPDATE=False , in front of the wemod run command  