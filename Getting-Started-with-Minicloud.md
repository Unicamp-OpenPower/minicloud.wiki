In this tutorial, you'll learn all the basic steps to successfully create and login into a virtual machine in your Minicloud account.

# 0. Overview

The first visible screen of our dashboard is the Overview. It shows all the relevant information about our project. The **Instances** tab shows our project's virtual machines. **Images** tab shows the available images to be used and **Access & Security** has project's security groups, public keys and firewall rules. Feel free to explore the remaining tabs.

<img src="https://raw.githubusercontent.com/Unicamp-OpenPower/minicloud/master/wiki/Getting-Started-with-Minicloud/overview.png" width="70%"/>

# 1. Setting up Access & Security

The first thing we have to do is adding our public key to our project. That way, when a virtual machine is created, our public key will be automatically added to it's authorized keys and we'll be able to log in. It's a very simple process. In **Access & Security** tab, click on **Key Pairs**. You'll have two options: Import a key pair or create one.

## 1.1. Creating a Key Pair

Clicking on "Create Key Pair" will pop the screen below:

<img src="https://raw.githubusercontent.com/Unicamp-OpenPower/minicloud/master/wiki/Getting-Started-with-Minicloud/create-keypair.png" width="70%"/>

After typing a good name for your public key (easily identifiable), it will be downloaded to your machine in **\*.pem** format. Remember to move it to a place easy to remember. By default, all public keys are stored at **~/.ssh**.

## 1.2. Importing an Existing Key Pair

If you choose to import an existing public key, you have to copy the contents of your **\*.pub** key to the **Public Key** field.

<img src="https://raw.githubusercontent.com/Unicamp-OpenPower/minicloud/master/wiki/Getting-Started-with-Minicloud/import-keypair.png" width="70%"/>

Since is not possible to select multiple keys for a VM, you can add as many keys as you want in this field, and all of them will be valid when trying to login later.

<img src="https://raw.githubusercontent.com/Unicamp-OpenPower/minicloud/master/wiki/Getting-Started-with-Minicloud/import-multiple-keypair.png" width="70%"/>

# 2. Creating an Instance

Go to **Compute** and click on **Images** tab. Pick an image by clicking on its respective **Launch an instance** button. In **Flavor** you can specify which kind of machine you want and in **Instance Count** you can specify the number of instances you want to create. In this example, we'll create one **m1.tiny** Ubuntu machine.  

<img src="https://raw.githubusercontent.com/Unicamp-OpenPower/minicloud/master/wiki/Getting-Started-with-Minicloud/launch-instance.png" width="70%"/>

In **Access & Security** tab we select which key pair will have access to the instance we're creating and select the **default** group. After selecting your key pair, go to **Networking** tab.

<img src="https://raw.githubusercontent.com/Unicamp-OpenPower/minicloud/master/wiki/Getting-Started-with-Minicloud/launch-instance-key.png" width="70%"/>

Now drop to **Selected Networks** box all networks that you want your instance to be part of. Since we've created only one network, it'll be selected automatically.

<img src="https://raw.githubusercontent.com/Unicamp-OpenPower/minicloud/master/wiki/Getting-Started-with-Minicloud/launch-instance-network.png" width="70%"/>

**Post-Creation** and **Advanced Options** tabs are optional.

# 3. Accessing our virtual machine

In **Instances** you'll see that now our instance shows up. In **Actions**, click on the drop-down menu and select **Associate Floating IP**.

<img src="https://raw.githubusercontent.com/Unicamp-OpenPower/minicloud/master/wiki/Getting-Started-with-Minicloud/floating-ip.png" width="70%"/>

The associated IP address will be shown.

<img src="https://raw.githubusercontent.com/Unicamp-OpenPower/minicloud/master/wiki/Getting-Started-with-Minicloud/result.png" width="70%"/>

To access the virtual machine via SSH, if the associated IP is 10.3.W.XYZ, we'll use the port 2WXYZ.

<img src="https://raw.githubusercontent.com/Unicamp-OpenPower/minicloud/master/wiki/Getting-Started-with-Minicloud/ip-to-port.png" width="25%"/>

**After associating an IP, wait 5 minutes before connecting via SSH**

So, in the above example, we would connect with:
	
	ssh ubuntu@minicloud.parqtec.unicamp.br -p 21023 -i demo-key.pem

For other OSs, change the username accordingly:


Image(s)|Command
--- | ---
CentOS|`ssh centos@minicloud.parqtec.unicamp.br -p 2WXYZ -i your-key.pem`
Debian|`ssh debian@minicloud.parqtec.unicamp.br -p 2WXYZ -i your-key.pem`
Fedora|`ssh fedora@minicloud.parqtec.unicamp.br -p 2WXYZ -i your-key.pem`
openSUSE|`ssh opensuse@minicloud.parqtec.unicamp.br -p 2WXYZ -i your-key.pem`
Ubuntu|`ssh ubuntu@minicloud.parqtec.unicamp.br -p 2WXYZ -i your-key.pem`