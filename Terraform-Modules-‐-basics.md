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

To make our code DRY using modules, we will create single ec2.tf file and place it inside a folder which can then be used by both Prod and Dev environments. Let's create a folder named `modules/ec2/` and place the ec2.tf file inside it. 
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
Now we can change the contents of ec2.tf under Dev and Prod. Let's first make changes under Dev environment. We will use module block which has a source parameter where we will point it to the `modules/ec2.tf` file. Modify the ec2.tf file to use module as below.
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

