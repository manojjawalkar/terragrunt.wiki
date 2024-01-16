# Keep provider versions consistent across deployments

## Pre-requisite
This tutorial assumes Terraform and Terragrunt is installed and that you've an AWS account and aws cli set up on local machine. So the authentication part with AWS is taken care automatically by reading your `~/.aws/credentials` directory

## What we are trying to solve
We are trying tosolve two issues here
1. Reducing redundant code
2. Provider version consistency

This is part 2 of the series, refer to [part 1](https://github.com/manojjawalkar/terragrunt/wiki/Setting-terraform-provider-version-using-a-config-file) if you want to just pin the provider version.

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

Now to keep your configuration DRY, you can manage all of your provider versions in one place. Currently we have same code under Production and Test environments for `providers.tf` file and for `aws_resource_*.tf`

## Contents of Production-env/aws_resource_prod.tf
We want to provision an EC2 instance which should use certain AMI and the instance type. These values will be picked from the `variables.tf` file.

    resource "aws_instance" "app_server" {
        ami           = var.aws_ami
        instance_type = var.aws_instance_type
        
        tags = {
            Name = var.aws_ec2_tag
        }
    }

## Contents of Production-env/providers.tf
Specifying aws region and the provider version to be used. Here we're pinning the aws version to `5.23.0` and region to Mumbai using `var.aws_region` variable

    terraform {
      required_providers {
        aws = {
          source = "hashicorp/aws"
          version = "5.23.0"
        }
      }
    }
    
    provider "aws" {
      region = var.aws_region
    } 

## Contents of Test-env/providers.tf
Specifying aws region and the provider version to be used. Here we're pinning the aws version to `5.23.0` and region to Singapore using `var.aws_region` variable

    terraform {
      required_providers {
        aws = {
          source = "hashicorp/aws"
          version = "5.23.0"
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

In order to make our configuration DRY and keeping the resource provider version pinned to a specific version we'll be using `Terragrunt`. The second issue of maksing sure the provider version is consistent across all your deployment will be resolved as part of DRY. 

# Making our config DRY using Terragrunt
We need to make some changes in our directory structure. So our directory will look like below.

    .
    ├── providers.hcl  
    ├── Production-env
    │   ├── aws_resource_prod.tf
    |   ├── terragrunt.hcl  
    │   └── variables.tf
    │   
    └── Test-env
        ├── aws_resource_test.tf
        ├── terragrunt.hcl  
        └── variables.tf

Basically we've done three changes in our directory
1. Deleted the `providers.tf` files from both the environments
2. Created `terragrunt.hcl` file under both the environments.
3. Created a `providers.hcl` file in the root (parent directory for both Prod and Test) directory

So we've removed the providers.tf files from both Production and Test environments and we created a single file called `providers.hcl` in our root directory. In this file we'll ask terragrunt to generate the provider.tf file and place them in the prod or test environment depending on where we run the command. Fir this we are using terragrunt [generate](https://terragrunt.gruntwork.io/docs/reference/config-blocks-and-attributes/#generate) block. 

## Contents of providers.hcl file
    generate "providers" {
      path      = "providers.tf"
      if_exists = "overwrite_terragrunt"
      contents  = <<EOF
        terraform {
          required_providers {
           aws = {
              source = "hashicorp/aws"
              version = "5.23.0"
           }
          }
        }
        provider "aws" {
        	region = var.aws_region
        }
        EOF
    }

Here in the generate block we are using three arguments 
* `path` - path is where we want the file to be generated. In our example it will generate in the working directory (where terraform command is run).

* `if_exists` - What to do if the file to be generated is already present. In our case we overwrite the existing file if it was generated by terragrunt; otherwise, it will throw an error

* `contents` - The contents of the file that we are going to generate.

The contents argument has exactly the same contents that we had in our [providers.tf](https://github.com/manojjawalkar/terragrunt/wiki#contents-of-test-envproviderstf) earlier

## Contents of terragrunt.hcl file
    locals{
    	versions = read_terragrunt_config(find_in_parent_folders("providers.hcl"))
    }

    generate = local.versions.generate

Here we used the terragrunt [locals](The locals block is used to define aliases for Terragrunt expressions that can be referenced within the configuration.) block. This block is used to define aliases for terragrunt expressions that can be referenced within the configuration. In our example, we are using versions as a local variable then we are using it in generate.

To initialize the versions variable we are using `read_terragrunt_config` built-in function which parses the terragrunt config at the given path and serializes the result into a map that can be used to reference the values of the parsed config. For example, we can use it as `read_terragrunt_config("/path/to/some/file")`. In our case we are generating the path using another built-in terragrunt function called `find_in_parent_folders()` which searches up the directory tree from the current terragrunt.hcl file and returns the absolute path to the first terragrunt.hcl in a parent folder or exit with an error if no such file is found.

The same file goes into the test environment so copy the terragrunt.hcl file in the test environment. Make sure your directory structure looks like the same as mine. 

# Running the terragrunt commands

## terragrunt init

First we will provision the EC2 instance in the test environment.

So cd to Test-env directory and run terragrunt init. 

NOTE: I am using alias tg for terragrunt. 

<img width="820" alt="image" src="https://github.com/manojjawalkar/terragrunt/assets/13977043/2b46c618-bc38-4f77-b3bd-2da41463a464">

In the above snippet we can see terraform is trying to find the `v5.23.0` version of AWS which is what we used in `providers.hcl` file. Same version will be used irrespective of the environments you are in. So if you switch to the prod environment and initialize terraform, it will download the same version of AWS provider. This way we can make sure that the version is consistent across all your deployments. Also the version won't change in future because terraform has locked that version. 

***

## terragrunt plan

`terragrunt plan` will show you what changes are going to be made to your deployment. In our case, we see an EC2 instance is going to be created.

<img width="539" alt="image" src="https://github.com/manojjawalkar/terragrunt/assets/13977043/60189c4c-a98a-4442-940c-91219a8a4a15">

***

## terragrunt apply

If the plan did not throw any errors we can run `terragrunt apply` to actually provision the EC2 instance on AWS cloud

NOTE: Some part of the `terragrunt apply` command is skipped as it will, most of the time, be similar to the `terragrunt plan` command. So the below snippet shows you the part after plan 

<img width="758" alt="image" src="https://github.com/manojjawalkar/terragrunt/assets/13977043/df95531e-fc81-421a-bf71-b670a078a955">

***

# Directory Structure after running terragrunt apply
Now if we take a look at the directory structure we'll see few additional files which are generated by terragrunt

    .
    ├── providers.hcl  
    ├── Production-env
    │   ├── aws_resource_prod.tf
    |   ├── terragrunt.hcl  
    │   └── variables.tf
    │   
    └── Test-env
        ├── aws_resource_test.tf
        ├── terragrunt.hcl  
        ├── variables.tf
        ├── providers.tf
        ├── terraform.tfstate.backup
        └── terraform.tfstate


Three new files have been added
1. `providers.tf`
2. `terraform.tfstate`
3. `terraform.tfstate.backup` 

These files are auto generated. The `providers.tf` file is generated by terragrunt as per our instructions which we provided in root `providers.hcl` file. Terragrunt adds a comment stating this file is generated by terragrunt with an unique ID. Here are the contents of the `providers.tf` file

    # Generated by Terragrunt. Sig: nIlQXj57tbuaRZEa
    terraform {
      required_providers {
       aws = {
          source = "hashicorp/aws"
          version = "5.23.0"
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

***

EC2 instance running on the AWS
<img width="972" alt="image" src="https://github.com/manojjawalkar/terragrunt/assets/13977043/bd933eb8-e391-45c6-90ff-4d058dacd63a">

***

## Destroying all the resources created 
### terragrunt destroy
When you no longer

    manojjawalkar@Manojs-MacBook-Pro Test-env % tg destroy
    aws_instance.test_server: Refreshing state... [id=i-0c63179c9d07709fd]
    
    Terraform used the selected providers to generate the following execution
    plan. Resource actions are indicated with the following symbols:
      - destroy
    
    Terraform will perform the following actions:
    
      # aws_instance.test_server will be destroyed
      - resource "aws_instance" "test_server" {
          - ami                                  = "ami-05c0f5389589545b7" -> null
    .
    <SKIPPED SOME PART>
    .
    .
    .
              - volume_type           = "gp3" -> null
            }
        }
    
    Plan: 0 to add, 0 to change, 1 to destroy.
    
    Do you really want to destroy all resources?
      Terraform will destroy all your managed infrastructure, as shown above.
      There is no undo. Only 'yes' will be accepted to confirm.
    
      Enter a value: yes
    
    aws_instance.test_server: Destroying... [id=i-0c63179c9d07709fd]
    aws_instance.test_server: Still destroying... [id=i-0c63179c9d07709fd, 10s elapsed]
    aws_instance.test_server: Still destroying... [id=i-0c63179c9d07709fd, 20s elapsed]
    aws_instance.test_server: Still destroying... [id=i-0c63179c9d07709fd, 30s elapsed]
    aws_instance.test_server: Destruction complete after 40s
    
    Destroy complete! Resources: 1 destroyed.






