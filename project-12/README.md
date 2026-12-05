# Project 12: Ansible Refactoring and Static Assignments (Imports and Roles)

A hands-on project where I learn DevOps by building and running real infrastructure on AWS, and documenting every step along the way.

## Overview

In [Project 11](https://github.com/Dubemox/Devops-Projects/tree/main/project-11), I wrote my first Ansible playbook. In this project, I **refactored** my Ansible code, which means reorganizing it so it is cleaner and easier to reuse without changing what it does. I:

1. Improved the Jenkins setup so every build's files are saved to a dedicated folder on the server
2. Split the code into small, reusable files that a single entry point, `site.yml`, imports
3. Wrote my first Ansible **role** to configure two new UAT (user acceptance testing) web servers

## Goals

- Understand refactoring and why it matters
- Use `import_playbook` to build a main playbook from smaller ones
- Create and use an Ansible role
- Configure two UAT web servers with the role

## Ansible Concepts

| Term | Meaning |
|------|---------|
| **Refactoring** | Restructuring code to make it cleaner and reusable, without changing its behavior |
| **`import_playbook`** | Pulls another playbook into the current one. Imports are *static*: Ansible processes them before the run starts |
| **Static assignments** | Playbooks stored as separate, reusable files and pulled in with imports |
| **Role** | A standard folder structure that packages tasks, variables, handlers and templates so they can be reused |

## Final Repository Structure

```text
ansible-config-mgt/
├── inventory/
│   ├── dev.yml
│   ├── staging.yml
│   ├── uat.yml
│   └── prod.yml
├── playbooks/
│   └── site.yml
├── static-assignments/
│   ├── common.yml
│   ├── common-del.yml
│   └── uat-webservers.yml
└── roles/
    └── webserver/
        ├── defaults/main.yml
        ├── handlers/main.yml
        ├── meta/main.yml
        ├── tasks/main.yml
        └── templates/
```

## Environment

| Item | Value |
|------|-------|
| Cloud provider | AWS (free tier) |
| Region | `eu-north-1` |
| Control node | `Jenkins-Ansible` server (Ubuntu `26.4 LTS`) |
| UAT web servers | Two RHEL 10 EC2 instances: `Web-UAT-1` and `Web-UAT-2` |
| Instance type | `t3.small` |
| Editor | Visual Studio Code on Windows |

---

## Step 1: Jenkins Job Enhancement

At the moment, Jenkins overwrites the files of the previous build with every new build. I created a second job that copies each build's files into a folder on the server, so I can keep them.

```mermaid
flowchart LR
    G["GitHub push"] --> A["Jenkins job: ansible<br/>archives artifacts"]
    A -- "triggers" --> S["Jenkins job: save_artifacts"]
    S -- "copies files" --> F["/home/ubuntu/<br/>ansible-config-artifact"]
```

### Creating the artifact folder on the Jenkins-Ansible server

I created a directory called `ansible-config-artifact`, where I store the artifacts after each build:

```bash
sudo mkdir /home/ubuntu/ansible-config-artifact
sudo chmod -R 0777 /home/ubuntu/ansible-config-artifact
sudo chmod o+x /home/ubuntu
```

Jenkins runs as its own `jenkins` user, so it needs permission to write to this folder and to reach it through `/home/ubuntu`.

> **Note:** `777` makes the folder writable by everyone. That is fine for a lab, but not for production.

### Installing the plugin on Jenkins

I installed the **Copy Artifact** plugin, which lets one Jenkins job copy files from another job's build:

![Plugin installation](plugin.png)

### Creating the second job

I created a new freestyle project called `save_artifacts` and configured it to run after the `ansible` job, copying that job's artifacts into `/home/ubuntu/ansible-config-artifact`:

![Creating the freestyle project](new-job.png)

![Job configuration](config.png)

### Testing the chain

I made a change to the `README.md` file in my `ansible-config-mgt` repository. Both Jenkins jobs ran one after the other:

![Console output of the save_artifacts job](put.png)

The artifacts were saved on the server:

![Artifacts folder listing](server.png)

---

## Step 2: Refactoring the Ansible Code by Importing Playbooks into `site.yml`

### Creating the folders and moving `common.yml`

I created a `static-assignments` folder, moved `common.yml` into it with `git mv`, and created two new files:

```powershell
New-Item -ItemType Directory static-assignments
git mv playbooks/common.yml static-assignments/common.yml
New-Item playbooks/site.yml, static-assignments/common-del.yml
```

![Folders in VS Code](folder.png)

### Writing `playbooks/site.yml`

`site.yml` is the main entry point. It imports the other playbooks:

```yaml
---
- import_playbook: ../static-assignments/common.yml
```

### Running it first, with `common.yml` still imported

```bash
ansible-playbook -i inventory/dev.yml playbooks/site.yml
```

![Running site.yml](site.png)

### Writing `static-assignments/common-del.yml`

I wrote a playbook that does the opposite of `common.yml`: it deletes the Wireshark utility from the servers.

```yaml
---
- name: Remove wireshark from RHEL servers (web and nfs)
  hosts: webservers, nfs
  become: yes
  tasks:
    - name: Delete wireshark
      ansible.builtin.dnf:
        name: wireshark
        state: absent

- name: Remove wireshark from Ubuntu servers (lb and db)
  hosts: lb, db
  become: yes
  tasks:
    - name: Delete wireshark
      ansible.builtin.apt:
        name:
          - wireshark
          - wireshark-qt
        state: absent
        autoremove: yes
        purge: yes
        autoclean: yes
```

### Swapping the import and running again

I changed `playbooks/site.yml` to import the deletion playbook instead:

```yaml
---
- import_playbook: ../static-assignments/common-del.yml
```

### Running the playbook

```bash
ansible-playbook -i inventory/dev.yml playbooks/site.yml
```

![Running the playbook](book.png)

Only one line in `site.yml` changed, but the whole behavior changed. That is the benefit of keeping each piece of work in its own file.

---

## Step 3: Configuring UAT Web Servers with a Role Called `webserver`

### Launching the two UAT servers

I launched two fresh EC2 instances running RHEL 10 to use as the UAT servers, and named them `Web-UAT-1` and `Web-UAT-2`.

> **Note:** Their security group must allow SSH (TCP 22) from the Jenkins-Ansible server and HTTP (TCP 80) so I can view the website in my browser.

### Creating the role skeleton

I created the folder structure for the role:

```powershell
New-Item -ItemType Directory -Force roles/webserver/defaults, roles/webserver/handlers, roles/webserver/meta, roles/webserver/tasks, roles/webserver/templates
New-Item roles/webserver/defaults/main.yml, roles/webserver/handlers/main.yml, roles/webserver/meta/main.yml, roles/webserver/tasks/main.yml, roles/webserver/templates/.gitkeep
```

![Role folder structure](folder-1.png)

### Writing `inventory/uat.yml`

I updated `inventory/uat.yml` with the private IP addresses of my two UAT web servers:

```yaml
all:
  vars:
    ansible_ssh_private_key_file: ~/.ssh/<your-key>.pem
  children:
    uat-webservers:
      hosts:
        web1-uat:
          ansible_host: <Web1-UAT-Private-IP>
          ansible_user: ec2-user
        web2-uat:
          ansible_host: <Web2-UAT-Private-IP>
          ansible_user: ec2-user
```

> **Important:** This setup needs the private key on the Jenkins-Ansible server, so protect it with `chmod 400` and never commit it to Git. In Project 11, I used SSH agent forwarding instead, which avoids copying the key at all.

### Testing connectivity

I tested that Ansible can reach both UAT servers:

```bash
ansible all -i inventory/uat.yml -m ping
```

![UAT web servers respond with pong](success-pong.png)

### Setting the roles path

I uncommented the `roles_path` setting in `/etc/ansible/ansible.cfg` and set it to the full path of my roles directory. This tells Ansible where to find my roles, because the playbooks that use them live in a different folder:

```bash
sudo vi /etc/ansible/ansible.cfg
grep -n roles_path /etc/ansible/ansible.cfg
```

```ini
roles_path = /home/ubuntu/ansible-config-mgt/roles
```

### Writing the role's variables: `roles/webserver/defaults/main.yml`

The role's tasks use variables, so I defined default values for them:

```yaml
---
tooling_repo: https://github.com/Dubemox/tooling.git
tooling_clone_dir: /opt/tooling
web_root: /var/www/html
```

### Writing the tasks: `roles/webserver/tasks/main.yml`

The tasks install Apache and Git, clone the tooling repository, copy the website files into the web root, and start Apache:

```yaml
---
- name: Configure the tooling webserver
  become: true
  block:
    - name: Install Apache and Git
      ansible.builtin.dnf:
        name:
          - httpd
          - git
        state: present

    - name: Clone the tooling repository
      ansible.builtin.git:
        repo: "{{ tooling_repo }}"
        dest: "{{ tooling_clone_dir }}"
        force: yes

    - name: Deploy the html folder to the web root
      ansible.builtin.copy:
        src: "{{ tooling_clone_dir }}/html/"
        dest: "{{ web_root }}/"
        remote_src: yes
        owner: apache
        group: apache

    - name: Make sure httpd is started and enabled
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: yes
```

---

## Step 4: Referencing the `webserver` Role

### Creating `static-assignments/uat-webservers.yml`

This is where I reference the role and say which servers it applies to:

```yaml
---
- name: Configure UAT web servers
  hosts: uat-webservers
  roles:
    - webserver
```

### Updating `playbooks/site.yml`

```yaml
---
- import_playbook: ../static-assignments/common-del.yml
- import_playbook: ../static-assignments/uat-webservers.yml
```

---

## Step 5: Committing and Testing

In my VS Code terminal, I committed my changes on a feature branch and pushed them:

```powershell
git checkout -b feature/<branch-name>
git status
git add .
git commit -m "Add webserver role and uat-webservers assignment"
git push --set-upstream origin feature/<branch-name>
```

### Pull request and merging

I opened a pull request and merged it into `main`:

![Pull request](commit.png)

![Pull request merged on GitHub](merge.png)

### Checking that both Jenkins jobs ran

![Both Jenkins jobs ran](ran.png)

### Running the playbook

On the Jenkins-Ansible server, I pulled the merged changes, checked the syntax, and ran the playbook against my UAT inventory:

```bash
cd ~/ansible-config-mgt
git pull
ansible-playbook -i inventory/uat.yml playbooks/site.yml --syntax-check
ansible-playbook -i inventory/uat.yml playbooks/site.yml
```

![Running the playbook](book-1.png)

> **Note:** The `common-del.yml` playbook targets groups that don't exist in the UAT inventory, so Ansible prints "Could not match supplied host pattern" warnings and skips those plays. This is expected.

### Checking the UAT web servers

I opened the UAT server in my browser:

```text
http://<Web1-UAT-Public-IP>/index.php
```

![Tooling website served by the UAT web server](browser.png)

---

## Troubleshooting & Lessons Learned

- If Ansible says it can't find the role, check the `roles_path` setting in `ansible.cfg`.
- If a variable is undefined, check `roles/webserver/defaults/main.yml`.
- If the website doesn't load, check that the UAT servers' security group allows port 80.

## Cleanup

To avoid unexpected charges, I stop or terminate the two UAT servers and the other instances when I'm not using them.

## Author

Dubemox · Lagos, Nigeria.