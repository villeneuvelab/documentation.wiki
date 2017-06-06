# Connect to VNC

Log into guillimin as usual, and type `vncserver`. It will ask for a password, create whatever you want (at least 6 characters).

Check the connection you have created with `ls .vnc/` 

Copy the scripts made by Guillimin people to set up VNC session 

`cp -a /software/workshop/vnc ~/`

It contains:

- `vnc/vncserver.sh`: submission script. Starts VNC, sleeps, stops VNC -> modify the time on this script so that your VNC session stays open for as long as you need to finish your jobs :) (default in the guillimin script is 12 hours)
- `vnc/killSleep.sh`: to stop the job cleanly

Submit the job for your VNC session: `qsub ~/vnc/vncserver.sh`

Check which node your are using to then set up an SSH tunnel. This will give you your port number. 

```
showq -r -u username
ls -ltr ~/.vnc | tail -n 2
```

eg. if you get hb-2r04-n10:1. then your port number is 01

Last step is to create the ssh tunnel, replacing `XY` by your port number:

```
ssh -L 159XY:worker_node:59XY username@login.node 
ssh -L 159XY:hb-2r04-n10:59XY username@guillimin.hpc.mcgill.ca
```


Open VNC on your local computer. In the identification at the top enter: `localhost:159XY` (in this example `localhost:15901`). You will put the password you created for your VNC session.

Once the authentification worked, simply enter your guillimin credentials (username and password) and you can work on this interface for the time you submitted your VNC job !! 

For good practice, if you are done before the time you requested, use the `killSleep.sh` script provided by guillimin to end your session :) 

[More info here](http://www.hpc.mcgill.ca/downloads/user_meetings/McGillHPC-UsersMeeting-VNC-X2Go-XQuartz-20170413.pdf)

[And to download VNC here](https://www.realvnc.com/download/viewer/)