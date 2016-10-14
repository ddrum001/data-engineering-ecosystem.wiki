# AWS @ Insight

### Table of Contents
1. [DEV for AWS @ Insight](#awsdev)

2. [Choosing Instances](#choosinginstances)

3. [Configuring Instance details](#configuring)

4. [Associating Elastic IDs](#associating)

5. [Logging into an EC2 Instance](#loggingin)

6. [Export access keys as environment variables](#exportkeys)

  6.1. [If you are using Mac:](#mac)

  6.2. [If you are using Linux:](#linux)


<a name="awsdev"/>
## DEV for AWS @ Insight

1. You can do a lot of different things with AWS. For now, let’s just start a virtual machine. Click on EC2 (“Elastic Cloud Compute”).

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/AWS1.png)

2. Click on “Launch Instance”. It’s worth noting that AWS has different regions, and that you can launch an instance in any of them. (So if you’ve always wanted a server in Brazil or Japan, this is your chance!) Your choice will affect both latency and price - <b>if you are a Fellow in Silicon Valley, choose Oregon. If you are a Fellow in New York, choose Virginia</b>.

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/AWS2.png)

3. Now it’s time to select the image for your VM. For this tutorial, we’ll use Ubuntu Server 14.04 LTS (HVM). Be sure to select the 64-bit.

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/AWS3.png)

4. Now choose your instance size. 


<a name="choosinginstances"/>
## Choosing Instances

You can spin up one of the following instance types: 
* "t2.*"
* "m4.large"
* "m4.xlarge"
* "c4.large"
* "c4.xlarge"
* "r3.large"

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/AWS4.png)

5. We can then specify the number of instances to spin up, the VPC to be used and the subnet to be used in that VPC. <b>Choose the VPC that corresponds to your name.</b>

<a name="configuring"/>
## Configuring Instance details

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/AWS5.png)
![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/AWS6.png)

6. We will use magnetic volume type for storage

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/AWS7.png)

7. Next we can give these instances a name so they are easily recognizable among other instances in your account. Here we gave all the instances the name ‘master’, but <b>you need to use a uniquely identifiable tag like your name (e.g. david-d)</b>.

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/AWS8.png)

8. The next step will be to configure the security groups setting for these instances. For this exercise, we will have SSH and all the ports open for ease of access. It should be noted that these settings should be much more strict if put in production. If a security group does not exist with the following configuration, you can create a new security group.

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/AWS9.png)

9. We will then review our instances and then launch. You will then be asked to choose a pem-key which will be used to login to these instances.  <b>Use the pem key we sent you in the email - it is named as <first name>-<last name>.</b> WARNING: If you lose your pem-key there is no way to recover it and thus lose access to any instances that are associated with this pem-key

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/AWS10.png)
  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/AWS11.png)
  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/AWS12.png)

10. Congratulations! Your AWS instance is now spinning up! Let’s log into it.

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/AWS13.png)


<a name="associating"/>
## Associating Elastic IDs
In order to scale your system up and down elastically, you’ll need to have a consistent public IP address, which is possible with Elastic IPs.  To do this, go to the Elastic IP menu on the left of the EC2 dashboard

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/EID1.png)

Use the blue “Allocate New Address” button on the top left, and allocate one new address for each instance you spun up.  Then check the box on one of the new Elastic IPs and choose “Associate Address” under the Actions dropdown.

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/EID2.png)

Type the name of your cluster, and select one of the instances to associate, and click the blue Associate button in the bottom right.  Repeat this associate step again until each instance has exactly one Elastic IP.  

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/EID3.png)

Until you disassociate these Elastic IPs, they will be the new Public IP of the instances, even if you Stop the node (but not if you Terminate it).


<a name="loggingin"/>
## Logging into an EC2 Instance
11. Return to the AWS console. You should now see “4 Running Instances” if you chose 4 instances in the beginning. Click on it.

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/log1.png)

12. You can then choose one of these instances. You can rename the instances by clicking the pencil to the right of the instance name, which will be helpful for technologies that use a single “master” that needs to be distinguished from than the rest.  You should now be able to see the public IP address of your Virtual Machine (VM). This is the endpoint we’re going to use to ssh into the machine.

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/log2.png)

13. First: <b>You need to change the permissions of the private key</b> that we emailed you earlier.  Do this with the command <b>sudo chmod 600 \<path to your key\></b>. Now ssh into the machine. Use the command <b>ssh -i \<path to your key\> ubuntu@\<your VM’s public IP address\></b>. If prompted “Are you sure that you want to continue?”, enter “yes”.

  ![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/log3.png)

  This will be the foundation for spinning up your clusters for various technologies such as Hadoop, Spark, Kafka, Cassandra, Elasticsearch and many others.


Additional Tips:
* To exit an SSH session you can either press <b>Ctrl-D</b> in the terminal or type <b>exit</b>
* To terminate instances when you are finished with them, you can go to AWS and find the Instances tab along the left panel. Next highlight the instances you wish to terminate and the click on Actions -> Instance State -> Terminate

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/AWS_images/log4.png)
* You may find it useful to set up a configuration file for ssh, which makes it more convenient to connect to your nodes.  To do so, create a file named config in your .ssh directory and enter something like the following text in it (but using your own host names, private IPs, and pem keys):


~/.ssh/config
<pre>
Host <b>&lt;hostname1&gt;</b>
        HostName <b>&lt;your master’s public dns&gt;</b>
        User ubuntu
        Port 22
        IdentityFile <b>&lt;path to you pem key&gt;</b>

Host <b>&lt;hostname2&gt;</b>
        HostName <b>&lt;your worker’s public dns&gt;</b>
        User ubuntu
        Port 22
        IdentityFile <b>&lt;path to you pem key&gt;</b>
</pre>

Now you can ssh into these two hosts using ssh \<hostname1\> and ssh \<hostname2\>, respectively, rather than the longer ssh command from above.


<a name="exportkeys"/>
## Export access keys as environment variables

<a name="mac"/>
####If you are using Mac:
<pre>
<b>user:~$</b> nano ~/.bash_profile
</pre>

Copy the access key id and secret access key from your access key file sent to you <<b>firstname-lastname-access-keys.txt</b>> and paste it at the bottom of your .bash_profile file as follows

<pre>
export AWS_ACCESS_KEY_ID=<<b>your access key id</b>>
export AWS_SECRET_ACCESS_KEY=<<b>your secret access key</b>>
</pre>

Source your .bash_profile as follows
<pre>
<b>user:~$</b> . ~/.bash_profile
</pre>


<a name="linux"/>
####If you are using Linux:
<pre>
<b>user:~$</b> nano ~/.profile
</pre>

Copy the access key id and secret access key from your access key file sent to you <<b>firstname-lastname-access-keys.txt</b>> and paste it at the bottom of your .profile file as follows

<pre>
export AWS_ACCESS_KEY_ID=<<b>your access key id</b>>
export AWS_SECRET_ACCESS_KEY=<<b>your secret access key</b>>
</pre>

Source your .profile as follows
<pre>
<b>user:~$</b> . ~/.profile
</pre>

