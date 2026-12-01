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
