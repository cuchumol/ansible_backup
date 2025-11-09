
# Huawei Ansible Backup Automation
This project automates configuration backups for Huawei CloudEngine switches using **Ansible**.  
It saves running and startup configurations locally, on a backup server, and optionally pushes them to a separate GitHub repository.
  
### Variables (.env)
- HUAWEI_USERNAME - Username of ssh access to huawei switch  
- HUAWEI_PASSWORD - Password of ssh access to huawei switch  
- BACKUP_SERVER_USER - Username for ssh access to backup server  
- BACKUP_SERVER_PASSWORD - Password for ssh access to backup server  
- BACKUP_SERVER_IP - IP of ssh backup server  
- SFTP_USERNAME - Username for sftp huawei TO switch  
- SFTP_PASSWORD - Password for sftp access to huawei switch  
- GITHUB_USER -  GitHub username for backup repo  
- GITHUB_TOKEN - Personal access token for GitHub repo  
### Usage
- set_startup.yml saves current configurations and sets them as startup configurations  
- 2backup.yml perfowms two tasks:  
  - backup_config.yml copies running and startup configurations to the controller and backup server  
  - push_github.yml pushes configurations to a seperate github repo   
- rollback_config.yml loads a selected configuration version, sets it as startup configuration and reboots the device   
Example:  
```bash
ansible-playbook -i inventory.yml -l sw2 -e "config_file=2025-11-07_20-12-13_startup.cfg" rollback_config.yml
``` 
### Installation
1. Clone the repo
<pre> ```
git clone https://github.com/cuchumol/ansible_backup  
cd ansible_backup  
``` </pre>
3. Install dependencies
<pre> ```
sudo apt update && sudo apt install -y python3 python3-venv python3-pip sshpass git
``` </pre>
5. Create and activate virtual enviroment  
<pre> ```
python3 -m venv venv  
source venv/bin/activate  
``` </pre>
6. Install python dependencies
<pre> ```
pip install -r requirements.txt  
``` </pre>
7. Fill variables in .env file
8. Export variables
<pre> ```
set -a
source .env
set +a
``` </pre>
9. Create directories
mkdir logs
mkdir backups
10. The backup server saves the versions of running and startup configurations.
11. Generate ssh-key and copy pub key on the backup server
ssh-keygen -t rsa -b 4096 -f ~/.ssh/sftp_key
ssh-copy-id username@backup_server_host_ip
12. Edit ~/.ssh/config file
Host backup_server_host_ip
    User username
    IdentityFile ~/.ssh/sftp_key
    IdentitiesOnly yes
13. Directory "backups" is used for saving reserv copies of network devices' configurations. These copies are pushed in a seperate git repo. You need to create a git repo and activate git in this directory.
14. You can scheldule save current configurations and backup them with help of crontab
0 21 * * * cd /home/test/test && /home/test/test/venv/bin/ansible-playbook -i inventory.yml playbooks/set_startup.yml >> /home/test/test/logs/set_startup.log 2>&1
0 22 * * * cd /home/test/test && /home/test/test/venv/bin/ansible-playbook -i inventory.yml playbooks/2backup.yml >> /home/test/test/logs/2backup.log 2>&1

