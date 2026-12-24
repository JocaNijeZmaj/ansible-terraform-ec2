# AWS EC2 Docker host with Terraform and Ansible

An infrastructure-as-code exercise: Terraform builds a small AWS network with one EC2 instance, and Ansible turns that instance into a Docker host.

## What it does

**Terraform** ([`main.tf`](main.tf), region `us-west-2`)

- A VPC, a subnet, an internet gateway and a default route
- Security groups for SSH (22) and HTTP (80)
- An EC2 instance with a public IP, using the most recent matching Amazon Linux 2 AMI (looked up at plan time, not hard-coded)

**Ansible** ([`Ansible/playbook.yaml`](Ansible/playbook.yaml))

- Installs Docker with `yum`
- Downloads Docker Compose 1.22.0 to `/usr/local/bin`
- Starts the Docker service
- Adds `ec2-user` to the `docker` group and resets the SSH connection

**Scope:** the project prepares a Docker-ready host. It does not include or deploy an application, so nothing answers on port 80 after a run.

## Prerequisites

- An AWS account, with credentials in the `default` AWS CLI profile
- Terraform and Ansible on your machine
- An EC2 key pair named `Ubuntu` in `us-west-2` (the name is set in `main.tf`)

## Usage

These resources can incur AWS charges.

1. Provision the infrastructure. The variables have no defaults, so supply them in a local `terraform.tfvars` (ignored by Git). Example values:

   ```hcl
   vpc_cidr_block    = "10.0.0.0/16"
   subnet_cidr_block = "10.0.10.0/24"
   avail_zone        = "us-west-2a"
   env_prefix        = "dev"
   instance_type     = "t2.micro"
   ```

   ```bash
   terraform init
   terraform plan
   terraform apply
   ```

2. Put the private key at `Ansible/Ubuntu.pem` (ignored by Git) and restrict it with `chmod 400 Ansible/Ubuntu.pem`.

3. Replace the IP address in [`Ansible/hosts`](Ansible/hosts) with your instance's public IP. Terraform does not output it, so copy it from the EC2 console.

4. Configure the instance:

   ```bash
   cd Ansible
   ansible-playbook playbook.yaml
   ```

5. Remove the resources when you are done:

   ```bash
   terraform destroy
   ```

## Limitations

- SSH is open to `0.0.0.0/0`. Restrict it to your own IP before real use.
- SSH host key checking is disabled in `ansible.cfg`.
- The inventory is static and expects Python at `/usr/bin/python3.7`.
- Amazon Linux 2 was scheduled to reach end of support in June 2026, and Docker Compose 1.22.0 is long outdated.
- Docker is started but not enabled at boot.
- The Compose download is not checksum-verified.
- Terraform state is local, and provider versions are not pinned.
