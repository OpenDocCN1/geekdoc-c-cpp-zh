```
Type=forward,TargetGroupArn=<target-group-arn>
```

# Register targets with the target group

```
aws elbv2 register-targets --target-group-arn <target-group-arn> --targets Id=<instance-id-1>,Port=80 Id=<instance-id-2>,Port=80
```

# Create a load balancer

```
aws elbv2 create-load-balancer --name my-load-balancer --subnets <subnet-id-1> <subnet-id-2> --security-groups <security-group-id> --type application
```

Associate the target group with the load balancer then.

After creating an Elastic Load Balancer (ELB) in AWS, there are several steps to follow:

# Configure listener

Set up a listener for your load balancer to specify which protocols and ports the load balancer should listen on.

# Register targets

Add EC2 instances or IP addresses to the target group that is associated with the listener.

# Configure health checks

Set up health checks to monitor the health of the registered targets. The ELB periodically checks the health of each target and directs traffic only to healthy targets.

# Add a domain name

If you want to associate a domain name with your load balancer, you can create a Route 53 record that maps your domain name to the DNS name of the load balancer.