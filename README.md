# Terraform scripts to test Bluelock on ECS Fargate

### Requirements
1. Terraform ([instructions to install](https://developer.hashicorp.com/terraform/install))
2. AWS CLI configured
3. socat

### Steps to test
1. Clone the repo
2. The base-infra folder contains the script to create all the required resources on AWS for testing (VPC, EC2 instance, ECS cluster etc.) and template for the task definition.
    ```bash
    cd base-infra
    terraform init
    terraform apply
    ```
    terraform apply will ask for 2 things
    - Join token to onboard the control plane node on demo env
    - SSH key to use for EC2 instance
3. The test-task folder contains the script to create a service with 2 tasks
    ```bash
    cd test-task
    terraform init
    terraform apply
    ```
4. After all resources and tasks are up and running, apply the [policy](./policy.yaml) to the cluster from SaaS and activate the policy.
5. After policy is applied, connect to the task using the task's public IP
    ```bash
    socat - TCP:<task-ip>:1337
    ```
6. Violate the policy
    ```bash
    ls /etc/ssl/certs
    ```
7. Do the same for other task as well (optional)
8. You will get permission denied. See the alert on SaaS.