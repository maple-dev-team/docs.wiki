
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