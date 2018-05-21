If you lost your private key, there is no way to recover it, however, you can still access your instances by assigning a new key to it

First, create a new key (either importing or creating a new one directly)

<img src="http://openpower.ic.unicamp.br/blog/how-to-recover-access-to-a-minicloud-instance-images/1-create-new-key.png" width="80%"/>

Then, shut off your inaccessible instance

<img src="http://openpower.ic.unicamp.br/blog/how-to-recover-access-to-a-minicloud-instance-images/2-shut-off-instance.png" width="80%"/>

Now, create a snapshot of it

<img src="http://openpower.ic.unicamp.br/blog/how-to-recover-access-to-a-minicloud-instance-images/3-create-snapshot.png" width="80%"/>

Using the snapshot as an image, launch a new instance, and select the newly created key.

<img src="http://openpower.ic.unicamp.br/blog/how-to-recover-access-to-a-minicloud-instance-images/4-launch-instance.png" width="80%"/>

<img src="http://openpower.ic.unicamp.br/blog/how-to-recover-access-to-a-minicloud-instance-images/5-select-new-key-pair.png" width="80%"/>

Now you can [connect to the new instance as usual](https://github.com/Unicamp-OpenPower/minicloud/wiki/Getting-Started-with-Minicloud#3-accessing-our-virtual-machine). The username remains the same as before.