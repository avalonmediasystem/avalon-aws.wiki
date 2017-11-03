# Deploying Avalon on AWS via CloudFormation

## First-Time Preparation

These steps will prepare your account to set up and run a Samvera stack and an Avalon instance. This section only needs to be completed once for each AWS account you want to run Avalon under.

1. Create a [CloudFront Key Pair](http://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-trusted-signers.html) using your AWS root account.

2. Create an [IAM user and access key id/secret](http://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html) using the **Programmatic access** option.

3. Create two [IAM roles](http://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create.html) with the specified names and attached policies:
    * `aws-elasticbeanstalk-ec2-role`
        * `AWSElasticBeanstalkWebTier`
        * `AWSElasticBeanstalkMulticontainerDocker`
        * `AWSElasticBeanstalkWorkerTier`
    * `aws-elasticbeanstalk-service-role`
        * `AWSElasticBeanstalkEnhancedHealth`
        * `AWSElasticBeanstalkService`

4. Create an [EC2 key pair](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html) for your stack.

5. Sign the AWS Marketplace [OpenVPN Access Server License Agreement](http://aws.amazon.com/marketplace/pp?sku=f2ew2wrz425a1jagnifd02u5t)

6. Create a [public hosted zone](http://docs.aws.amazon.com/Route53/latest/DeveloperGuide/CreatingHostedZone.html) for your stack in AWS Route 53 and set up the necessary DNS delegation so it will resolve correctly. For example, if you use `repo.somedomain.example.edu`, you will need to set up the NS records in the `somedomain.example.edu` zone so that the `repo` subdomain records resolve.
