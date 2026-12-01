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

# Build Key  What each new machine needs

You have two choices:

Copy your existing private key to the other machine (id_ed25519, or the .ppk for PuTTY). Then nothing else is needed, because the router already trusts that key. The downside is that one key now lives on two machines, and if either is lost or stolen, you must replace the key on the router.
Give each machine its own key (cleaner). On the new machine, run ssh-keygen -t ed25519 and then add its public key to the router's list. The authorized_keys file can hold many keys, one per line.

For choice 2, do not use adb push again. It overwrites the file, so it would delete your first key. Instead, from the PC that already works, append the new public key line:


```
ssh -p 2222 -i $env:USERPROFILE\.ssh\id_ed25519 root@192.168.1.1 "echo 'ssh-ed25519 AAAA... name@other-machine' >> /mnt/data/ssh/authorized_keys && cp /mnt/data/ssh/authorized_keys /dev/dbssh/authorized_keys"
```

Replace the quoted text with the other machine's real public key line (the content of its id_ed25519.pub). It must be >> to append, never >. The cp makes it work immediately, because the boot script only copies that file into /dev/dbssh at startup.

Which machines can connect

Any computer on the X21's network can use 192.168.1.1, port 2222, user root, because Dropbear listens on the router's LAN address. That covers Ethernet, Wi-Fi and USB, as long as it holds a key listed in authorized_keys.






# Then from Windows, 

ssh -p 2222 -i $env:USERPROFILE\.ssh\id_ed25519 root@192.168.1.1

On Windows, create a key: ssh-keygen -t ed25519.


# connect with PuTTY

Convert the key (one time)

Open PuTTYgen (it comes with PuTTY).
Go to Conversions → Import key and pick your private key file: C:\Users\Pc1\.ssh\id_ed25519. It's the file without an extension, not the .pub one. The .ssh folder may be hidden, so you can type the path into the file box.
Click Save private key and save it as id_ed25519.ppk. A passphrase is optional.

Keep that file private, because it gives root access to the modem.

Set up PuTTY

Session: Host Name 192.168.1.1, Port 2222, Connection type SSH.
Connection → Data: Auto-login username root.
Connection → SSH → Auth → Credentials: Private key file for authentication, browse to id_ed25519.ppk.
Go back to Session, type a name such as X21, and click Save so you don't have to repeat this.
Click Open. The first time, PuTTY asks whether to trust the server's host key, so click Accept.

If PuTTY still fails, check whether the Windows ssh command still works:

```
ssh -p 2222 -i $env:USERPROFILE\.ssh\id_ed25519 root@192.168.1.1
```

That works: the server is fine and only the PuTTY key setup needs fixing.
That fails with "Connection refused": the boot script hasn't started Dropbear (for example after a reboot). Through adb shell, run cat /mnt/data/usb_up.log and netstat -ltn | grep 2222, and paste the output.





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





