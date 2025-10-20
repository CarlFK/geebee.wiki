ansible/usbinst:
These are the 5 changes made to the Make-a-usb-installer-stick:
mega 5: mk_usb_installer.cfg, fatresize, make_me.sh, trixie, {vars}


1. move default vars to mk_usb_installer.cfg
2. use fatresize --info to speed up dd->usb stick by writing less data. (if fatresize, else dd all)
3. create make_me.sh - documents what is on the usb stick (source urls, APPENDS)
4. update to trixie - suite=trixie (needs preseed.cfg on salsa MR)
5. wrap bash vars in {}

These are branches that sound relevant:
*   cleanup/usbins_config2 - one commit  bf0c9f43b1560a7817fe9d7621ceef7328881be1, does all 4 things (split, fatresize, make_me.sh, trixie)

*   cleanup/usbins_config - 3 commits: merge, remove python3-software-properties (someone else did too) and the thing I want: `split config vars into .cfg file.`  which is also done in cleanup/usbins_config2 (see above)

*   cleanup/usbconf - HEAD -> cleanup/usbconf, ansible-feature/rsync_cwd) - same commits (all rsync related) in both branches, submitted MR https://salsa.debian.org/debconf-video-team/ansible/-/merge_requests/486 - I don't see any usbconf or usb-installer related commits here. 

*   ansible/usbinst - IGNORE - copy of showIP branch - real showIP branch is fine.
*   feature/usb_inst_conf - empty - IGNORE
*   origin/usb-ci-v1 - IGNORE - ivodd trying to make it work in CI

more branches I care about:
lc4me - Late Command for Me.  I prolly want this.

fix/dhcp_route - I am sure this was merged.
feature/netcfg - merged?
tweek/masquerade - I think merged ?

nicer/fix_vs_var - wat?
rm_eni - what's eni?


blocked, fixed, waiting for MR:

feature/showip https://salsa.debian.org/carlfk-guest/ansible/-/jobs/7561459 not my fault, but I'll fix it if I run out of things to fix. 