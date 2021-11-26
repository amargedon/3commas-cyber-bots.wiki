## Security
Because you store your 3Commas API keys in the cloud, make sure to use a unique and difficult password to protect your PythonAnywhere account.
It's adviced to also enable 2Factor authentication for extra protection. (under account/security)

## Always-On

To run python scripts in PythonAnywhere you use consoles. Sometimes servers experience a refresh or downtime due to maintenance (as described by PythonAnywhere). 

To make sure that the scripts are always up and running, you can set-up an "Always-on" Task.
This requires a paid PythonAnywhere subscription (5 euros a month) and you can enable 1 "always-on" task only per account.

First you need to create a script with the bot helpers you want to run.
This script executes the required python files that otherwise would need a separate command in a separate console.

```
#!/bin/bash
cd /home/<YOURUSERNAME>/3commas-cyber-bots
python3 compound.py &
python3 altscore.py &
python3 galaxyscore.py &
python3 <ADDANYOTHERSCRIPT> &
```

Update the file with your username, folder structure and desired python scripts to execute
Once you are ready to run an always on task, go to Tasks page. In the always on tasks bar add the --- home/USERNAME/FOLDER/runAllScripts.sh
After a few seconds the status will go from starting to running. 
In the Actions (View Task Log -Icon with lines) you can view the status/output of the python scripts.

You can find more information about Always-on here: https://help.pythonanywhere.com/pages/AlwaysOnTasks/