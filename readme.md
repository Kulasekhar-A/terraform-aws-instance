# Terraform AWS Instance

 This module create EC2 instance in AWS.

 ## Inputs
* project - (Required) string type , user must provide project name ex: roboshop, expense etc.
* environment - (Required) string type , user must provide environment ex: dev,uat,prod etc.
* ami_id - (Required) string type , user must provide ami id of the instance.
* instance_type - (Optional) string type , default value is t3.micro. Users can override.
* sg_ids - (Required) list of string type , user must provide list of security group ids instance we have.
* tags - (Optional) map type , user can provide the tags they want to have

## Outputs
* instance_id - ID of the instance created
* public_ip - Public_IP of the instance created
* private_ip - Private_IP of the instance created
