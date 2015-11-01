## FirewallD
[Official documentation for Fedora](https://fedoraproject.org/wiki/FirewallD)

## Fail2ban
[Official documentation for Fedora](https://fedoraproject.org/wiki/Fail2ban_with_FirewallD)

First, install Fail2ban and requirements for utilizing FirewallD (This tutorial requires Fail2ban 0.9.0 or higher):
```
sudo dnf install fail2ban ipset
```
If you wish to have Fail2ban send mail notifications, install these packages as well (sendmail can be used instead of postfix):
```
sudo dnf install postfix whois fail2ban-sendmail
```
If you did not already have postfix (or sendmail) set up, you must enable the service:
```
sudo systemctl enable postfix
sudo systemctl start postfix
```
Fail2ban is configured by the file /etc/fail2ban/jail.conf, but you should not modify this file directly. Instead, create a local configuration file at /etc/fail2ban/jail.d/local.conf. Here is an example local.conf that will send an email to root when IPs are banned:

```bash
[DEFAULT]
bantime = 3600
banaction = firewallcmd-ipset
backend = systemd
sender = fail2ban@example.com
destemail = root
action = %(action_mwl)s

[sshd]
enabled = true
```