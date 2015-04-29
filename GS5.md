# GS5
GS5 is the second US server in the steamlug set, it is OpenRC-based.

There are some assumptions are made in these scripts. First, /home/steam is used as the unprivileged user's home directory. Second, GNU/Screen is used to avoid an endless loop with srcds when disconnecting the underlying terminal that started the daemon. At the time of this writing, only CS:GO and Fistful of Frags dedicated servers are deployed.

## Sample CS:GO daemon script
```
#!/sbin/runscript

depend() {
	need net
}

GAME="csgo"
DAEMON_OPTS="-game ${GAME} +game_type 0 +game_mode 0 +mapgroup mg_active +map de_dust2 -port 27015"
SHARD="csgods"
PIDFILE=/run/steam/${SHARD}.pid

start_pre() {
	checkpath -o steam -d "$(dirname $PIDFILE)"
}

start() {
	ebegin "Starting Counter-Strike: GO Dedicated Server: ${SHARD}"
	start-stop-daemon --start --pidfile ${PIDFILE} --exec su -- steam -c \
	"cd /home/steam/${GAME}; screen -m -d -S ${SHARD} ./srcds_run $DAEMON_OPTS"
	ps aux | grep -v grep | grep -i SCREEN | grep -i ${SHARD} | \
	awk '{print $2}' > $PIDFILE
	eend $?
}

stop() {
	ebegin "Stopping Counter-Strike: GO Dedicated Server: ${SHARD}"
	start-stop-daemon --stop --pidfile ${PIDFILE}
	eend $?
}
```
## update script
```
#!/bin/bash
APPID="$1"
GAME="$2"
cd "${HOME}/steamcmd"
localbuild=$(grep buildid "${HOME}/${GAME}/steamapps/appmanifest_${APPID}.acf"\
             | tr '[:blank:]"' ' ' | awk '{print $2}')

#way too aggressive fix for old remote buildid
rm "${HOME}/Steam/appcache/appinfo.vdf"

remotebuild=$(./steamcmd.sh +login anonymous +app_info_print "${APPID}" +quit \
              | grep -EA 1000 "^\s+\"branches\"$" | grep -EA 5 \
              "^\s+\"public\"$" | grep -m 1 -EB 10 "^\s+}$" | grep -E \
              "^\s+\"buildid\"\s+" | tr '[:blank:]"' ' ' | awk '{print $2}')
if [ -n "${remotebuild}" ] && [ "${localbuild}" != "${remotebuild}" ]; then
    ./steamcmd.sh +login anonymous +force_install_dir ../${GAME} \
    +app_update ${APPID} +quit
    touch /home/steam/restart_${GAME}
fi
```
## The cron job that calls the update script
```
#!/bin/bash
update ()
{
    su - steam -c "/home/steam/update.sh ${APPID} ${GAME}"
    if [ -f /home/steam/restart_${GAME} ]; then
        #todo: do this better / handle shards
        if [ "${GAME}" == "cstrike" ];then
            /etc/init.d/cstrikeds restart
        elif [ "${GAME}" == "csgo" ]; then
            /etc/init.d/csgods restart
        elif [ "${GAME}" == "fof" ]; then
            /etc/init.d/fistfulds restart
        fi
        rm /home/steam/restart_${GAME}
    fi
}

APPID="90"
GAME="cstrike"
update

APPID="740"
GAME="csgo"
update

APPID="295230"
GAME="fof"
update
```
## check script to see if the game is up to date
```
#!/bin/bash
GAME="$1"
if [[ "$1" == "cstrike" ]]; then
    APPID="90"
elif [[ "$1" == "csgo" ]]; then
    APPID="740"
elif [[ "$1" == "fof" ]]; then
    APPID="295230"
else
    echo "Specify cstrike, csgo or fof"
    exit 1
fi
cd "${HOME}/steamcmd"
localbuild=$(grep buildid "${HOME}/${GAME}/steamapps/appmanifest_${APPID}.acf"\
             | tr '[:blank:]"' ' ' | awk '{print $2}')

#way too aggressive fix for old remote buildid
rm "${HOME}/Steam/appcache/appinfo.vdf"

remotebuild=$(./steamcmd.sh +login anonymous +app_info_print "${APPID}" +quit \
              | grep -EA 1000 "^\s+\"branches\"$" | grep -EA 5 \
              "^\s+\"public\"$" | grep -m 1 -EB 10 "^\s+}$" | grep -E \
              "^\s+\"buildid\"\s+" | tr '[:blank:]"' ' ' | awk '{print $2}')
echo "local:  ${localbuild}"
echo "remote: ${remotebuild}"
```