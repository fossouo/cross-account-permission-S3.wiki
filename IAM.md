Welcome to the cross-account-permission-S3 wiki!

We have two accounts A & B. 

1. Account A owns a s3 bucket, we want to allow account B to have access to this bucket. 

1.1 Create role in account B : 

    * EMR Cluster Role 
    * EMR Instance Cluster Role

1.2 Create Policy in account B and associate it to the role previously created. 

    * DataPipeline Policy 

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:*"
            ],
            "Resource": "arn:aws:s3:::AccountA-Bucket/*"
        }
    ]
}

2. In Account A, create a bucket Policy on S3 service 

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "arn:aws:iam::511054331259:role/DataPipelineDefaultRole",
                    "arn:aws:iam::511054331259:role/DataPipelineDefaultResourceRole"
                ]
            },
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::AccountA-Bucket"
        },
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "arn:aws:iam::511054331259:role/DataPipelineDefaultRole",
                    "arn:aws:iam::511054331259:role/DataPipelineDefaultResourceRole"
                ]
            },
            "Action": "s3:*",
            "Resource": "arn:aws:s3:::AccountA-Bucket/*"
        }
    ]
}
