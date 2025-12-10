Tools Used: Zeek 8.0.3

Logs Used: conn.log and ssl.log

Commands:

sudo apt update

sudo apt install -y zeek

nano ~/.bashrc

add this line to the end of the file: export PATH=$PATH:/opt/zeek/bin

ctrl x + y + enter

zeek --version (to check zeek was installed, it should output its version)



