<<<<<<< HEAD
##  Packer plugin
https://developer.hashicorp.com/packer/integrations/hashicorp/amazon

### Run below command to Install packer plugin
```packer plugins install github.com/hashicorp/amazon```
```
Installed plugin github.com/hashicorp/amazon v1.8.4 in "/Users/sai/.config/packer/plugins/github.com/hashicorp/amazon/packer-plugin-amazon_v1.8.4_x5.0_darwin_amd64"
```

### Run below command to verify
```packer plugins installed```

### Expected Output
```
/Users/sai/.config/packer/plugins/github.com/hashicorp/amazon/packer-plugin-amazon_v1.8.4_x5.0_darwin_amd64
```

### Build Packer Image
```
packer build -var-file="variables.pkrvars.hcl" .
```

### Note by me ####
Packer commands
packer init . [Install plugin]
packer fmt . [Format HCL files]
packer validate . [Validate configuration]
packer build . [Build the AMI]
Check commend AMIs 
aws ec2 describe-images \
  --owners self \
  --region ap-southeast-1 \
  --query 'Images[*].[ImageId,Name,State]' \
  --output table

  #### Sample Structure###
  packer-demo/
│
├── aws_linux_image.pkr.hcl
├── variables.pkr.hcl
├── variables.pkrvars.hcl
└── README.md
=======
# packer-demo
>>>>>>> origin/main
