## SSL: Secure Socket Layer protocol

It sits between application and transport layer. Responsible for privacy and reliability (using TCP).

* client sends supported versions, cipher suites, session_id, random_c to server
* servers responds with selected version, cipher, random_s, certificate_s, request_for_client cert*
* client validates certificate_s and generate pre-master key and encrypt with pub_key_s and send to server along with cert_c*.
* Now both server, client creates session keys and further communication is done with symmetric encryption.
* Client sends finished.
* Server responds with finished.

* client_data_enc_key
* server_data_enc_key
* client_mac_key
* server_mac_key
* client_IV_key
* server_IV_key

With naive user using ssl and weak browser, can be performed MITM attack. Attacker has to redirect victims traffic through attack machine
using arp poisoning and can sniff victim traffic by posing as real dest to victim.
Attacker can use his own SSL cert but if user understands that then its very high risk.