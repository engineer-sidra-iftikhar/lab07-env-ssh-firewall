# Lab 07 Challenge
Job 1: printenv | grep PATH, LANG, PWD
PWD=/home/engineer-sidra-iftikhar/lab07-env-ssh-firewall
LANG=en_US.UTF-8
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/home/engineer-sidra-iftikhar
Job 2: export STUDENT_NAME, STUDENT_ROLL_NUMBER, STUDENT_SEMESTER. After logout and login they were gone. Command: printenv | grep '^STUDENT_'
Job 3: I added the export lines in ~/.bashrc and ran source ~/.bashrc. After a new login they were still there.
Job 4: I changed ACCEPT to DROP in /etc/ufw/before.rules, ran sudo ufw reload, and ping was blocked. Then I changed DROP back to ACCEPT and ran sudo ufw reload. Check command: sudo iptables -S ufw-before-input | grep icmp-type
