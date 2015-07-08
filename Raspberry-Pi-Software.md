# Raspberry Pi Setup
***
Each Raspberry Pi node runs independently of one another.  They act on messages received from an MQTT Broker.

***

## launcher.sh
***
launcher.sh is the bash script that starts counter.py

To make this start at boot the following crontab entry was added

`sudo crontab -e`
`@reboot sleep 60 && sudo python /home/pi/counter/counter.py &`

***

## counter.py
***
counter.py is responsible for counting movement in front of the IR sensor.  It also listens for heartbeat requests and system commands.  counter.py is subscribed to the following topics

`/heartbeat`
`/global`
`/HOSTNAME`

***

## HEARTBEAT
***
/heartbeat is responsible for asking who is online.  The response is a JSON String with the current count, time, IP, and hostname

`{`
  `'node': HOSTNAME,`
  `'timestamp': EPOCHTIME,`
  `'ip': IPADDR,`
  `'peopleCount': CURRENTCOUNT`
`}`

***

## GLOBAL
***
/global is responsible for sending commands to all nodes.  E.G.  Power off/Reboot/Reset count to all connected nodes.  The payload is a JSON String with the command to act on

`{`
  `'command': COMMAND`
`}`

***

## HOSTNAME
***
/HOSTNAME is the same as global with the exception that this is for issuing a command to a signal node instead of all.  The payload is a JSON String with the command to act on

`{`
  `'command': COMMAND`
`}`