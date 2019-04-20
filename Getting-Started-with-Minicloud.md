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

Go to **Compute** and click on **Images** tab. Pick an image by clicking on its respective **Launch an instance** button. In **Instance Count** you can specify the number of instances you want to create. In this example, we'll create one.  

<img src="https://user-images.githubusercontent.com/18224386/55284175-b1a9f600-5347-11e9-8500-93d34feff95b.png" width="70%"/>

In **Flavor** you can specify which kind of machine you want:

<img src="https://user-images.githubusercontent.com/18224386/55284177-b4a4e680-5347-11e9-9aa4-6db2101b8170.png" width="70%"/>

Select which operational system you want, we will choose **Ubuntu 18.04**.

<img src="https://user-images.githubusercontent.com/18224386/55284173-ad7dd880-5347-11e9-8850-0e76e93631d1.png" width="70%"/>

In **Key Pair** tab we select which key pair will have access to the instance we're creating. After selecting your key pair, go to **Networking** tab.

<img src="https://user-images.githubusercontent.com/18224386/55284178-b8386d80-5347-11e9-8a69-3ffc88d67975.png" width="70%"/>

Now drop to **Networks** box all networks that you want your instance to be part of. Since we've created only one network, it'll be selected automatically.

<img src="https://user-images.githubusercontent.com/18224386/55284179-bc648b00-5347-11e9-8a2a-4580452dfb92.png" width="70%"/>

The rest of the tabs are optional.

# 3. Adding ssh rule

Go to **Network**, **Security Groups** and then **Manage Rules**.

<img src="https://raw.githubusercontent.com/Unicamp-OpenPower/minicloud/master/wiki/Getting-Started-with-Minicloud/security-groups.png" width="70%"/>

Click on **Add Rule**.

<img src="https://raw.githubusercontent.com/Unicamp-OpenPower/minicloud/master/wiki/Getting-Started-with-Minicloud/add-new-rule.png" width="70%"/>

Select **Custom TCP Rule**, and then **SSH**.

<img src="https://raw.githubusercontent.com/Unicamp-OpenPower/minicloud/master/wiki/Getting-Started-with-Minicloud/rule-options.png" width="70%"/>

Now click on **Add**.

<img src="https://raw.githubusercontent.com/Unicamp-OpenPower/minicloud/master/wiki/Getting-Started-with-Minicloud/new-rule-dashboard.png" width="70%"/>

# 4. Accessing our virtual machine

The associated IP address will be shown.

<img src="https://user-images.githubusercontent.com/18224386/55284181-bf5f7b80-5347-11e9-9cdf-a37e1a99638c.png" width="90%"/>

To access the virtual machine via SSH, if the associated IP is 10.8.QW.XYZ, we'll use the port QWXYZ.

<img src="https://user-images.githubusercontent.com/18224386/55284172-ab1b7e80-5347-11e9-927f-5dc61f629d00.png" width="30%"/>

**After associating an IP, wait 5 minutes before connecting via SSH**

So, in the above example, we would connect with:
	
	ssh ubuntu@minicloud.parqtec.unicamp.br -p 40043 -i your-key.pem

For other OSs, change the username accordingly:


Image(s)|Command
--- | ---
CentOS|`ssh centos@minicloud.parqtec.unicamp.br -p QWXYZ -i your-key.pem`
Debian|`ssh debian@minicloud.parqtec.unicamp.br -p QWXYZ -i your-key.pem`
Fedora|`ssh fedora@minicloud.parqtec.unicamp.br -p QWXYZ -i your-key.pem`
openSUSE|`ssh opensuse@minicloud.parqtec.unicamp.br -p QWXYZ -i your-key.pem`
Ubuntu|`ssh ubuntu@minicloud.parqtec.unicamp.br -p QWXYZ -i your-key.pem`