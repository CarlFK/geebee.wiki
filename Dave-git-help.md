Dave git help

ansible/usbinst:
1. branch cleanup/usbins_config2 - move default vars to mk_usb_installer.cfg
2. use fatresize --info to speed up dd->usb stick by writing less data.
3. create make_me.sh - documents what is on the usb stick

more branches I care about:
lc4me - Late Command for Me.  I prolly want this.

feature/usb_inst_conf - um.. same as cleanup/usbins_config2 ?


fix/dhcp_route - I am sure this was merged.
feature/netcfg - merged?
tweek/masquerade - I think merged ?

nicer/fix_vs_var - wat?
rm_eni - what's eni?


fixed I think:

feature/showip https://salsa.debian.org/carlfk-guest/ansible/-/jobs/7561459 not my fault, but I'll fix it if I run out of things to fix. 