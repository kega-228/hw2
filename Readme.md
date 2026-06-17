## Zadacha 1
1. Ніякі. тут немає стану "ESTABLISHED" або "LISTENING", оскільки UDP не має з'єднання.
2. порти 53, 123, 5353, 137, 138, 1900 ітд.
3. Браузери не використовували UDP, тому що він не гарантує доставку пакетів, а втрата навіть одного байту ламає вебсторінку.

## Zadacha 2
| Порт | Сервіс | Опис |
| ---- | ------ | ---- |
| 53   | DNS    | Domain Name System |
| 67, 68| DHCP   | Dynamic Host Configuration Protocol |
| 123  | NTP    | Network Time Protocol |
| 161  | SNMP   | Simple Network Management Protocol |
| 500  | ISAKMP | VPN (IPsec) |
| 69   | TFTP   | Trivial File Transfer Protocol |
| 162  | SNMPTRAP | Simple Network Management Protocol Trap |
| 443  | HTTP/3 (QUIC) | Quick UDP Internet Connections |
| 514  | Syslog | System Logging Protocol |
| 1194 | OpenVPN | Open Source Virtual Private Network |
| 1701 | L2TP   | Layer 2 Tunneling Protocol |
| 1812, 1913 | RADIUS | Remote Authentication Dial-In User Service |
| 3478 | STUN   | Session Traversal Utilities for NAT |
| 4500 | IPsec NAT-T | IPsec NAT Traversal |
| 5060 | SIP    | Session Initiation Protocol |
| 51820 | WireGuard | Modern High-Speed Virtual Private Network|

1. DNS використовує UDP через його максимальну швидкість та економність, оскільки запит і відповідь зазвичай уміщаються в один пакет. Перехід на TCP відбувається, якщо розмір відповіді перевищує 512 байт.
2. Коли у клієнта немає IP-адреси, він відправляє запит на загальну адресу 255.255.255.255, яку чують усі пристрої в мережі. DHCP-сервер помічає цей широкомовний запит і у такий же спосіб пропонує та закріплює за клієнтом вільну IP-адресу.
3. QUIC - протокол транспортного рівня поверх UDP, розроблений Google. QUIC будує власний механізм надійності на рівні потоків, тому втрата пакету одного потоку не блокує інші.