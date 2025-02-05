crontab -e

* * * * * rsync -av --delete /var/www/html/ /root/html_backup/


systemctl restart crond


grep CRON /var/log/cron | tail -10



For example: mkdir -p /root/html_backup
chmod 700 /root/html_backup
chown root:root /root/html_backup

