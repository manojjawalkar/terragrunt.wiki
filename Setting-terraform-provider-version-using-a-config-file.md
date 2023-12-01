# Pin Provider version part 1
This article shows a way to pin the provider versions (refer [Part 2 - managing multipole environments](https://github.com/manojjawalkar/terragrunt/wiki/Terragrunt-%E2%80%90-Keep-your-code-DRY) if you have multiple environments). In this article, we will see how to use a config file which can be used to set the provider versin along with few other provider specific configurations like aws region.

## Directory Structure

```.
├── aws_resource.tf
├── env.hcl
└── terragrunt.hcl
```
1. **aws_resource.tf** - The file `aws_resource.tf` creates an EC2 instance and the file
2. **env.hcl** - The `env.hcl` is our config file where we will set the aws provider version and aws region. 
3. **terragrunt.hcl** - The `terragrunt.hcl` file is used to generate the `provider_versions.tf` file with the version we want.

## Contents
### aws_resource.tf
```
resource "aws_instance" "demo_instance" {
  ami = "ami-05c0f5389589545b7"
  instance_type = "t2.micro"
}
```
### env.hcl
```
locals {
  aws_region = "ap-south-1"
  aws_provider_version = "5.24.0"
}
```
### terragrunt.hcl
```
locals {
  env_vars = read_terragrunt_config("env.hcl")
  aws_region = local.env_vars.locals.aws_region
  aws_provider_version = try(local.env_vars.locals.aws_provider_version,"5.25.0")
}


generate "providers" {
  path = "provider_versions.tf"
  if_exists = "overwrite_terragrunt"
  contents = <<EOF
    terraform {
      required_providers {
        aws = {
          source = "hashicorp/aws"
          version = "${local.aws_provider_version}"
        }
      }
    }
  EOF
}
```
We have defined two different versions of aws provider `v5.24.0` in `env.hcl` and `v5.25.0` in `terragrunt.hcl` file. The local variable `aws_provider_version = try(local.env_vars.locals.aws_provider_version,"5.25.0")` in `terragrunt.hcl` file says try to find the variable `aws_provider_version` inside `env.hcl` file and if that is no present then use the default vaule as `5.25.0`. Currently we have set the `aws_provider_version` variable inside `env.hcl` so it should pick that up and use version `5.24.0`. Let us run `terragrunt init` to verify which version it is picking up.

## init
```
% terragrunt init

Initializing the backend...

Initializing provider plugins...
- Finding hashicorp/aws versions matching "5.24.0"...
- Installing hashicorp/aws v5.24.0...
- Installed hashicorp/aws v5.24.0 (signed by HashiCorp)
```
So it has picked up the expected version. Now let us comment out the `aws_provider_version` variable inside `env.hcl` and this time it should pick up the default specified version `5.25.0`

Modified env.hcl file - 
```
locals {
  aws_region = "ap-south-1"
 #aws_provider_version = "5.24.0"
}
```
## Runing init again. 
This time you'll have to use the `--upgrade` flag to avoid reusing previous version of aws from the dependency lock file.
```
% tg init --upgrade

Initializing the backend...

Initializing provider plugins...
- Finding hashicorp/aws versions matching "5.25.0"...
- Installing hashicorp/aws v5.25.0...
- Installed hashicorp/aws v5.25.0 (signed by HashiCorp)
```

 

 