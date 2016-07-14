## Launch configuration

You can create new configuration or copy existing one in [console](https://console.aws.amazon.com/ec2/autoscaling/home?region=us-east-1#LaunchConfigurations:id=ECS_ws-test_node_workers_launch_group2)

Both ways let you set/change configuration attributes.

* **AMI**:           Amazon Linux AMI 2016.03.3 (HVM), SSD Volume Type   -> *NEXT*
* **Instance type**: t2.micro                                            -> *NEXT*
* **Name**:         *set name you want*
* **Monitoring**:   set *Enable CloudWatch detailed monitoring*
* **Advanced Details/User data** ~!!!!~
* **Advanced Details/IP Address Type**: set *Assign a public IP address to every instance.*  -> *NEXT*
* **Storage** -> *NEXT*
* **Security Group**: set *Create new security group* and add Reles below (or you can chose existing group if you need)  -> *REVIEW*
* -> *CREATE*
* Choose existing **ssh key pair** or create new one, set *I acknowledge that I have access...* -> *CREATE*
* -> *CLOSE*