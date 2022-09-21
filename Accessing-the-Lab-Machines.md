**NOTE** this page is depreciated and will be deleted soon. It has moved to __https://kif.csres.utexas.edu__.

The BWI Lab Machines are managed in-lab, and are not part of the cs main network. As such, your CS lab machine credentials will not work on the BWI lab machines. Please see *Requesting Credentials*. Once you have credentials, they will work on all BWI Lab Machines.

## ~~ IMPORTANT NOTES ~~
1) The Lab Machines are NOT to be rebooted or shutdown. They are all encrypted and a password is required to boot the machines up. This password must be entered in-person. Thus, if a machine is shut down, expect delays, since access will be cut off until a lab member is on-site.

2) Do not make global changes to packages. This means changes to common (i.e. all users depend or use them) packages such as `opencv` `cuda` `drivers of any kind` `python`, etc. If you need to make these changes for your own use, the correct way to do it is to make the change for your-user only. This can be done by installing new packages to `~/.local` and adding them to your `$PATH` manually.


## Lab Machine Description

We have several 'classes' of Lab Machine. There are all accessible as public hostnames at `HOSTNAME.csres.utexas.edu`

### Non-GPU
kif,
zapp,
hynotoad,
nibbler

### GPU
ozil,
modric,
rodriguez,
lukaku,
kane

### Dual GPU
singularity-0, 
singularity-1,
hal-9003
nine-tomorrows

### Deep Learning Nodes
dr-perceptron, dr-light, commander-sigma

Note: Access to these are further restricted. You need additional approval and credentials to access these machines.



## Remote Access

There are two ways to access the lab machines remotely- secure shell and graphically through TeamViewer or AnyDesk.  Please ask a lab admin for the TeamViewer and AnyDesk passwords - they will send them via UT Stache.  For ssh, you will need a LARG/BWI username and password - if you do not already have on, please request one from your lab admin.

### SSH
You can ssh into any of the lab machines by using it's public address, e.g. 

    ssh username@kif.csres.utexas.edu

SSH access is restricted to those on the UT network or those that have their private keys installed on the host. In either case, you will need to get onto the UT VPN (either for access, or to initially install your keys). You can read more about this [here](https://www.cs.utexas.edu/facilities-documentation/ssh-keys-cs-mac-and-linux).

### Teamviewer
You can also access these machines via TeamViewer. The IDs for each machine are listed below:

`modric	1 585 315 477`

`lukaku	1 705 377 095`

`rodriguez 1 703 907 273`

`kane 1 701 853 002`

`kif 1 705 387 455`

`zapp 1 688 158 079`

`hynotoad 1 696 709 067	`

`nibbler 1 912 631 547`

`ozil 1 696 743 360`

`drPerceptron 1 519 609 655`

`singularity-0 280 410 942`
 
`nine-tomorrows 757 317 781`

`hal-9003 284 502 343`

`singularity-1 452 109 227`

`commander-sigma 474613511`




### AnyDesk

`lukaku	505591160`

`kif 200707533`

`zapp 265540998`

`hynotoad 213056687`

`ozil 423503776`

`kane 136556441`

`rodriguez 948196267`

`singularity-0 182585292`

`nine-tomorrows 347035860`

`hal-9003 949631713`

`singularity-1 336472541`

## Requesting Credentials
Please reach out to your immediate mentor/instructor/advisor to get credentials on the BWI lab machines.
