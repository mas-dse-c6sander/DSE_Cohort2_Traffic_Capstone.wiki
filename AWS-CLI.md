# AWS CLI

## AWS CLI Setup

### Installation
From a shell prompt:  `pip install awscli`

### Setup AWS Access Keys
1. Log into the AWS console ([https://mas-dse.signin.aws.amazon.com/console](https://mas-dse.signin.aws.amazon.com/console))
2. Go to the users list: ([https://console.aws.amazon.com/iam/home#/users](https://console.aws.amazon.com/iam/home#/users))
3. In the user list, find your username and click it
4. Select the “Security Credentials” tab
5. In the “Access Keys” section, click the “Create Access Key” button
 (Unless you have the secret key written down, any old access keys are worthless)
6. Save the CSV file and/or copy the Access Key and Secret Access Key

### Configure AWS CLI
1. From the shell prompt: `aws configure`
2. When prompted, enter your access key and secret access key
3. For default region, enter:  `us-west-1`
4. Accept the default (`[none]`) for the output format.

## Download From Bucket Using AWS CLI
After you have performed the setup instructions above, you can download files from the buckets directly to your local system.

**WARNING: Make sure you know _exactly_ what you are downloading or you may fill up your hard drive.**
	
Example, download the traffic metadata (smallish): `aws s3 sync s3://dse-team2-2014/dse_traffic/meta .`

This will download all of your files. It will also delete files in your current directory if they don't exist on S3, but it won't change or delete any files on S3.

More documentation on AWS CLI S3 command options: [http://docs.aws.amazon.com/cli/latest/reference/s3/index.html](http://docs.aws.amazon.com/cli/latest/reference/s3/index.html)

## Other AWS CLI Commands

[http://docs.aws.amazon.com/cli/latest/index.html](http://docs.aws.amazon.com/cli/latest/index.html)
