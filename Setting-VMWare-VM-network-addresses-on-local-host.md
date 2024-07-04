This is for setting up the local development environment.

To set a specific IP to a VM, you have to do as [follows](https://superuser.com/questions/768515/assigning-fixed-ip-by-dhcp-in-vmware-workstation):

Edit C:\ProgramData\VMware\vmnetdhcp.conf - add something like
host hostname
{
hardware ethernet 00:0C:29:71:66:D2;
fixed-address 192.168.146.129;
}

```
notepad "C:\ProgramData\VMware\vmnetdhcp.conf"
```


Restart VM DHCP service
```
net stop vmnetdhcp
net start vmnetdhcp
```

Edit the windows hosts file:
The hosts file is located in "C:\Windows\system32\drivers\etc" on both Windows 10 and 11, and you need administrative permissions to edit it.

```
notepad "C:\Windows\system32\drivers\etc\hosts"
```