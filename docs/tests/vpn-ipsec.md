# Tests du VPN IPsec Siège - Thiès

| N° | Test | Résultat attendu | Résultat obtenu |
|---|---|---|---|
| 1 | Ping PC-THIES vers 10.10.30.10 avant VPN | Réussi (en clair) | |
| 2 | show crypto isakmp sa | QM_IDLE avec 172.16.0.2 (ou .1) | |
| 3 | show crypto ipsec sa | Compteurs encaps/decaps supérieurs à 0 | |
| 4 | Ping PC-THIES vers 10.10.30.10 après VPN | Réussi après 1 ou 2 essais | |
| 5 | Compteurs encaps/decaps après 10 pings | Ils ont augmenté d'environ 10 | |
| 6 | PC-Invite vers serveur | Échec (ACL toujours active) | |
| 7 | OSPF toujours fonctionnel | show ip ospf neighbor : voisins en FULL | |

Remarque : [ ce qui a surpris, difficultés rencontrées ]