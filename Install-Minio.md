#### environment -- CentOS Linux release 7.4.1708

##### Step 1: install minio
install wget, httpd
```bash
sudo yum install -y wget httpd
```
download minio
```bash
wget https://dl.minio.io/server/minio/release/linux-amd64/minio
```
adjust minio to executable
```bash
sudo chmod +x minio
```
simply start it
```bash
./minio server test
```
##### Step 2: cutomize access and secert key
export it to MINIO_ACCESS_KEY and MINIO_SECRET_KEY (case sensitive)
```bash
export MINIO_ACCESS_KEY=********
export MINIO_SECRET_KEY=********
```
**Do not use sudo** if you have adjusted the access and secret key, it would erase the configuration
Both access and secret key has to be **more than 8 characters**

##### Step 3: distributed minio on multiple servers
Assume we have 2 servers 10.0.2.12 and 10.0.2.13. They both have access to each other.
Time data has to be adjust to the same, [see here](adjust_time.md).
Firewall has to be opened to tcp and http and also the port for minio(usally 9000), [see here](firewall.md).

create a shell script
```bash
vim distribted.sh
```
type your minio configurations inside
```bash
export MINIO_ACCESS_KEY=miniominio
export MINIO_SECRET_KEY=MINIOMINIO
~/minio server \
http://10.0.2.12/home/user1/A http://10.0.2.12/home/user1/B \
http://10.0.2.12/home/user1/C http://10.0.2.12/home/user1/D \
http://10.0.2.13/home/user1/A http://10.0.2.13/home/user1/B \
http://10.0.2.13/home/user1/C http://10.0.2.13/home/user1/D 
```
Make sure the shell script on **both** of your servers is the **same**.

Use **scp** to copy files between servers.

If there is failure in the middle of the shell script, can use **nmap** to check used ports. 
Reboot the server to clear **the mysterious cslistener**. 
```bash
sudo yum install -y nmap
sudo nmap localhost
```
