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

--------------------------
Things Network Setup





--------------------------
Lora Hat Raspberry Pi SX126x

https://pinout.xyz/pinout/pin19_gpio10/

On RPi and other pin-compatible boards, connect pin 19 (BCM 10 = MOSI) to pin 21 (BCM 9 = MISO) to form a loopback connection


![raspi-spi](https://github.com/user-attachments/assets/91394860-6c12-415f-8986-689c7eb69667)

$ gcc spidev_test.c -o spidev_test

$ lsmod | grep -i spi
spi_bcm2835             7424  0

$ ls -l /dev/spi*
crw------- 1 root root 153, 0 Jan  1  1970 /dev/spidev0.0
crw------- 1 root root 153, 1 Jan  1  1970 /dev/spidev0.1


$ ./spidev_test -v
spi mode: 0x0
bits per word: 8
max speed: 500000 Hz (500 KHz)
TX | FF FF FF FF FF FF 40 00 00 00 00 95 FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF F0 0D  | ......@....?..................?.
RX | FF FF FF FF FF FF 40 00 00 00 00 95 FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF F0 0D  | ......@....?..................?.


$ ./spidev_test -v
spi mode: 0x0
bits per word: 8
max speed: 500000 Hz (500 KHz)
TX | FF FF FF FF FF FF 40 00 00 00 00 95 FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF F0 0D  | ......@....?..................?.
RX | 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  | ................................



`$ ./spidev_test -?`
`usage: ./spidev_test [-DsbdlHOLC3]`
`-D --device   device to use (default /dev/spidev1.1)`
`-s --speed    max speed (Hz)`
`-d --delay    delay (usec)`
`-b --bpw      bits per word`
`-i --input    input data from a file (e.g. "test.bin")`
`-o --output   output data to a file (e.g. "results.bin")`
`-l --loop     loopback`
`-H --cpha     clock phase`
`-O --cpol     clock polarity`
`-L --lsb      least significant bit first`
`-C --cs-high  chip select active high`
`-3 --3wire    SI/SO signals shared`
`-v --verbose  Verbose (show tx buffer)`
`-p            Send data (e.g. "1234\xde\xad")`
`-N --no-cs    no chip select`
`-R --ready    slave pulls low to pause`
`-2 --dual     dual transfer`
`-4 --quad     quad transfer`

`root@pi5:~/spidev-test# ./spidev_test -v`
`spi mode: 0x0`
`bits per word: 8`
`max speed: 500000 Hz (500 KHz)`
`TX | FF FF FF FF FF FF 40 00 00 00 00 95 FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF F0 0D  | ......@.......................`
`RX | FF FF FF FF FF FF 40 00 00 00 00 95 FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF F0 0D  | ......@.......................`
`root@pi5:~/spidev-test# `














