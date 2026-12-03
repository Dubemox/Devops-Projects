# Project 11: Ansible Configuration Management: Automate Projects 7 to 10

A hands-on project where I learn DevOps by building and running real infrastructure on AWS, and documenting every step along the way.

## Overview

In the earlier projects, I configured servers by hand, one command at a time. In this project, I started automating that work with **Ansible**, a configuration management tool. Ansible connects to servers over SSH and applies the configuration described in files called playbooks, with nothing to install on the servers themselves.

The Jenkins server from [Project 9](https://github.com/Dubemox/Devops-Projects/tree/main/project-9) doubles as the Ansible server, which Ansible calls the **control node**. I write the Ansible code in Visual Studio Code, push it to GitHub using a branch and a pull request, and Jenkins automatically picks up every merged change.

```mermaid
flowchart LR
    V["VS Code (my PC)"] -- "push branch,<br/>pull request, merge" --> G["GitHub<br/>ansible-config-mgt"]
    G -- "webhook" --> J["Jenkins-Ansible server<br/>(Ansible control node)"]
    J -- "SSH (Ansible)" --> N["NFS server (RHEL)"]
    J -- "SSH (Ansible)" --> W["Web servers (RHEL)"]
    J -- "SSH (Ansible)" --> D["DB server (Ubuntu)"]
    J -- "SSH (Ansible)" --> L["Nginx load balancer (Ubuntu)"]
```

## Goals

- Install Ansible and understand its basic concepts
- Describe my servers in an inventory file
- Write and run a first playbook against all of them
- Practice a professional Git workflow: feature branch, pull request, review and merge

## Ansible Concepts

| Term | Meaning |
|------|---------|
| **Control node** | The machine where Ansible is installed and run from |
| **Inventory** | A file that lists the servers Ansible manages, organized into groups |
| **Playbook** | A YAML file that describes what should be done on which servers |
| **Task** | A single action in a playbook, such as installing a package |
| **Module** | The built-in tool a task uses, such as `ansible.builtin.dnf` |

## Environment

| Item | Value |
|------|-------|
| Cloud provider | AWS (free tier) |
| Region | `eu-north-1` |
| Control node | The Jenkins server (Ubuntu `26.4 LTS`), renamed `Jenkins-Ansible` |
| Managed servers | NFS server, two web servers, DB server and Nginx load balancer from Projects 7 to 10 |
| Ansible version | `core 2.20.1` |
| Editor | Visual Studio Code on Windows |

---

## Step 1: Installing and Configuring Ansible on an EC2 Instance

### Renaming the instance

I updated the Name tag of my `Jenkins` EC2 instance to `Jenkins-Ansible`. I use this server to run playbooks.

### Creating the repository

I created a new GitHub repository named `ansible-config-mgt`:

![GitHub repository](repo.png)

### Installing Ansible

```bash
sudo apt update
sudo apt install -y ansible
ansible --version
```

![Ansible version](ansible.png)

### Creating the Jenkins job

I created a freestyle project named `ansible` in Jenkins and configured it to use the new repository. I also added the post-build action to archive the artifacts, so Jenkins keeps the files from each build:

![Git configuration in Jenkins](git-config.png)

### Adding the webhook in the new repository

I added a webhook in the new GitHub repository so every push triggers the `ansible` build in Jenkins:

![Webhook configuration](hook.png)

The webhook was delivered successfully:

![Webhook confirmed](hook-1.png)

### Testing it

I made a change to the README on GitHub, and Jenkins started a build automatically:

![Build triggered by the change](working.png)

---

## Step 2: Preparing the Development Environment Using Visual Studio Code

I already have VS Code installed on my PC. I cloned the new GitHub repository so I can work on it from VS Code:

```powershell
git clone https://github.com/Dubemox/ansible-config-mgt.git
cd ansible-config-mgt
```

![VS Code with the cloned repository](vsc.png)

### Cloning the repository on the Jenkins-Ansible server

I also cloned the repository on the Jenkins-Ansible server:

```bash
cd ~
git clone https://github.com/Dubemox/ansible-config-mgt.git
cd ansible-config-mgt
ls
```

![Repository cloned on the Jenkins-Ansible server](clone.png)

---

## Step 3: Beginning Ansible Development

I created a feature branch and switched to it from the VS Code terminal. Working on a branch keeps the `main` branch clean until the changes are reviewed:

```powershell
git checkout -b feature/prj-11-ansible-config
git branch
```

![Feature branch](branch.png)

### Creating the folders and files

I created a `playbooks` folder and an `inventory` folder, with the files they need:

```powershell
New-Item -ItemType Directory -Name playbooks, inventory
New-Item playbooks/common.yml, inventory/dev.yml, inventory/staging.yml, inventory/uat.yml, inventory/prod.yml
```

![Folders and files](folder.png)

---

## Step 4: Setting Up an Ansible Inventory

Ansible needs to connect to each server over SSH. To avoid copying my private key onto the Jenkins-Ansible server, I loaded the key into my local SSH agent and connected with **agent forwarding**.

I added my key to the agent (on Windows, the OpenSSH Authentication Agent service must be running first):

```powershell
ssh-add C:\path\to\your-key.pem
ssh-add -l
```

![Key added to the SSH agent](success.png)

### Connecting to Jenkins-Ansible with agent forwarding

```powershell
ssh -A ubuntu@<Jenkins-Elastic-IP>
```

![Agent forwarding connection](ssh.png)

> **Note:** Agent forwarding lets the remote server use my SSH keys while I am connected, so I only use it on servers I control.

### Writing the inventory

I updated `inventory/dev.yml` to describe my servers, grouped by role. The RHEL servers use the `ec2-user` login, and the Ubuntu servers use `ubuntu`:

```yaml
all:
  children:
    nfs:
      hosts:
        nfs1:
          ansible_host: <NFS-Server-Private-IP>
          ansible_user: ec2-user
    webservers:
      hosts:
        web1:
          ansible_host: <Web-Server-1-Private-IP>
          ansible_user: ec2-user
        web2:
          ansible_host: <Web-Server-2-Private-IP>
          ansible_user: ec2-user
    db:
      hosts:
        db1:
          ansible_host: <DB-Server-Private-IP>
          ansible_user: ubuntu
    lb:
      hosts:
        lb1:
          ansible_host: <Nginx-LB-Private-IP>
          ansible_user: ubuntu
```

![inventory/dev.yml in VS Code](yml.png)

---

## Step 5: Creating a Common Playbook

A playbook with tasks that apply to every server is usually called a "common" playbook. I wrote one that makes sure Wireshark (a network analysis tool) is installed and up to date on all the servers. It needs two plays, because the RHEL servers use `dnf` and the Ubuntu servers use `apt`.

### Writing `playbooks/common.yml`

```yaml
---
- name: Update RHEL servers (web and nfs)
  hosts: webservers, nfs
  become: yes
  tasks:
    - name: Ensure wireshark is at the latest version
      ansible.builtin.dnf:
        name: wireshark
        state: latest

- name: Update Ubuntu servers (lb and db)
  hosts: lb, db
  become: yes
  tasks:
    - name: Update apt repo
      ansible.builtin.apt:
        update_cache: yes

    - name: Ensure wireshark is at the latest version
      ansible.builtin.apt:
        name: wireshark
        state: latest
```

![playbooks/common.yml in VS Code](yml-1.png)

---

## Step 6: Updating Git with the Latest Code

### Committing and pushing to the branch

```powershell
git status
git branch
git add .
git commit -m "Add inventory and common playbook"
git push --set-upstream origin feature/prj-11-ansible-config
```

![Branch pushed](push.png)

### Opening the pull request on GitHub

I opened a pull request to merge my feature branch into `main`:

![Pull request](pull.png)

### Reviewing it as a second reviewer

![Pull request review](view.png)

### Merging it

![Merged pull request](merge.png)

### Updating my local copy in the VS Code terminal

```powershell
git checkout main
git pull
git branch -d feature/prj-11-ansible-config
git log --oneline -5
```

![Local repository updated](pull-1.png)

### Checking that Jenkins saved the files

On the Jenkins-Ansible server, I checked that Jenkins archived the merged files:

```bash
sudo ls /var/lib/jenkins/jobs/ansible/builds/<build-number>/archive/
```

![Archived files on the Jenkins-Ansible server](jenkins-1.png)

![Archived artifacts in the Jenkins web page](jenkins.png)

---

## Step 7: Running the First Ansible Test

On the Jenkins-Ansible server, I pulled the merged changes into my clone and ran the playbook against the development inventory:

```bash
cd ~/ansible-config-mgt
git pull
ansible-playbook -i inventory/dev.yml playbooks/common.yml
```

![Playbook run](book.png)

In the output, `ok` counts tasks that needed no change, `changed` counts tasks that changed something on a server, and `failed` and `unreachable` should both be 0.

---

## Troubleshooting & Lessons Learned

- If SSH fails with `Permission denied (publickey)`, check that the key is loaded in the agent (`ssh-add -l`) and that I connected with `ssh -A`.
- If a host is unreachable, check that its security group allows SSH (TCP 22) from the Jenkins-Ansible server, and test the connection to all servers with `ansible all -i inventory/dev.yml -m ping`.
- The first SSH connection to a new host asks me to confirm its fingerprint. Connect once manually, or Ansible will report a host key error.

## Cleanup

To avoid unexpected charges and exposure:

- Stop or terminate the instances when I'm not using them.
- Remove the GitHub webhook if the Jenkins server is removed.
- Never commit private keys to the repository.

## Author

Dubemox · Lagos, Nigeria.