# Logger for NB and Berthold

## Changes from balon/logger

### IP

There is an implementation of an actual IP to the monitor.py. The IP is shown on the display. It either gets IP from the DHCP or it will set its own for direct connection (it has to be verified in another network).

### Berthold

When Berthold is connected, it shows the last measured value on the display. It works in a hot plug in mode. m_koule.py is run from upstart (/etc/init/koule.conf).

For correct recognition of Berthold and NB, rules were set in _/etc/udev/rules.d/descriptive-name.rules_:

    SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="A7006Wh6", SYMLINK+="nb"
    SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="A60181R1", SYMLINK+="koule"

Value of _ATTRS{serial}_ was taken from _/dev/serial/by-id_ Now they are reached through _/dev/nb_ and _dev/koule_.
