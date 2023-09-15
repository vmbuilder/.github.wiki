
```shell
mkdir -p /var/www/sites
```


Add `/etc/fstab`

```
192.168.1.3:/data/sites /var/www/sites nfs rw,sync,hard 0 0
```