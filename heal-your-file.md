The recursive heal in minio is still in experiment.
So we need to heal them one by one!!!!!!!QQ
However we know how to write shell script! So things can be done neatly.

first we find all files in the bucket, grep it all
```bash
./mc ls [alias_name]/[bucket_name] | awk '{print $5}' >> filename.txt
```
write ```heal.sh```
```bash
#!/bin/bash

for file in $(cat filename.txt)
do
    ./mc admin heal [alias_name]/[bucket_name]/$file
done
```