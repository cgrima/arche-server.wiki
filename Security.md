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