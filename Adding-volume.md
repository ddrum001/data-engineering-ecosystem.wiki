#Adding Volume to AWS EC2 Instances

Run the following command on your instance to view its mounted volumes

<pre>
<b>node</b>:~$ df -h
</pre>

Depending on your instance type, your output should look something like this.

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Adding_volume_images/av1.png)

The /dev/xvda1 volume is the root device volume. It contains the image used to boot the instance. 
If you need additional storage for your data, a simple solution is to add Amazon EBS volumes to your instance. An Amazon EBS volume serves as network-attached storage for your instance. 


###Create and attach an Amazon EBS volume
1. Open the Amazon EC2 console at https://console.aws.amazon.com/ec2/.

2. In the navigation bar, select the region in which you created your instance, and then click <b>Instances</b> in the navigation pane. The console displays the list of current instances in that region. 

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Adding_volume_images/av2.png)

3. Select your Linux instance. In the <b>Description</b> tab in the bottom pane note the <b>Availability Zone</b> for the instance.

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Adding_volume_images/av3.png)

4. Now, click <b>Volumes</b> in the navigation pane. It is <b>important</b> to have the EBS volume in the <b>same region</b> as your instance.

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Adding_volume_images/av4.png)

5. Click <b>Create Volume</b>.

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Adding_volume_images/av5.png)

6. Configure the following, and then click <b>Create</b>:
  * Select the <b>Magnetic</b> volume type.
  * Enter the size of the volume you want to create.
  * Select the same <b>Availability Zone</b> that you used when you created your instance. Otherwise, you can't attach the volume to your instance.

7. In the navigation pane, under <b>Elastic Block Store</b>, click <b>Volumes</b>. Notice that your newly created volume appears there and the state of the volume is available, so it's ready to be attached to an instance.

8. Right-click the newly created volume and select <b>Attach Volume</b>.

9. In the <b>Attach Volume</b> dialog box, configure the following, and then click <b>Attach</b>:
Start typing in the name or ID of your instance, then select it from the list of suggested options.
Specify an unused device name for that instance. We'll use /dev/sdf in this tutorial. If you select a different device name, be sure to note it as you'll need this information in the next procedure.


You'll notice that in the <b>Details</b> pane for your volume, the state of the volume is in-use, and the volume is attached to your instance with the device name /dev/sdf. However, if you return to your instance and run the <b>df -h</b> command again, you won't see the volume yet. That's because we need to mount the volume for <b>df -h</b> to see it. The <b>lsblk</b> command, however, can see all block devices attached to the instance.

<b>Note</b>: Some Linux distributions do not provide the <b>lsblk</b> command by default. If the <b>lsblk</b> command does not work, you can use <b>sudo fdisk -l | grep Disk</b> instead.

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Adding_volume_images/av6.png)


In the above example, <b>lsblk</b> reports that there are two block devices attached to the instance; xvda1 is mounted as the root file system (note the MOUNTPOINT value of /) and xvdf is not mounted at all.


###To make a volume available

1. Identify the device to mount. In the previous procedure, the new volume was attached to /dev/sdf. Depending on the block device drivers on your instance's operating system, the device may appear at a different location (such as /dev/xvdf in the previous example) than what you specified in the console (/dev/sdf); in some cases, even the trailing letter may change (for example, /dev/xvdj). 

2. In the above example, the xvdf device is not mounted. Sometimes when you create a volume from a snapshot, the data on the volume is contained in a partition (such as /dev/xvdf1) instead of the root of the volume. In such a case, you would mount the /dev/xvdf1 partition (the <b>lsblk</b> command output omits the /dev/ portion of the file path). In this example, there is an empty volume with no partition, so you will mount /dev/xvdf.

3. Because you created an empty volume instead of restoring a volume from a snapshot in the previous procedure, you need to format the volume using <b>mkfs</b> before you can mount it. Use the following command to create an ext4 file system on the volume. Substitute the device name you used if you did not use /dev/xvdf when you attached the volume.

  <b>Caution:</b> This step assumes that you're mounting an empty volume. If you're mounting a volume that already has data on it (for example, a volume that was restored from a snapshot), don't use <b>mkfs</b> before mounting the volume (skip to the next step instead). Otherwise, you'll format the volume and delete the existing data. 

  <pre>
  <b>node:</b>~$ sudo mkfs -t ext4 /dev/xvdf
  </pre>

  To mount the device as /mnt/my-data, run the following commands.

  <pre>
  <b>node:</b>~$ sudo mkdir /mnt/my-data
  <b>node:</b>~$ sudo mount /dev/xvdf /mnt/my-data
  </pre>

4. Be sure to specify the device name you identified in Step 1; otherwise, you might receive the following error when you run this mount command: "mount: you must specify the filesystem type". If you see this error, repeat Step 1 and use the correct device path (remember to add the /dev/ to the device name you get from the <b>lsblk</b> command).

5. Now when you run the <b>df -h</b> command, you'll see output like the following.

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/Adding_volume_images/av7.png)

6. To view the contents of the new volume, run the following command.
  <pre>
  <b>node:</b>~$ ls /mnt/my-data
  </pre>
