
Modified Download Script
```bash
#!/bin/bash -e

DEVS=$(lsusb|grep 04b4|sed 's/:.*//;s/Bus //;s/Device //;s/ /\//')

if [ -z "$1" ]; then
    echo "$0: usage: $0 <file>"
    exit 1;
fi

for dev in $DEVS;do
    echo "Downloading $1 to $dev"
    /sbin/fxload -D /dev/bus/usb/$dev -t fx2lp -I $1
done

exit 0
```

Add the following to /etc/udev/rules.d/99-cypress.rules
```# Grant permissions to un-configured cypress chips.
ATTR{idVendor}=="04b4", MODE:="666"
```


