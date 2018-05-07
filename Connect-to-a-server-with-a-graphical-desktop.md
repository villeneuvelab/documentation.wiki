# Setup for the first time

You need to do these steps only the first time. Go to the next [section](https://github.com/villeneuvelab/documentation/wiki/Connect-to-VNC#setup-a-vnc-session) if you have already done this.

- Install [VNC client](https://www.realvnc.com/download/vnc/) on your desktop. You only need the `client` and you don't need to install the `server` on your desktop.
- Log into guillimin as usual, and type `vncserver`. It will ask for a password, create whatever you want (at least 6 characters).
- Check the connection you have created with `ls .vnc/` 
- Copy the scripts made by Guillimin people to set up VNC session `cp -a /software/workshop/vnc ~/`

The first command already created a vncserver, it's better to kill it properly. Type `vncserver -list` to find out the `X DISPLAY #` and then execute `vncserver -kill :?`. You have to replace `?` by the number you found with `vncserver -list`

Example:
```
$ vncserver -list

TigerVNC server sessions:

X DISPLAY #	PROCESS ID
:6		25607

$ vncserver -kill :6
Killing Xvnc process ID 25607

$ vncserver -list

TigerVNC server sessions:

X DISPLAY #	PROCESS ID

```

## Inside `vnc` directory

- `vnc/vncserver.sh`: submission script. Starts VNC, sleeps, stops VNC -> modify the time on this script so that your VNC session stays open for as long as you need to finish your jobs :) (default in the guillimin script is 12 hours)
- `vnc/killSleep.sh`: to stop the job cleanly

# Setup a VNC session

Log into guillimin as usual and submit the job for your VNC session: `qsub ~/vnc/vncserver.sh`

Wait for your job to be submit with `showq -r -u username`. Your vnc jobs has to be in the running state.

When your job is in a running state, check which `worker_node` you are using and your port number (`XY`) with `ls -ltr ~/.vnc | tail -n 2`. You have to know this to then set up an SSH tunnel.

The last line will give you all the information. eg. if you get `hb-2r04-n43:1` then your `worker_node` is `hb-2r04-n43` your port number is `01`

Last step is to create the ssh tunnel, replacing `worker_node`, `XY` and `username` by the right info. Do this in a new terminal window on your desktop.

```
ssh -L 159XY:worker_node:59XY username@guillimin.hpc.mcgill.ca
```

Open VNC client on your local computer. In the identification at the top enter: `localhost:159XY` (in this example `localhost:15901`). You will put the password you created for your VNC session.

Once the authentification worked, simply enter your guillimin credentials (username and password) and you can work on this interface for the time you submitted your VNC job !

For good practice, if you are done before the time you requested, use the `killSleep.sh` script provided by guillimin to end your session :) 

[More info here](http://www.hpc.mcgill.ca/downloads/user_meetings/McGillHPC-UsersMeeting-VNC-X2Go-XQuartz-20170413.pdf)