# Adjust time setting of server
#### environment -- CentOS Linux release 7.4.1708

install **ntp**
```bash
sudo yum install -y ntp
```
enable the service
```bash
chkconfig ntpd on
```
set time to sync with **time.stdtime.gov.tw**
```bash
ntpdate time.stdtime.gov.tw
```
start ntp
```bash
service ntpd start
```
verify the result
```bash
date
```