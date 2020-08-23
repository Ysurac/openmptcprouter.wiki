There is an issue in current 0.55.2 release (will be fixed in next release), to update firmware you have to do ```sed -i '/chmod/d' /usr/bin/rpi-eeprom-update``` then:

Run, via SSH on the router: ```rpi-eeprom-update -a```

If the previous command fail: ```rpi-eeprom-update -d -a```