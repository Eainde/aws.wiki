# Public vs Private vs Elastic IP
![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/PRIVATE_VS_PUBLIC_IP4.png)

![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/PRIVATE_VS_PUBLIC_IP41.png)

![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/PRIVATE_VS_PUBLIC_IP42.png)

![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/ELASTIC_IP.png)
![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/ELASTIC_IP_1.png)

# Placement Groups
![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/PLACEMENT_GROUP.png)


![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/PLACEMENT_GROUP_CLUSTER.png)


![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/PLACEMENT_GROUP_SPREAD.png)


![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/PLACEMENT_GROUP_PARTITION.png)

# Elastic Network Interfaces (ENI)

We can create out new ENI and have total control over it. We can move one ENI to different EC2 instance. Why would you do this?
If we are running same application on two different EC2 instances and we want to access them using private IPv4 then we can move the ENI over 
and the reason for doing so we can do very quick and easy network fail over between the two instances by moving an ENI.

![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/ENI.png)

For more info on ENI, you can follow the below link.
[ENI](https://aws.amazon.com/blogs/aws/new-elastic-network-interfaces-in-the-virtual-private-cloud/)

# EC2 Hibernate
Link for more info: [Hibernate](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Hibernate.html)

'uptime' is the command to check the instance up time. If you hibernate your instance the uptime will not stop means it will keep adding the time since your instance has started.
In case if you stop the instance the time will stop there but in case of Hibernate it will not stop.
![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/HIBERNATE.png)


![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/HIBERNATE_1.png)

![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/HIBERNATE_2.png)


# EC2 Nitro
Only important point is if you want high speed EBS then go for Nitro


![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/HIBERNATE_2.png)

# EC2 vCPU

![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/vCPU.png)

![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/vCPU_1.png)

# Capacity Reservation

![](https://github.com/Eainde/aws/blob/main/ec2/src/main/resources/CAPACITY_RESERVATION.png)


