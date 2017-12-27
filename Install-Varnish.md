#### environment -- CentOS Linux release 7.4.1708

varnish is inside the EPEL repository, so install the EPEL repository first.
```bash 
sudo yum install -y epel-release
```
install varnish
```bash
sudo yum install -y varnish
```
start varnish
```bash
sudo systemctl start varnish
```
enable varnish to start on boot
```bash
sudo systemctl enable varnish
```
check version
```bash
sudo varnishd -V
```

After you opened Varnish you can go to the Varnish Command Line Interface(CLI)
```bash
sudo varnishadm help
```
Also Varnish is also available on remote system
```bash
ssh $http_front_end varnishadm help
```
##### CLI is capable of...
The CLI gives you almost total control over varnishd some of the more important tasks you can perform are:
- load/use/discard VCL programs
- ban (invalidate) cache content
- change parameters
- start/stop worker process
