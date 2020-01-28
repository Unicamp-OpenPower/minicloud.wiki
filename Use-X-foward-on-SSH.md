* Create a instance

* Login via SSH and install a graphical interface

**Ubuntu example:**

```
sudo apt update
sudo apt install ubuntu-desktop
```

* Add the line `X11Forwarding yes` to `/etc/ssh/sshd_config` on your instance

* Reboot the instance

* Connnect using the flag `-X` on SSH, to enable the X11 forwarding, or enable the option `ForwardX11 yes` in your `~/.ssh/config`

* Run your application