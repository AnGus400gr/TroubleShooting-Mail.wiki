# Troubleshooting Mail : Situation 1

- Auteur(s) :  Dubois Augustin
- Date : 14/01/26

## 1. Bug Report

- Retour utilisateurs : Les employés savent consulter leurs emails via mutt, mais n'arrivent pas à en envoyer.   

- Le réseau est composé de 2 utilisateurs, un routeur, un switch et 5 serveurs : 
1. Utilisateurs : Directeur et Atelier (adresse ip dhcp)
2. Serveurs : DHCP, Resolver, SOA, www, mail (adresse ip respectivement 192.168.0.1, .2, .3, .4, .5)

- Les services des serveurs DNS ont été lancé via la commande "named"
- Les services du serveur DHCP ont été lancé via la commande "dhcpd"
- Les services du serveurs mail ont été lancé via les commandes "postfix start" et "dovecot"


Voici le schéma représentant l'infrastructure analysée, avec son adressage IP : 

<img width="864" height="664" alt="Capture d&#39;écran 2026-01-14 195213" src="https://github.com/user-attachments/assets/d1b008cf-d6fd-4fa0-a401-5bc5cb85b85f" />  

## 2. Collecte des symptômes

* Utilisateur direction

Vérification de la connectivité entre la machine direction et le serveur mail via la commande "ping 192.168.0.5"

<img width="644" height="222" alt="Capture d&#39;écran 2026-01-14 191316" src="https://github.com/user-attachments/assets/96eac0d7-cc58-42bc-a98a-71e4e07e5d99" />

On remarque que la connexion est établie entre les 2 machines.

Récupération d'information sur le nom de domaine du serveur mail via la commande "dig mail.woodytoys.lab"

<img width="712" height="504" alt="Capture d&#39;écran 2026-01-14 191713" src="https://github.com/user-attachments/assets/17441279-5ee1-4d04-8728-8f1f8b057823" />

On remarque qu'il n'y a pas de problème à ce niveau.

Récupération d'information sur la configuration du serveur Postfix via la commande "postconf"

<img width="682" height="133" alt="Capture d&#39;écran 2026-01-14 201036" src="https://github.com/user-attachments/assets/2936590f-20f5-4619-8c3b-14487a0870e0" />

On remarque ici une erreur à la suite de la commande "postconf mynetworks", l'adresse du réseau est 182.168.0.0/24 or l'adress de notre réseau est 192.168.0.0/24

## 3. Identification et description du problème 

Faisons une synthèse des étapes de l'analyse et leurs conclusions : 



## 4. Proposition de solution 


Le problème peut se solutionner rapidement en remplaçant cette adresse par celle du résolveur (192.168.0.2) et en redémarrant le serveur.  

Pour vérifier que le bug est bien corrigé, il suffit de reproduire le ping qui mettait le problème en évidence : 
```
root@direction:/# ping www.google.com
PING www.google.com (142.251.39.132) 56(84) bytes of data.
64 bytes from 142.251.39.132: icmp_seq=1 ttl=127 time=18.3 ms
64 bytes from 142.251.39.132: icmp_seq=2 ttl=127 time=28.4 ms
^C
--- www.google.com ping statistics ---
3 packets transmitted, 2 received, 33.3333% packet loss, time 2001ms
rtt min/avg/max/mdev = 18.287/23.332/28.377/5.045 ms

``` 
On peut cette fois constater que l'adresse `www.google.com` est bien résolue en IP, et le ping passe.  Les utilisateurs vont pouvoir à nouveau naviguer sur Internet.  