# Terragrunt
## Pin Provider version across multiple environments
Part of keeping your configuration DRY you can manage all of your provider versions in one place.

## What we are trying to solve
Suppose you've production and testing environment and in both environments you are using aws provider plugin as shown below:

    .
    ├── Production-env
    │   ├── aws_resource_prod.tf
    │   ├── providers.tf
    │   └── variables.tf
    │   
    └── Test-env
        ├── aws_resource_test.tf
        ├── providers.tf
        └── variables.tf

## Contents of Production-env/aws_resource_prod.tf
We want to provision an EC2 instance which should use certain AMI and the instance type. These values will be picked from the variables.tf file.

    resource "aws_instance" "app_server" {
        ami           = var.aws_ami
        instance_type = var.aws_instance_type
        
        tags = {
            Name = var.aws_ec2_tag
        }
    }

## Contents of Production-env/providers.tf
Specifying aws region and the provider version to be used. Here we're pinning the aws version to `5.21.0` and region to Mumbai using `var.aws_region` variable

    terraform {
      required_providers {
        aws = {
          source = "hashicorp/aws"
          version = "5.21.0"
        }
      }
    }
    
    provider "aws" {
      region = var.aws_region
    } 

## Contents of Test-env/providers.tf
Specifying aws region and the provider version to be used. Here we're pinning the aws version to `5.21.0` and region to Singapore using `var.aws_region` variable

    terraform {
      required_providers {
        aws = {
          source = "hashicorp/aws"
          version = "5.21.0"
        }
      }
    }
    
    provider "aws" {
      region = var.aws_region
    } 

If you see the contents of Production-env/providers.tf and Test-env/providers.tf are exactly same. We're repeating our code twice. Also, the Production-env/aws_resource_prod.tf and Test-env/aws_resource_test.tf are same. The only thing that changes is the `variables.tf` file under test environment which has test environment specific configurations. For example, instance type will be `instance_type = t2.small` and `aws_region = ap-southeast-1` the tag associated with the instance will be changed to `default = "Test_Instance"`

## Contents of Production-env/variables.tf file
    variable "aws_region" {
        	description = "Mumbai Region"
        	type = string
        	default = "ap-south-1"
    }
    
    variable "aws_ami" {
            default = "ami-05c0f5389589545b7"
            type = string
            description = "AMI Amazon Linux 2023 AMI"
    }
    
    variable "aws_ec2_tag" {
            description = "Name used to tag our EC2 instance"
            type = string
            default = "Production_Instance"
    }
    
    variable "aws_instance_type" {
            description = "Type of our EC2 instance for production environment"
            type = string
            default = "t2.large"
    }

In order to make our configuration DRY and keeping the resource provider version pinned to a specific version we'll be using `Terragrunt`.

# Making our config DRY using Terragrunt
We need to make some changes in our directory structure. So our directory will look like below.

    .
    ├── providers.hcl
    ├── Production-env
    │   ├── aws_resource_prod.tf
    │   └── variables.tf
    │   
    └── Test-env
        ├── aws_resource_test.tf
        └── variables.tf

We've removed the providers.tf files from both Production and Test environments and we created a single file called `providers.hcl` in our root directory. In this file we'll ask terragrunt to generate the provider.tf file and place them in the prod or test environment depending on where we run the command. We are using terragrunt [generate](https://terragrunt.gruntwork.io/docs/reference/config-blocks-and-attributes/#generate) block. 

## Contents of providers.hcl file
    generate "providers" {
      path      = "providers.tf"
      if_exists = "overwrite_terragrunt"
      contents  = <<EOF
        terraform {
          required_providers {
           aws = {
              source = "hashicorp/aws"
              version = "5.22.0"
           }
           local = {
              source = "hashicorp/local"
              version = "2.3.0"
           }
          }
        }
        provider "aws" {
        	region = var.aws_region
        }
        EOF
    }




