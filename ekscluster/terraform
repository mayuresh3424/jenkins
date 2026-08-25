provider "aws" {
  region = "us-east-1"
}


resource "aws_eks_cluster" "eks_cluster" {
    name = "cluster-1"


    access_config {
        authentication_mode = "API"
    }

    role_arn = aws_iam_role.cluster.arn
    version = "1.36"

    vpc_config {
        subnet_ids = [
            "subnet-01c7a99b163786516",
            "subnet-0cdbfa79767fdbbe6",
            "subnet-05f43d249c92b851a"
   ]
            
    }

    depends_on = [
        aws_iam_role_policy_attachment.cluster_AmazonEKSClusterPolicy,

    ]

}

resource "aws_iam_role" "cluster" {
  name = "eekksscluster-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"

    Statement = [
      {
        Action = [
          "sts:AssumeRole",
          "sts:TagSession"
        ]

        Effect = "Allow"

        Principal = {
          Service = "eks.amazonaws.com"
        }
      }
    ]
  })
}

resource "aws_iam_role_policy_attachment" "cluster_AmazonEKSClusterPolicy" {
    policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
    role       = aws_iam_role.cluster.name
}
