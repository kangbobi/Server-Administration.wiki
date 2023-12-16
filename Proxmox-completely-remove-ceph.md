## stop all remaining ceph-services<br/>
# `systemctl stop ceph-mon.target`<br/>
# `systemctl stop ceph-mgr.target`<br/>
# `systemctl stop ceph-mds.target`<br/>
# `systemctl stop ceph-osd.target`<br/><br/>

# avoid that they're being restarted by systemd the next boot (the low level way)<br/>
# `rm -rf /etc/systemd/system/ceph*`<br/><br/>

## be really sure they're stopped:<br/>
`killall -9 ceph-mon ceph-mgr ceph-mds`<br/><br/>

## then do<br/>
# `rm -rf /var/lib/ceph/mon/  /var/lib/ceph/mgr/  /var/lib/ceph/mds/ `<br/><br/>

## then retry purge<br/>
# `pveceph purge`<br/>


ref : https://forum.proxmox.com/threads/not-able-to-use-pveceph-purge-to-completely-remove-ceph.59606/