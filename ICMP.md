Internet control message protocol is a control protocol, used to pass error and informational messages to hosts in network. Any network 
device can send ICMP message.
Echo request, reply
Destination port, protocol, host, network unreachable
Destination network, host unknown, administratively host/network restricted.
TTL expired, frag assembly time expired.
Redirect messages.
Type, code are used to identify what is ICMP message want to say.

## **ICMP in reconnaissance:**
**ICMP sweep:**
Get list of alive hosts in target network.
Send series of requests to target network and based on responses infer alive hosts.

**Trace route:**
To know intermediate network nodes from src to dest. Its very common that firewalls will not respond TTL expiry.

**Fire walking:**
Extension of trace route, if there is firewall rule and didn't get response then send request with TTL value one greater
if there is TTL expired msg then it has passed firewall.

**Inverse mapping:**
Send ICMP echo replies to range of EPs which are behind firewall, as it is response firewall will allow and replies will go to alive hosts.
If there is an internal router it will respond with dest unreachable msgs for all unavailable hosts.
So we can figure out all alive hosts in target range of IPs.

**OS fingerprinting:**
OS fingerprinting is much important in recon step.
Using ICMP it is very stealthy to figure out OS details.
Send UDP packet with DF set to closed port of target, it will respond with dest port not reachable.
Each OS will have slight difference in that error msg. Linux kernel msg and network device msg will be little different.
Crafted ICMP timestamp msg also can be used to OS fingerprinting.

## **ICMP in attacking:**
**ICMP route redirection:**
Assume attacker taken control of gateway1, now he spoof dest IP and send TCP SYN to src IP. src IP will send SYN-ACK to dest-IP through gateway2, meanwhile by spoofing gateway2 IP attacker send ICMP route redirect msg to send further pkts of dest IP to gateway1
and src-IP will adopt this and send all further pkts through gateway1 its a MITM attack.

**ICMP info messages:**
Sending oversized packets or fragments with some missing. Target host may crash or freeze if not handled properly.

**ICMP router discovery messages:**
In IPv6 links, hosts after startup sends router solicitation msg to find out router connected to the link.
An attacker responds with router advertisement msg and say that I'm your router.
Now hosts traffic will pass through attacker machine, possible attacks MITM, sniffing, DoS on host.

**ICMP flood:**

**ICMP echo request:**
Send too many echo requests from multiple/single src to victim, target will be busy in responding. Result is DoS.

**Smurf attack:**
Is intelligent attack where attacks find some intermediate network who responds to network broadcast address.
Attacker spoof target IP and send multiple ICMP echo requests to network broadcast address, now victim will be flooded with replies from 
multiple hosts in that network. Result is DoS on victim.

## ICMP Tunneling:
Data exfiltration using ICMP request 8, reply 0 messages.
It is used for covert communications between victim (server) and attacker (client). In DDoS this will be used
to issue commands to compromised hosts to attack on target.

Tools are there to reverse shell from compromised host to attacker and wait for commands from attacker.


