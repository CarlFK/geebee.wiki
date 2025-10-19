Dave git help

ansible/usbinst:
These are the 3 changes made to the Make-a-usb-installer-stick:
1. branch cleanup/usbins_config2 - move default vars to mk_usb_installer.cfg
2. use fatresize --info to speed up dd->usb stick by writing less data.
3. create make_me.sh - documents what is on the usb stick

These are branches that sound relevant:
*   ansible/usbinst - IGNORE - copy of showIP branch - real showIP branch is fine.
*   cleanup/usbconf - HEAD -> cleanup/usbconf, ansible-feature/rsync_cwd) - same commits (all rsync related) in both branches, submitted MR https://salsa.debian.org/debconf-video-team/ansible/-/merge_requests/486 - I don't see any usbconf or usb-installer related commits here. 
*   cleanup/usbins_config - 3 commits: merge, remove python3-software-properties (someone else did too) and the thing I want: `split config vars into .cfg file.`  which is likely was done more than once.
*   cleanup/usbins_config2 - hell.  one commit  bf0c9f43b1560a7817fe9d7621ceef7328881be1, does all 3 things (split, fatresize, make_me.sh)
*   feature/usb_inst_conf
*   origin/usb-ci-v1 - IGNORE - ivodd trying to make it work in CI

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