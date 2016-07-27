## Cluster structure
![Cluster structure](https://github.com/valor-software/dynhap/blob/master/doc/img/CLUSTER1.png)

## AWS basics

### Resources

* [ECS Cluster](https://console.aws.amazon.com/ecs/home?region=us-east-1#/clusters) - top ECS configuration item.
* `Service` is responsible for keeping desired count of containers running.
* `Containers` areconfigured as [ECS Tasks](https://console.aws.amazon.com/ecs/home?region=us-east-1#/taskDefinitions).
* `Containers` are hosted on `EC2` instances, properly configured to act as instances of cluster.
* `Docker images`, used to define `ECS Task` can be stored in [ECR](https://console.aws.amazon.com/ecs/home?region=us-east-1#/repositories) - private Amazon registry.

### Scaling

* `autoscaling activity of ECS cluster service`. This activity is related to count of running containers only ( *not EC2 instances* ).
* `EC2 autoscaling` configuration is in [EC2 Console](https://console.aws.amazon.com/ec2/autoscaling/home?region=us-east-1#AutoScalingGroups:id=EC2ContainerService-ws-test-EcsInstanceAsg-1M3FXAEMOSSJ7;view=details).
It's related to count of running `EC2` instances and uses [Launch configurations](https://console.aws.amazon.com/ec2/autoscaling/home?region=us-east-1#LaunchConfigurations:) for provisioning and configuring new `EC2 instances`

Both, `ECS Service autoscaling` and `EC2 Autoscaling` use [CloudWatch Alarms](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#alarm:alarmFilter=ANY) to trigger actions (scale up and down).

**NOTE: `ECS Service` can be scaled up only if there is enough `EC2` capacity to place new `Task (container)`**<br/>
Thus, we have to scale up `EC2` instances before scaling up `ECS` Service.

### Networking

* [Elastic IP](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Addresses:sort=publicIp) allows to have one `external` ip address and simply associate/reassociate it with any `EC2` instance.

* [VPC](https://console.aws.amazon.com/vpc/home?region=us-east-1#) - Virtual Private Cloud


## Resources creation sequence

  * `VPC` **or** use existing: ([creation guide](http://docs.aws.amazon.com/AmazonVPC/latest/GettingStartedGuide/getting-started-create-vpc.html), [getting started](http://docs.aws.amazon.com/AmazonVPC/latest/GettingStartedGuide), [user guide](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide))
  * `Security group` (Cloud firewall) ([Basics](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_SecurityGroups.html#VPCSecurityGroups), [creation](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_SecurityGroups.html#CreatingSecurityGroups), [rules](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_SecurityGroups.html#AddRemoveRules))
  * `ECR repository`, upload `docker image`: ([docs](http://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html))
  * `ECS task`: ([docs](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_defintions.html), [creation](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-task-definition.html))
  * `ECS Cluster`: ([creation](#there-are-2-ways-to-create-ecs-cluster))
  * `ECS service`: ([docs](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_services.html), [creation](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-service.html))
  * `EC2 launch configuration`: ([creation guide](http://docs.aws.amazon.com/autoscaling/latest/userguide/create-launch-config.html), [another one for pain lovers](http://docs.aws.amazon.com/autoscaling/latest/userguide/create-lc-with-instanceID.html), [overview](http://docs.aws.amazon.com/autoscaling/latest/userguide/LaunchConfiguration.html))
  *  create `cloud watch` `alarms`: ([overview](http://docs.aws.amazon.com/AmazonCloudWatch/latest/DeveloperGuide/WhatIsCloudWatch.html), [creation](http://docs.aws.amazon.com/AmazonCloudWatch/latest/DeveloperGuide/AlarmThatSendsEmail.html))
  * `ECS service` `autoscaling policies`: ([docs](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/service_autoscaling_tutorial.html#sas-tutorial-configure-autoscaling))
  * `EC2 autoscaling group`: ([docs](http://docs.aws.amazon.com/autoscaling/latest/userguide/WhatIsAutoScaling.html), [creation](http://docs.aws.amazon.com/autoscaling/latest/userguide/create-asg.html))
  * allocate and associate `Elastic IP`: ([docs](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html), [allocation](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html#using-instance-addressing-eips-allocating), [association](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html#using-instance-addressing-eips-associating))

### There are 2 ways to create ECS cluster:

* [ECS wizard](https://console.aws.amazon.com/ecs/home?region=us-east-1#/firstRun): ([docs](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_GetStarted.html))<br/>
  Wizard will create:
  * `ECS` Cluster
  * `ECS` Service
  * `ECS` Task definition
  * `EC2` instances (1 by default)

  Also **other resources** will be created:
  * `CloudFormation stack`
  * `VPC`
  * `subnets`
  * `Route table`
  * `Internet gateway`
  * `Security group`
  * `Autoscaling group`
  * `Launch configuration`

  **NOTE**: you have to edit/create/recreate some items, create by wizard, because they are default:
    * create `ECS service` `Autoscaling policies`
    * recreate `EC2 launch configuration`
    * create `Cloud watch` `alarms`
    * edit `EC2 autoscaling group`
    * allocate `Elastic IP`

    Deletion of cluster, created by **wizard** will remove all created resource.

* Press `Create Cluster` [here](https://console.aws.amazon.com/ecs/home?region=us-east-1#/clusters) ([docs](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/create_cluster.html))<br/>
  This will create **ONLY** `ECS Cluster` item. No services, tasks, instances etc. You have to create them yourself.

  Deletion of cluster, created this way **will not delete** all those scaling groups, launch configurations etc.


## Cluster configuration

  In this topic we will configure two bounded cluster.
First cluster will serve HAProxy docker container. It has neither `ECS Service`, nor `EC2` autoscaling.
Another on will serve web worker docker containers. All that autoscaling activities and related resources will be configured for this cluster.

###HAProxy

* Check that ECR for your image is available or create new ([console](https://console.aws.amazon.com/ecs/home?region=us-east-1#/repositories)), copy `Repository URL` from creation form. => `NEXT`
  Remember all/copy steps, provided on this page. => `DONE`
* Use this Dockerfile to create image https://github.com/valor-software/dynhap <br/>
  Clone repository, cd into and do 'docker build -t image_name:image_label .' Use copied from previous step `Repository URL` as image name (without protocol part e.g. `https://`). If 'image_label' is not provided default 'latest' will be used.
* Push created image to ECR.
* Crate cluster, task, service ([consle](https://console.aws.amazon.com/ecs/home?region=us-east-1#/firstRun)) <br/>
  `Task` parameters: <br/>
     Image name           : Last part of ECR image name (split by `/`) <br/>
     Maximum memory       : 950 <br/>
     Port mappings        : 80->80, 6379->6379, 8099->8099

  `Advanced`:  <br/>
     CPU units    : 1000  <br/>
     Entry point  : Set blank <br/>
     Command      : Set blank <br/>
     Ulimits      : NOFILE 100000  <br/>
  => `NEXT`

* Service configuration:  <br/>
  Desired number of tasks    : 1 <br/>
  Elastic load balancing     : No ELB <br/>
 => `NEXT`

* Configure `EC2` instances: <br/>
  EC2 instance type    : t2.micro <br/>
  Number of instances  : 1 <br/>
  Key pair             : Create new or select existing <br/>
 => `NEXT` <br/>
 => `Review & launch` <br/>
 => `Launch instance & run service`

###Web worker

After `HAProxy` cluster has being created, configure `Web worker` one.

**NOTE**<br/>
Creating docker image use next script as image `Entry point`:<br/>
**docker_run.sh**<br/>
```javascript
#!/usr/bin/env node

'use strict';

const shell = require('shelljs');
const spawn = require('child_process').spawn;

const HAPROXY_REG_ADDRESS = process.env.HAPROXY_REG_ADDRESS;

if (HAPROXY_REG_ADDRESS == ''){
    console.log('!!!  ERROR: HAPROXY_REG_ADDRESS environment variable should be set');
    process.exit(1);
};

const HAPROXY_REG_PORT = process.env.HAPROXY_REG_PORT || 6379;
const IPBOT_ADDRESS = process.env.IPBOT_ADDRESS || HAPROXY_REG_ADDRESS;
const IPBOT_PORT = process.env.IPBOT_PORT || 8099;
const HA_REG_EXPIRE = process.env.HA_REG_EXPIRE || 60;
const NODE_PORT = process.env.NODE_PORT || 3000;
const SERVICE_NAME = process.env.SERVICE_NAME || 'default';

const forever = spawn('/usr/bin/forever', ['-m', 10, '--minUptime', 500, '--spinSleepTime', 600, 'server.js'],  {silent:true});

function register_us(){
  while (1){
    let myip = shell.exec('/usr/bin/curl http://169.254.169.254/latest/meta-data/local-ipv4' 2>/dev/null)
    if (myip.code == ''){
      let ip = myip.stdout;
      shell.exec(`/usr/bin/redis-cli -h ${HAPROXY_REG_ADDRESS} -p ${HAPROXY_REG_PORT} setex /upstream/${SERVICE_NAME}/${process.env.HOSTNAME}  ${HA_REG_EXPIRE + 1} ${ip} ${ip}:${NODE_PORT}`,  {silent:true});
    };

    if (shell.exec('/usr/bin/forever list | /bin/grep STOPPED | wc -l',  {silent:true}).stdout != 0) {
        forever.kill();
        process.exit(1);
    };

    shell.exec('sleep 2');
  };
};

register_us();
```
**This make container able to register itself in HAProxy**

* Create `ECR` repository and upload docker image
* Register new `ECS Task` [here](https://console.aws.amazon.com/ecs/home?region=us-east-1#/taskDefinitions) <br/>
  => ADD CONTAINER

  Parameters:
     Port mappings       : ?->? <br/>
     Maximum memory      : 950  <br/>

  Advanced:
     CPU units           : 1000 <br/>
     Entry point         : set blank <br/>
     Command             : set blank <br/>
     Env Variables       : HAPROXY_REG_ADDRESS -> ip_addres of `HAProxy cluster EC2 instance` <br/>
  => CREATE

* Create `ECS Cluster` [here](https://console.aws.amazon.com/ecs/home?region=us-east-1#/clusters)
* Enter cluster and create `Service` <br/>
  Parameters: <br/>
     Number of tasks          : 1 <br/>
     Minimum healthy percent  : 100 <br/>
     Maximum percent          : 200 <br/>
 => CREATE

* Create `EC2 launch configuration` [here](https://console.aws.amazon.com/ec2/autoscaling/home?region=us-east-1#LaunchConfigurations:) <br/>
  Image         : Amazon Linux AMI 2016.03.3 (HVM), SSD Volume Type => NEXT <br/>
  Instance type : t2.micro => NEXT
 `Request Spot Instances` - leave blank <br/>
  Set `Enable CloudWatch detailed monitoring` <br/>
  Advanced:<br/>
    IP Address Type   : Assign a public IP address to every instance. <br/>
    User data:
```bash
#!/bin/bash
echo ECS_CLUSTER=ws-test >> /etc/ecs/ecs.config

echo -e "net.ipv4.ip_forward = 1\n
net.ipv4.tcp_syncookies = 0\n
fs.file-max = 1000000\n
fs.nr_open = 1000000\n
net.ipv4.netfilter.ip_conntrack_max = 1048576\n
net.nf_conntrack_max = 1048576\n
net.netfilter.nf_conntrack_max = 256000" >> /etc/sysctl.conf

echo -e "#!/bin/bash\n
while true; do\n
  /bin/sleep 5\n
  /sbin/sysctl -p\n
done" > /usr/local/bin/sysctl_apply.sh
chmod +x /usr/local/bin/sysctl_apply.sh
echo "/usr/local/bin/sysctl_apply.sh &" >> /etc/rc.local
/etc/rc.local &
```
  => NEXT <br/>
  => NEXT <br/>

   Create new security group <br/>
     add port, exposed from `Web worker` docker container <br/>
   => REVIEW <br/>
   => CREATE LAUNCH CONFIGURATION

* Create `Cloud watch` alarms [here](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#alarm:alarmFilter=ANY) <br/>
  **(Let cluster name is 'ws-test')** <br/>
  * ECS Metrics: ClusterName,ServiceName -> check `ws-test ws-test-service CPUUtilization` => NEXT <br/>
    name: wsScaleDownCPUAlarm <br/>
    is : < 5 <br/>
    for: 1 <br/>
    Period: 15 minutes <br/>
    Statistic: Average <br/>
    Delete `Notivication`<br/>
    => Create

   * ECS Metrics: ClusterName,ServiceName -> check `ws-test ws-test-service CPUUtilization` => NEXT <br/>
    name:   wsScaleUpCPUAlarm <br/>
    is : >= 70 <br/>
    for: 2 <br/>
    Period: 1 minutes <br/>
    Statistic: Average <br/>
    Delete `Notivication`<br/>
    => Create

   * ECS Metrics: ClusterName,ServiceName -> check `ws-test ws-test-service MemoryUtilization` => NEXT <br/>
    name:    wsScaleUpMemory <br/>
    is : > 75 <br/>
    for: 2 <br/>
    Period: 1 minutes <br/>
    Statistic: Average <br/>
    Delete `Notivication` <br/>
    => Create

   * ECS Metrics: ClusterName -> check `ws-test MemoryReservation` => NEXT <br/>
    name:    ecsEC2ScaleUPMemoryReservation <br/>
    is : >= 90 <br/>
    for: 2 <br/>
    Period: 1 minutes <br/>
    Statistic: Average <br/>
    Delete `Notivication` <br/>
    => Create

   * ECS Metrics: ClusterName -> check `ws-test MemoryReservation` => NEXT <br/>
    name:    ecsEC2ScaleDownMemoryReservation <br/>
    is : <= 40 <br/>
    for: 2 <br/>
    Period: 5 minutes <br/>
    Statistic: Average <br/>
    Delete `Notivication` <br/>
    => Create

* configure `ECS service autoscaling policies` [here](https://console.aws.amazon.com/ecs/home?region=us-east-1#/clusters) <br/>
  Enter your webworker cluster and it's service => UPDATE => Configure Service Auto Scaling<br/>
  Add policies:<br/>
    name: wsScaleUpPolicyCPU<br/>
    Choose an existing Alarm: wsScaleUpCPUAlarm<br/>
    Add 1 tasks<br/>
    => SAVE

    name: wsScaleDownCPUPolicy<br/>
    Choose an existing Alarm: wsScaleDownCPUAlarm<br/>
    Set to 1 tasks<br/>
    => SAVE

    name: wsScaleUpPolicyMemory
    Choose an existing Alarm: wsScaleUpMemory<br/>
    Add 1 tasks<br/>
    => SAVE

* create `EC2 autoscaling group` [here](https://console.aws.amazon.com/ec2/autoscaling/home?region=us-east-1#AutoScalingGroups:view=details)

  Create an Auto Scaling group from an existing launch configuration -> select launch configuration you've created<br/>
&nbsp;&nbsp;  Select network and subnets => NEXT<br/>
&nbsp;&nbsp;  Use scaling policies to adjust the capacity of this group:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;  Scale between 2 and 10 instances<br/>
&nbsp;&nbsp;&nbsp;&nbsp;  Increase Group Size<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Name: ecsEC2scaleUp<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Execute policy when: ecsEC2ScaleUpMemoryReservation<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Add 1 instances<br/>
&nbsp;&nbsp;&nbsp;&nbsp;  Decrease Group Size<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Name: ecsEC2scaleDown<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Execute policy when: ecsEC2ScaleDownMemoryReservation<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Remove 1 instances<br/>
&nbsp;&nbsp; => REVIEW
&nbsp;&nbsp; => CREATE

* allocate and associate Elastic IP [here](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Addresses:sort=publicIp)

## Updating image

When you need to update image you have to apply follow steps:

* Push new image version to `ECR`
  * `docker login` to Amazon
  * `docker build` image with proper image name (`ECR` repository URL without protocol part)<br/>
    **use incremental integer as image label to have versioning abilities**
  * `docker push` <br/>
* Go to `ECS` console [task definitions](https://console.aws.amazon.com/ecs/home?region=us-east-1#/taskDefinitions)
* Select corresponding task and press `Create new revision`
* In `Container definitions` table click on corresponding container name
* Change `image*` textbox to indicate proper image and label (actually, change label part) => UPDATE => CREATE
* Go to your cluster's `Services`, click on your service and press `Update`
* With `Task Definition` select new revision of task to serve => UPDATE SERVICE
* Wait, till container will be recreated.