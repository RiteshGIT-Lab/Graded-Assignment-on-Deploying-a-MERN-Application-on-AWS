# Graded-Assignment-on-Deploying-a-MERN-Application-on-AWS
Gain practical experience in deploying a MERN stack application on AWS using infrastructure automation with Terraform and configuration management with Ansible.

## Part 1: Infrastructure Setup with Terraform
1- Prepare Terraform Variables
Copy terraform/terraform.tfvars.example to terraform/terraform.tfvars.
Update at least these values:
allowed_ssh_cidr = your public IP in /32 format
key_pair_name = your existing EC2 key pair
2. Provision AWS Infrastructure
Run from the terraform directory:

terraform init
terraform validate
terraform plan
terraform apply
<img width="1252" height="439" alt="Terraform Plan snapshot" src="https://github.com/user-attachments/assets/6551162b-5760-4e34-bd32-00b63c94a209" />
<img width="1263" height="675" alt="Terraform deployment completed snapshot" src="https://github.com/user-attachments/assets/898c986a-2702-46fe-8660-dc40c983e033" />
3. Capture Terraform Outputs
<img width="1270" height="100" alt="Capture Terraform Outputs snapshot" src="https://github.com/user-attachments/assets/340ee265-89c4-4598-84e7-fe5dd919ac41" />

4. Configure Ansible Inventory
Edit ansible/inventory.ini and set:

web-server ansible_host = web_instance_public_ip
db-server ansible_host = db_instance_private_ip
ansible_ssh_common_args ProxyJump host = web_instance_public_ip
ansible_ssh_private_key_file = your .pem path
5. Set MongoDB Credentials
Edit ansible/group_vars/all.yml:

mongo_app_password
mongo_admin_password
Use strong passwords before deployment.

6. Run Ansible Deployment
Run from the ansible directory:

ansible-playbook -i inventory.ini site.yml

<img width="1246" height="730" alt="Ansible Deployment Snapshot" src="https://github.com/user-attachments/assets/b88003bd-f09e-4c4c-a83f-9e6f831370fc" />

7. Validate Application

   Open: http://54.177.219.251/
Check API health: http://54.177.219.251/api/hello
<img width="793" height="448" alt="Output image snapshot" src="https://github.com/user-attachments/assets/0bbbcccf-4b57-4b13-84eb-fa331bb4eae4" />






