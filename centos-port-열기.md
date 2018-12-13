```
su

firewall-cmd --list-all

firewall-cmd --add-port=9725/tcp

firewall-cmd --remove-port=9725/tcp
```

rpc port, network port, notify port 를 열어준다.

```
su
firewall-cmd --add-port=4261/tcp --permanent
```

/etc/firewalld/zones 의 public.xml에 반영된다.

```
su
firewall-cmd --reload
```
