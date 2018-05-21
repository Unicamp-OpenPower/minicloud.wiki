# Step 1: Converting a .pem key into a .ppk key

When installing PuTTY, the key generator PuTTYgen will also be installed. Open **PuTTYgen** → **Conversions** menu → **Import key**

<img src="http://openpower.ic.unicamp.br/blog/accessing-a-minicloud-machine-using-putty-images/open_puttygen.png" width="50%"/>

<img src="http://openpower.ic.unicamp.br/blog/accessing-a-minicloud-machine-using-putty-images/conversions_menu.png" width="50%"/>

</br>

Load your .pem key file and click **Save private key**. Click **Yes** in the warning. Save it wherever suits you.

<img src="http://openpower.ic.unicamp.br/blog/accessing-a-minicloud-machine-using-putty-images/load_key.png" width="80%"/>

<img src="http://openpower.ic.unicamp.br/blog/accessing-a-minicloud-machine-using-putty-images/save_private_key.png" width="50%"/>

# Step 2: Connecting to the Machine

After launching an instance and associating a floating IP to it, convert the IP to a port as seen [here](https://github.com/Unicamp-OpenPower/minicloud/wiki/Getting-Started-with-Minicloud#3-accessing-our-virtual-machine).

Now open PuTTY and fill the login info:

In **Session** category, host name is oplab134.parqtec.unicamp.br and port is calculated based on the floating IP.

<img src="http://openpower.ic.unicamp.br/blog/accessing-a-minicloud-machine-using-putty-images/session.png" width="50%"/>

In **Connection**→**Data**, fill **Auto-login username** with the name of the distribution of the machine: ubuntu, fedora, centos or debian.

<img src="http://openpower.ic.unicamp.br/blog/accessing-a-minicloud-machine-using-putty-images/data.png" width="50%"/>

In **Connection**→**SSH**→**Auth** click **Browse...** and load the .ppk file created in Step 1

<img src="http://openpower.ic.unicamp.br/blog/accessing-a-minicloud-machine-using-putty-images/auth.png" width="50%"/>

Click **Open** to connect to the machine. If it's the first time you are connecting to the machine using PuTTy, you should see a security alert. Click **Yes** and the terminal window will open.

<img src="http://openpower.ic.unicamp.br/blog/accessing-a-minicloud-machine-using-putty-images/terminal.png" width="80%"/>