# ASSIGNMENT : 1

## DEVOPS

---

**Submitted By:**  
Muhammad Yaseen Izhar

**Student ID:**  
66153

**Program:**  
DevOps

**Submitted To:**  
MUHAMMAD OWAIS HASSAN

**GitHub Repository:**  
https://github.com/yaseenizhar/devops-assignment-1

**Partner's Name:**  
Muhammad Taha Khan

**Date of Submission:**  
5 December 2026


**My PR to Partner (Taha):** https://github.com/Taha-Coder-New/devops-assignment-1/pull/2
**Partner's PR to Me:** (https://github.com/yaseenizhar/devops-assignment-1/pull/2)






## Part 1: DevOps concepts

### Task 1: Problems in setup and DevOps fixes
**Problem 1: Lack of Communication (Silos)** 
Developers finish the feature in two weeks, but Ops takes three months to deploy. This creates a gap between the two teams.
*DevOps Fix:* DevOps promotes a culture of collaboration. By using CI/CD pipelines, the deployment process becomes automated.

**Problem 2: Blame Game and Slow Feedback**
When a release breaks, Ops blames developers. This creates a toxic culture.
*DevOps Fix:* DevOps encourages a "blameless culture" and continuous monitoring. It is easier to find out what broke the system and fix it quickly without blaming anyone.

### Task 2: Eight stages of DevOps Lifecycle
1. **Plan:** GitHub Projects
2. **Code:** Git
3. **Build:** Docker
4. **Test:** JUnit
5. **Release:** Jenkins
6. **Deploy:** Ansible
7. **Operate:** systemd
8. **Monitor:** Prometheus

### Task 3: CALMS Pillars
1. **Culture:** Conducting a blameless post-mortem after a failed assignment.
2. **Automation:** Writing a Bash script to run tests automatically.
3. **Lean:** Breaking a large project into smaller tasks and committing daily.
4. **Measurement:** Tracking how many days it takes to complete a task (Lead Time).
5. **Sharing:** Doing peer code reviews (Pull Requests) on GitHub.

### Task 4: DORA Metrics and Three Ways
**(a) Four DORA Metrics:**
*   *Speed metrics:* Deployment Frequency, Lead Time for Changes.
*   *Stability metrics:* Change Failure Rate, Time to Restore Service (MTTR).

**(b) Matching practices to Three Ways:**
*   Automated test that fails a push -> **Feedback** 
*   A blameless review after an outage -> **Continual learning**
*   Releasing small changes every day -> **Flow** 

## Part 2: Linux command line

### Task 1
Commands:
```bash
mkdir -p ~/assignment/linux/data/reports ~/assignment/linux/data/archive
ls -R ~/assignment/linux






E,O,F







### Task 2
Commands:
```bash
cd ~/assignment/linux
touch report.txt run.sh
chmod 640 report.txt
chmod 754 run.sh
ls -l






### Task 3
Commands:
```bash
printf 'INFO start\nERROR disk full\nINFO user login\nWARN slow response\nERROR timeout\nINFO user logout\nERROR disk full\nINFO backup done\nWARN memory high\nERROR timeout\nINFO restart\nERROR disk full\n' > server.log
grep -c ERROR server.log
grep -c WARN server.log
grep ERROR server.log | grep disk





### Task 4
Commands:
```bash
sleep 600 &
ps -ef | grep sleep
kill 9183
sleep 600 &
kill -9 9208
ps -ef | grep sleep






## Part 3: Git and GitHub

### Task 3
Commands:
```bash
echo "DevOps Assignment 1" >> README.md
git status
git add README.md
git status
git commit -m "Update README for Part 3 Task 3"






### Task 4
Commands:
```bash
git remote add origin git@github.com:yaseenizhar/devops-assignment-1.git
git branch -M main
git push -u origin main
git remote -v
git log --oneline





## Part 4: Branching, merge conflicts and pull requests

### Task 1
Commands:
```bash
git checkout -b add-notes
echo "Note 1" > notes.md
git add notes.md
git commit -m "Add notes.md"
echo "Note 2" >> notes.md
git add notes.md
git commit -m "Update notes.md"
git checkout main
git merge add-notes
git branch -d add-notes
git log --oneline --graph








### Task 2
Commands:
```bash
cat > greeting.txt << 'EOF'
Hello from A
Hello from B
EOF
git add greeting.txt
git commit -m "Resolve conflict by keeping both greetings"




### Task 3 (Partner Task)
**PR I sent to my partner:** https://github.com/Taha-Coder-New/devops-assignment-1/pull/2
**PR my partner sent to me:** (https://github.com/yaseenizhar/devops-assignment-1/pull/2)
**PR my partner sent to me:** (https://github.com/yaseenizhar/devops-assignment-1/pull/2)








### Task 4
Link (https://github.com/yaseenizhar/devops-assignment-1/issues/1)



## Part 5: Services, environment variables and SSH

### Task 1
Commands:
```bash
sudo apt install -y apache2
sudo systemctl status apache2
sudo systemctl stop apache2
sudo systemctl status apache2
sudo systemctl start apache2
sudo systemctl enable apache2
systemctl is-enabled apache2
sudo journalctl -u apache2 --since today



Output:
\\wsl.localhost\Ubuntu\home\yaseen\devops-assignment-1\screenshots\p5t1.PNG

Explanation:
The systemctl start command starts the service immediately in the current session. The systemctl enable command configures the service to start automatically at system boot, but it does not start it right away.





### Task 2
Commands:
```bash
export APP_ENV=staging
echo $APP_ENV
printenv APP_ENV



Output:

staging
staging

Explanation:
When I opened a new terminal, the variable APP_ENV did not exist there because export only creates the variable for the current shell session and its child processes. To make a variable permanent, I would edit the ~/.bashrc file.








### Task 3
Commands:
```bash
sudo apt install --reinstall -y openssh-server
sudo systemctl start ssh.socket
ssh localhost
ssh-copy-id localhost
scp hello-from-yaseen.txt localhost:~/
cat ~/.ssh/authorized_keys


Output:


Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 6.18.58.1-microsoft-standard-WSL2 x86_64)                                                                                                                                                               * Documentation:  https://docs.ubuntu.com                                                                               * Management:     https://landscape.canonical.com                                                                       * Support:        https://ubuntu.com/pro                                                                                                                                                                                                        System information as of Sat Dec  5 16:32:17 PKT 2026                                                                                                                                                                                            System load:  0.15                Processes:             38                                                             Usage of /:   0.2% of 1006.85GB   Users logged in:       1                                                              Memory usage: 13%                 IPv4 address for eth0: 172.24.152.75                                                  Swap usage:   0%                                                                                                                                                                                                                                => /usr/src/linux-headers-6.18.58.1-microsoft-standard-WSL2 is using 100.0%                                                of 96MB                                                                                                                                                                                                                                     * Canonical Workshop gives developers fast, composable, reproducible, and                                                 secure developer environments that are perfect for agentic workflows.                                                                                                                                                                           https://ubuntu.com/workshop                                                                                          Last login: Sat Dec  5 16:29:11 2026 from 127.0.0.1           

Explanation:
The private key (id_ed25519) must stay private on my machine. If it is shared, anyone could impersonate me and gain unauthorized access. The public key is the one we share.

Screenshot
\\wsl.localhost\Ubuntu\home\yaseen\devops-assignment-1\screenshots\p5t3.PNG







### Task 1
Script `scripts/sys_report.sh`:
```bash
#!/bin/bash
HOSTNAME=$(hostname)
DATE=$(date +%Y-%m-%d)
USER=$(whoami)
echo "Hostname: $HOSTNAME"
echo "Date: $DATE"
echo "Current user: $USER"
echo "Disk usage of /:"
df -h /


Commands:
```bash
chmod +x scripts/sys_report.sh
./scripts/sys_report.sh



Output:

========================================
          SYSTEM INFORMATION
========================================

Hostname       : Yaseen-Izhar
Date           : 2026-12-05
Current User   : yaseen

----------------------------------------
           DISK USAGE OF /
----------------------------------------

Filesystem     Size    Used    Avail   Use%   Mounted on
/dev/sdd       1007G   1.6G    955G    1%     /

========================================







### Task 2
Script `scripts/backup_linux.sh`:
```bash
#!/bin/bash
SRC="$HOME/assignment/linux"
DEST="$HOME/assignment/backups"
TIMESTAMP=$(date +%Y-%m-%d-%H%M)

mkdir -p "$DEST"

if [ ! -d "$SRC" ]; then
    echo "Error: Source folder $SRC does not exist." >&2
    exit 1
fi

tar -czf "$DEST/linux-$TIMESTAMP.tar.gz" -C "$(dirname "$SRC")" "$(basename "$SRC")"
echo "Backup created: $DEST/linux-$TIMESTAMP.tar.gz"

Commands:
# Normal run:
$ ./scripts/backup_linux.sh
Backup created: /home/yaseen/assignment/backups/linux-2026-12-05-2111.tar.gz
$ echo $?
0

# Error run:
$ mv ~/assignment/linux ~/assignment/linux_renamed
$ ./scripts/backup_linux.sh
Error: Source folder /home/yaseen/assignment/linux does not exist.
$ echo $?
1

# Archive check:
$ tar -tzf ~/assignment/backups/linux-*.tar.gz | head

Output:linux/
├── run.sh
├── server.log
├── data/
│   ├── archive/
│   └── reports/
└── report.txt







### Task 3
Script `scripts/site_check.sh`:
```bash
#!/bin/bash
CODE=$(curl -s -o /dev/null -w "%{http_code}" http://localhost)
if [ "$CODE" = "200" ]; then
    echo "OK"
    exit 0
else
    echo "FAIL ($CODE)"
    exit 1
fi


# Case 1: Apache running
$ ./scripts/site_check.sh
OK
$ echo $?
0

# Case 2: Apache stopped
$ sudo systemctl stop apache2
$ ./scripts/site_check.sh
FAIL (000)
$ echo $?
1











### Task 4
Commands:
```bash
crontab -e
# (Added the following line)
*/2 * * * * /home/yaseen/devops-assignment-1/scripts/site_check.sh >> /home/yaseen/assignment/cron.log 2>&1

crontab -l
tail -n 20 ~/assignment/cron.log



Output:

yaseen@Yaseen-Izhar:~/devops-assignment-1$ crontab -l

# Edit this file to introduce tasks to be run by cron.
#
# Each task to run has to be defined through a single line
# indicating with different fields when the task will be run
# and what command to run for the task.
#
# To define the time, you can provide values for:
# minute (m), hour (h), day of month (dom),
# month (mon), and day of week (dow).
#
# m h dom mon dow command

*/2 * * * * /home/yaseen/devops-assignment-1/scripts/site_check.sh >> /home/yaseen/assignment/cron.log 2 >&1


Log Output:
yaseen@Yaseen-Izhar:~/devops-assignment-1$ tail -n 20 ~/assignment/cron.log

FAIL (000)
FAIL (000)
FAIL (000)
OK
