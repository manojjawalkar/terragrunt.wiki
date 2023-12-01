# Modules
Every terraform code is essentially a module but to use it as a module we need to change few things. Basically, we need to remove all hard coded values and make use of parameters. Modules are useful when you have similar code across your environmants (Prod/Dev/Test etc) and you don't want to repeat yourself. Below is an example of how modules can be helpful in acheiving DRY configuration.

Let's take a simple example where you want to provision an EC2 instance. You have two environments Prod and Dev. The directory structure currently looks like
```
.
├── Dev
│   ├── ec2.tf
│   └── providers.tf
└── Prod
    ├── ec2.tf
    └── providers.tf

```
The contents of `ec2.tf` and `providers.tf` files is same across environments. So essentially we are repeating ourselves.
## ec2.tf
```
resource "aws_instance" "demo_instance" {
  ami = "ami-05c0f5389589545b7"
  instance_type = "t2.micro"
}
```
## providers.tf
```
provider "aws" {
  region = "ap-south-1"
}
```

To make our code DRY using modules, we will create single ec2.tf file and place it inside a folder which can then be used by both Prod and Dev environments. Let's create a folder named `modules/ec2/` and place the `ec2.tf` file inside it. 
```
.
├── Dev
│   ├── ec2.tf
│   └── providers.tf
├── Prod
│   ├── ec2.tf
│   └── providers.tf
└── modules
    └── ec2
        └── ec2.tf
```
Now we can change the contents of ec2.tf under Dev and Prod. Let's first make changes under Dev environment. We will use module block which has a source parameter where we will point it to the `modules/ec2.tf` file. Modify the `ec2.tf` file to use module as below.

## ec2.tf
```
module "ec2_module" {
  source = "../modules/ec2"
}
```

Now run the terraform init to verify it works. Change the directory to Prod and run init
```
tf init                             

Initializing the backend...
Initializing modules...
- ec2_module in ../modules/ec2

Initializing provider plugins...
- Reusing previous version of hashicorp/aws from the dependency lock file
- Using previously-installed hashicorp/aws v5.29.0

Terraform has been successfully initialized!
```
Note the output is a bit different than usual. It says `initializing modules...` then it tells you the name of the module that it is going to initialize `ec2_module` (this is the name we gave to our module when we created it) and finally the path of the module it used to initialize `in ../modules/ec2`

We can do the same under Dev environment to make it use of a module. So copy the `Prod/ec2.tf` file and replace it with `Dev/ec2.tf` file. Now both the Prod and Dev environemnts are using the same configuration for the EC2 instance which is defined under `module/e2/ec2.tf` file. Ideally, the configuration across environments varies. Let's assume we want a higher capacity EC2 instance for our Dev environment. You cannot directly add an argument instance_type below the source argument as it is going to throw an error.

## Dev/ec2.tf
```
module "ec2_module" {
  source = "../modules/ec2"
  instance_type = "t2.medium"
}
```
Running plan throws error -
```
╷
│ Error: Unsupported argument
│ 
│   on ec2.tf line 3, in module "ec2_module":
│    3:   instance_type = "t2.medium"
│ 
│ An argument named "instance_type" is not expected here.
```

This is because our ec2 module has hard coded the vaule of instance_type. We need to make use of variables for it to work. Let's change the `modules/ec2/ec2.tf` file to use a variable for instance_type. We will need to create a `variables.tf` file under `modules/ec2/` directory where we declare the variable.

## modules/ec2/variables.tf
```
variable "instance_type" {
  default = "t2.micro"
}
```

## modules/ec2/ec2.tf
```
resource "aws_instance" "demo_instance" {
  ami = "ami-05c0f5389589545b7"
  instance_type = "${var.instance_type}"
}
```

Now if we run the plan under Dev/ directory, it should pass and notice the vaule of instance_type it should be t2.medium

## Output of terraform plan

```
% terraform plan

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # module.ec2_module.aws_instance.demo_instance will be created
  + resource "aws_instance" "demo_instance" {
      + ami                                  = "ami-05c0f5389589545b7"
      + arn                                  = (known after apply)
      + associate_public_ip_address          = (known after apply)
      + availability_zone                    = (known after apply)
      + cpu_core_count                       = (known after apply)
      + cpu_threads_per_core                 = (known after apply)
      + disable_api_stop                     = (known after apply)
      + disable_api_termination              = (known after apply)
      + ebs_optimized                        = (known after apply)
      + get_password_data                    = false
      + host_id                              = (known after apply)
      + host_resource_group_arn              = (known after apply)
      + iam_instance_profile                 = (known after apply)
      + id                                   = (known after apply)
      + instance_initiated_shutdown_behavior = (known after apply)
      + instance_lifecycle                   = (known after apply)
      + instance_state                       = (known after apply)
      + instance_type                        = "t2.medium"
      + ipv6_address_count                   = (known after apply)
      + ipv6_addresses                       = (known after apply)
      + key_name                             = (known after apply)
      + monitoring                           = (known after apply)
      + outpost_arn                          = (known after apply)
      + password_data                        = (known after apply)
      + placement_group                      = (known after apply)
      + placement_partition_number           = (known after apply)
      + primary_network_interface_id         = (known after apply)
      + private_dns                          = (known after apply)
      + private_ip                           = (known after apply)
      + public_dns                           = (known after apply)
      + public_ip                            = (known after apply)
      + secondary_private_ips                = (known after apply)
      + security_groups                      = (known after apply)
      + source_dest_check                    = true
      + spot_instance_request_id             = (known after apply)
      + subnet_id                            = (known after apply)
      + tags_all                             = (known after apply)
      + tenancy                              = (known after apply)
      + user_data                            = (known after apply)
      + user_data_base64                     = (known after apply)
      + user_data_replace_on_change          = false
      + vpc_security_group_ids               = (known after apply)
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```
