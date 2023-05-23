```
lin-ops: RHDU-503-M qYL2uTC1X3qJMlq 10.50.26.45 http://10.50.20.250:8000
greybox: RHDU-503-M qYL2uTC1X3qJMlq 10.50.38.68

ping sweep: for i in {1..254};do (ping -c 1 <IP>.$i 2>/dev/null | grep "bytes from" &);done

nmap -v -sT -Pn -T4 --script discovery 192.168.28.100

ssh student@10.50.38.68 -L 4444:192.168.28.111:8080

```
