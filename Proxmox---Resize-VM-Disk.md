#This command will increase the partition up by 20GB

`lvresize --size +20G --resizefs /dev/{volume group name}/root`


#Use all the remaining space on the volume group

`lvresize --extents +100%FREE --resizefs /dev/{volume group name}/root`



ref : https://pve.proxmox.com/wiki/Resize_disks