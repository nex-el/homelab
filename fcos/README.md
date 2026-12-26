Fedora CoreOS 45 install from live CD

*  boot live OS
* use the url on github
*  * *
Boot the Fedora CoreOS 45 Live ISO, then run:

sudo coreos-installer install /dev/sda \
  --ignition-url https://raw.githubusercontent.com/nex-el/fcos/main/config.ign

