### Requirements
aws cli

### Through your bash console
Step 1:
```sh
aws ec2-instance-connect send-ssh-public-key \
    --instance-id i-0899dbbe2b167d55eEXAMPLE \
    --availability-zone ca-central-1a \
    --instance-os-user ubuntu \
    --ssh-public-key file:///your_key.pub
```

Step 2:
```sh
ssh -i your_key.pub ubuntu@ec2-15-222-109-19.ca-central-1.compute.amazonaws.com
```

See more: 
[Connect using EC2 Instance Connect](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-methods.html)


### Through your mssh

To install the EC2 Instance Connect CLI package
```sh
pip install ec2instanceconnectcli
```

Step 1:
```sh
mssh ubuntu@i-0899dbbe2b167d55e
```


