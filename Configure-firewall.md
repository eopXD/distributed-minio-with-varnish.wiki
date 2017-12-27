#### environment -- CentOS Linux release 7.4.1708
full information of firewalld [see here](https://fedoraproject.org/wiki/Firewalld?rd=FirewallD).

add port 9000 and 80 through tcp
```bash
sudo firewall-cmd --add-port=9000/tcp --permanent
sudo firewall-cmd --add-port=80/tcp --permanent
```
allow service http and dns.
```bash
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --add-service=dns --permanent
```
reload and verify
```bash
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```