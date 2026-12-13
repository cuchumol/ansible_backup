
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
ansible-playbook -i inventory.ini -l sw2 -e "config_file=2025-11-07_20-12-13_startup.cfg" rollback_config.yml
``` 
### Installation
1. Clone the repo
```bash
git clone https://github.com/cuchumol/ansible_backup  
cd ansible_backup  
```
2. Install system dependencies
```bash
sudo apt update && sudo apt install -y python3 python3-venv python3-pip sshpass git libssh-dev
``` 
3. Create and activate a virtual enviroment
```bash
python3 -m venv venv  
source venv/bin/activate  
```
4. Install python dependencies
```bash
pip install -r requirements.txt  
ansible-galaxy collection install -r requirements.yml
```
5. Create .env file and fill in all variables
6. Export enviroment variables
```bash
set -a
source .env
set +a
```
7. Create required directories
```bash
mkdir logs
mkdir backups
```
8. Generate ssh-key and copy pub key to backup server
```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/sftp_key
ssh-copy-id username@backup_server_host_ip
```
9. Edit ~/.ssh/config file
```bash
Host backup_server_host_ip
    User username
    IdentityFile ~/.ssh/sftp_key
    IdentitiesOnly yes
```
10. The backups/ directory stores current running and startup configurations of network devices. You can link it to a separate Git repository to automatically push updated configs. Additionally, you can configure automatic Telegram notifications whenever a configuration file changes. You need to create Repository secrets: TELEGRAM_BOT_TOKEN and TELEGRAM_CHAT_ID. Also you need to create a workflow file .github/workflows/notify_tg.yml in your backup repository:
     ```bash
name: Notify Telegram on config changes

on:
  push:
    paths:
      - '**/*.cfg'

jobs:
  notify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repo
        uses: actions/checkout@v3

      - name: Send Telegram message
        env:
          BOT_TOKEN: ${{ secrets.TELEGRAM_BOT_TOKEN }}
          CHAT_ID: ${{ secrets.TELEGRAM_CHAT_ID }}
        run: |
          git fetch origin ${{ github.ref }} --depth=2
          PREV_COMMIT=$(git rev-parse HEAD~1 || echo "")
          if [ -z "$PREV_COMMIT" ]; then
            echo "No previous commit, skipping."
            exit 0
          fi

          # list of changed config files
          CHANGED_FILES=$(git diff --name-only $PREV_COMMIT HEAD | grep '\.cfg$' || true)

          # post in tg
          COMMIT_MESSAGE=$(git log -1 --pretty=%B)
          COMMIT_HASH=$(git rev-parse --short HEAD)
          REPO="${{ github.repository }}"
          URL="https://github.com/$REPO/commit/$COMMIT_HASH"

          TEXT=$(echo -e " Backup updated\nRepo: $REPO\nCommit: $COMMIT_HASH\nMessage: $COMMIT_MESSAGE\nChanged files:\n$CHANGED_FILES\n\n$URL")

          curl -s -X POST https://api.telegram.org/bot$BOT_TOKEN/sendMessage \
            -d chat_id="$CHAT_ID" \
            -d text="$TEXT"
``` 
11. You can schedule automatic configuration saves and backups in crontab 
```bash
0 21 * * * cd /home/test/test && /bin/bash -c 'set -a; . ./.env; set +a; /home/test/test/venv/bin/ansible-playbook -i inventory.ini playbooks/set_startup.yml' >> /home/test/test/logs/set_startup.log 2>&1
0 22 * * * cd /home/test/test && /bin/bash -c 'set -a; . ./.env; set +a; /home/test/test/venv/bin/ansible-playbook -i inventory.ini playbooks/2backup.yml' >> /home/test/test/logs/2backup.log 2>&1
```
