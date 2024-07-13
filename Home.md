http://10.130.1.1
u:root
p:dragino



### # dragino-180016 ssh



1/ Plug into router via eth0
2/ Setup as a wifi client
3/ select ssh lan/wan

4/ Find the devices wifi ip via your router

5/ goto your CLI

## CREATE THE KEYS
ssh-keygen -t rsa -b 2048 -C "your_email@example.com"     


## Copy the keys to the LORA HUB

ssh -oKexAlgorithms=+diffie-hellman-group1-sha1 -oHostKeyAlgorithms=+ssh-rsa,ssh-dss root@192.168.178.49 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys" < ~/.ssh/id_rsa.pub

## Login

ssh -oKexAlgorithms=+diffie-hellman-group1-sha1 -oHostKeyAlgorithms=+ssh-rsa,ssh-dss root@192.168.178.49

