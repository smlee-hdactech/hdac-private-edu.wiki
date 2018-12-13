```
su

firewall-cmd --list-all

firewall-cmd --add-port=9725/tcp

firewall-cmd --remove-port=9725/tcp
```

rpc port, network port, notify port 를 열어준다.