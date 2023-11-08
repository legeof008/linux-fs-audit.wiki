# Dependencies
In order to run dependencies run:
```console
apt install -y auditd libaudit1 libauparse0 libssl-dev libsqlite3-dev libsqlite3-dev
```

# Configuration of rules
In order to configure rules run to put a watch on `/dir`:
```console
sudo auditctl -a exit,always  -F dir=/dir -F perm=w -F key=WRITE &&
sudo auditctl -a exit,always  -F dir=/dir -F perm=r -F key=READ
```
One of the artifacts on the release page is a script for each automatic configuration, just set up `AU_FS_DIR` env variable. For example :
```console
export AU_FS_DIR=/home
``` 
# Configuration of output channel
In `/etc/audit/plugin.d/dispatcher.conf`:
```
active = yes
direction = out
path = builtin_af_unix
type = builtin
args = 0640 /var/run/dispatcher
format = string
```
Now you should restart the daemon:
```console
sudo augenrules \
sudo systemctl restart auditd
```