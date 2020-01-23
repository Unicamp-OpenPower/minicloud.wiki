![](https://i.imgur.com/vpZunSp.png)

The Minicloud is hosted by the University of Campinas - Unicamp, which is an academic member of the OpenPower Foundation. It provides free access to Power® virtual machines that can be used for development, testing or migration of applications to Power®. The virtual machines of Minicloud run on OpenStack®, which supports running a large number of virtual machines on a single scale-out Linux server.

Watch this video to learn how to access you Minicloud instance:

[![Video Tutorial](https://img.youtube.com/vi/TE_4UKHrjwE/0.jpg)](https://www.youtube.com/watch?v=TE_4UKHrjwE)

When accessing your vm via ssh it is important to pay attention to how the port number is built. Let’s suppose your vm got the IP 10.8.40.0, in order to access it you must execute ssh <user>@minicloud.parqtec.unicamp.br -p 40000. The port is always a number with 5 digits, where the first two digits are the third octet and the last digits are the last octet. Following this rule, the IP 10.8.40.1 becomes the port 40001 and the IP 10.8.59.254 becomes the port 59254.

Remember to enable SSH port (22) in your Security Group.

You can request access [here](http://openpower.ic.unicamp.br/minicloud/).