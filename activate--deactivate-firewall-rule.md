`netsh advfirewall firewall add rule name="Block BuildServer" dir=out action=block remoteip=192.128.2.2`

`netsh advfirewall firewall delete rule name="Block BuildServer"`