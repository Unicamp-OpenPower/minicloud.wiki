**Note: This feature is disabled by default, and may be enabled upon request.**

To add your own images to Minicloud, open the **Images** section in the dashboard and select **Create image**

<img src="https://github.com/Unicamp-OpenPower/minicloud/blob/master/wiki/Adding-images-to-Minicloud/1.png" width="80%"/>

Give it a name and optionally a description. To send the image file, it is possible to browse and upload directly from your computer or provide an URL from which Minicloud can download it.

The **Format** is usually **QCOW2**. There is no need to fill the architecture. Choose a minimum RAM and Disk if necessary.

Confirm the image creation.

<img src="https://github.com/Unicamp-OpenPower/minicloud/blob/master/wiki/Adding-images-to-Minicloud/2.png" width="80%"/>

After the process finishes, choose **Update Metadata** and add the following property:

	hw_video_model

<img src="https://github.com/Unicamp-OpenPower/minicloud/blob/master/wiki/Adding-images-to-Minicloud/3.png" width="80%"/>

<img src="https://github.com/Unicamp-OpenPower/minicloud/blob/master/wiki/Adding-images-to-Minicloud/4.png" width="80%"/>

Attribute the following value to it:

	vga

<img src="https://github.com/Unicamp-OpenPower/minicloud/blob/master/wiki/Adding-images-to-Minicloud/5.png" width="80%"/>

You can now launch an instance as usual.