# add-SSH-Server-On-ZLT-5G-Modem
ZLT 5G Modem Do not Support SSH or SSH Server add a Use a static aarch64 build of Dropbear, a small SSH server and client. Static means it needs no libraries from the router. 


# Copy it over USB, which you already have:

```
adb push dropbearmulti /mnt/data/bin/
```
https://github.com/alifaghihi110/add-SSH-Server-On-ZLT-5G-Modem/blob/main/dropbearmulti

# Then on the router:

sh-4.4#chmod +x /mnt/data/bin/dropbearmulti

sh-4.4#/mnt/data/bin/dropbearmulti dropbearkey -t ed25519 -f /mnt/data/dropbear_host_key

sh-4.4#/mnt/data/bin/dropbearmulti dropbear -r /mnt/data/dropbear_host_key -p 192.168.1.1:22


# To start it at boot

add the dropbear line to /mnt/data/usb_up.sh, which already runs every boot
sh-4.4#

```
cat >> /mnt/data/usb_up.sh <<'EOF'

# Start Dropbear SSH server
/mnt/data/bin/dropbearmulti dropbear -r /mnt/data/dropbear_host_key -p 192.168.1.1:22

EOF
```

sh-4.4#chmod +x /mnt/data/usb_up.sh

sh-4.4#

```
mount -o remount,rw /
printf '#!/bin/sh\nsh /mnt/data/usb_up.sh &\n' > /usr/bin/test_entry.sh
chmod +x /usr/bin/test_entry.sh
sync
mount -o remount,ro /
```


 # or with Continue Active USB-C Project only add this :

sh-4.4#

```
cat <<'EOF' >> /mnt/data/usb_up.sh
/mnt/data/bin/dropbearmulti dropbear -r /mnt/data/dropbear_host_key -p 192.168.1.1:22
EOF
```

# for Password and username Problem Replace the script (router shell)

```
cat > /mnt/data/usb_up.sh <<'EOF'
#!/bin/sh
i=0
while [ $i -lt 60 ]; do
  [ -d /sys/class/net/br0 ] && [ -d /sys/class/net/sipa_usb0 ] && [ -d /sys/class/net/usb0 ] && break
  sleep 2; i=$((i+1))
done
ip link set usb0 up
ip link set sipa_usb0 up
brctl addif br0 sipa_usb0 2>/dev/null
echo "usb_up ran: $(date)" >> /mnt/data/usb_up.log

# SSH (Dropbear): key login only, LAN address only
i=0
while [ $i -lt 60 ]; do
  ip addr show br0 | grep -q 'inet 192.168.1.1/' && break
  sleep 2; i=$((i+1))
done
mkdir -p /dev/dbssh
cp /mnt/data/ssh/authorized_keys /dev/dbssh/authorized_keys
chown root:root /dev/dbssh /dev/dbssh/authorized_keys
chmod 700 /dev/dbssh
chmod 600 /dev/dbssh/authorized_keys
netstat -ltn | grep -q ':2222 ' || /mnt/data/bin/dropbearmulti dropbear -s -D /dev/dbssh -p 192.168.1.1:2222 -r /mnt/data/dropbear_host_key -P /tmp/dropbear.pid
echo "dropbear started: $(date)" >> /mnt/data/usb_up.log
EOF
chmod 600 /mnt/data/dropbear_host_key
sh -n /mnt/data/usb_up.sh && echo "syntax ok"
```

# Test without rebooting
```
sh /mnt/data/usb_up.sh
netstat -ltn | grep 2222
cat /mnt/data/usb_up.log
```

# Then from Windows, 

ssh -p 2222 -i $env:USERPROFILE\.ssh\id_ed25519 root@192.168.1.1




# Other Build of dropbear

on Terminal

adb push dropbear /mnt/data/bin/

adb push dropbearkey /mnt/data/bin/

adb push dbclient /mnt/data/bin/

adb shell chmod +x /mnt/data/bin/dropbear /mnt/data/bin/dropbearkey /mnt/data/bin/dbclient

on Router

/mnt/data/bin/dropbear -V

/mnt/data/bin/dropbearkey -t ed25519 -f /mnt/data/dropbear_host_key

/mnt/data/bin/dropbear -F -E -p 192.168.1.1:2222 -r /mnt/data/dropbear_host_key





