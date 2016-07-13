## Cluster structure
![Cluster structure](https://github.com/valor-software/dynhap/blob/master/doc/img/CLUSTER1.png)

## General AWS provisions

`Docker` containers are hosted on `EC2` instances, properly configured to act as instances of cluster.

There is [ECS Cluster](https://console.aws.amazon.com/ecs/home?region=us-east-1#/clusters) item, named `Service`.<br />
`Service` is responsible for keeping desired count of containers running.
(Containers are configured as `ECS` `Tasks`).

We can (and we do) configure `autoscaling` activity of `ECS` service. This activity is related to count of running containers only ( *not EC2 instances* )

`EC2 autoscaling` configuration is in [EC2 Console](https://console.aws.amazon.com/ec2/autoscaling/home?region=us-east-1#AutoScalingGroups:id=EC2ContainerService-ws-test-EcsInstanceAsg-1M3FXAEMOSSJ7;view=details).
It's related to count of running `EC2` instances and uses [Launch configurations](https://console.aws.amazon.com/ec2/autoscaling/home?region=us-east-1#LaunchConfigurations:) for provisioning and configuring new `EC2 instances`

Both, `ECS Service autoscaling` and `EC2 Autoscaling` use [CloudWatch Alarms](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#alarm:alarmFilter=ANY) to trigger actions (scale up and down).

**NOTE: `ECS Service` can be scaled up only if there is enough `EC2` capacity to place new `Task (container)`**

Thus, we have to scale up `EC2` instances before scaling up `ECS` Service.

[Elastic IP](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Addresses:sort=publicIp) allows to have one `external` ip address and simply associate/reassociate it with any `EC2` instance.

[ECR](https://console.aws.amazon.com/ecs/home?region=us-east-1#/repositories) is a secure Amazon registry for `docker images`. In this guide we'll use it to store images for `ECS tasks`.

[VPC](https://console.aws.amazon.com/vpc/home?region=us-east-1#)

## Configuring new cluster. Steps.

There are two ways to create `ECS` cluster.

* ### First: [ECS wizard](https://console.aws.amazon.com/ecs/home?region=us-east-1#/firstRun)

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

* ### Second:  Press `Create Cluster` [here](https://console.aws.amazon.com/ecs/home?region=us-east-1#/clusters)

  This will create only `ECS cluster`. Other related resources you've to create yourself.

  Specificaly:
    * `VPC` **or** use existing
    * `EC2 launch configuration`
    * `ECR repository`, upload `docker image`
    * `ECS task`
    * `ECS service`
    *  create `cloud watch` `alarms`
    * `ECS service` `autoscaling policies`
    * `EC2 autoscaling group`
    * create `Elastic IP` and associate with

_____________________________________________________________________
If you've chosen `wizard` way, **NOTE** that you'll edit or recreate:

* create `ECS service` `Autoscaling policies`
* recreate `EC2 launch configuration`
* create `Cloud watch` `alarms`
* edit `EC2 autoscaling group`
* create `Elastic IP`