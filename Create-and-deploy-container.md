`aws configure` ввести ключи и регион, в котором репо

`docker tag hello-world aws_account_id.dkr.ecr.region.amazonaws.com/hello-repository`

`aws ecr get-login-password | docker login --username AWS --password-stdin aws_account_id.dkr.ecr.region.amazonaws.com`

`docker push aws_account_id.dkr.ecr.region.amazonaws.com/hello-repository`
