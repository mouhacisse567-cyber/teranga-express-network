# Test de redondance : EtherChannel, spanning-tree et HSRP

Date : [jour/mois/2026]
Fichier de laboratoire : labs/packet-tracer/etape6-redondance-hsrp.pkt

## 1. Topologie testée
- SW-CORE1 et SW-CORE2 : switches de niveau 3, reliés par deux câbles
  (Fa0/23 et Fa0/24) regroupés en un EtherChannel (Port-channel 1)
- SW-ACC : switch d'accès, relié à chaque cœur par un câble (Gi0/1 vers SW-CORE1,
  Gi0/2 vers SW-CORE2)
- PC-A : VLAN 10, adresse 10.99.10.10, passerelle virtuelle 10.99.10.1
- PC-B : VLAN 20, adresse 10.99.20.10, passerelle virtuelle 10.99.20.1

## 2. Rôles prévus
| Fonction | Équipement choisi | Raison |
|---|---|---|
| Root bridge du spanning-tree (VLAN 10 et 20) | SW-CORE1 | Le chef du spanning-tree doit être le même équipement que le chef HSRP |
| HSRP actif (VLAN 10 et 20) | SW-CORE1 (priorité 110, preempt) | Plus haute priorité |
| HSRP standby | SW-CORE2 (priorité 100) | Remplaçant |

## 3. Tests avant panne
| N° | Test | Commande ou action | Résultat attendu | Résultat obtenu |
|---|---|---|---|---|
| 1 | Agrégat formé | show etherchannel summary (sur un cœur) | Po1(SU) avec Fa0/23(P) et Fa0/24(P) | |
| 2 | Chef du spanning-tree | show spanning-tree vlan 10 sur SW-CORE1 | This bridge is the root | |
| 3 | Chemin bloqué | show spanning-tree vlan 10 sur SW-ACC | Gi0/1 en Root/FWD, Gi0/2 en Altn/BLK | |
| 4 | HSRP actif | show standby brief sur SW-CORE1 | Active pour les groupes 10 et 20 | |
| 5 | HSRP standby | show standby brief sur SW-CORE2 | Standby pour les groupes 10 et 20 | |
| 6 | Passerelle virtuelle | PC-A pingue 10.99.10.1 | Réussi | |
| 7 | Routage entre VLAN | PC-A pingue PC-B (10.99.20.10) | Réussi | |

## 4. Test de panne n° 1 : un câble de l'agrégat
| Action | Résultat attendu | Résultat obtenu |
|---|---|---|
| shutdown sur Fa0/23 de SW-CORE1 | Po1 reste (SU), Fa0/23 passe en (D) | |
| Le ping PC-A vers PC-B continue-t-il ? | Oui, sans perte ou presque | |
| no shutdown sur Fa0/23 | Le port revient dans l'agrégat (P) | |

## 5. Test de panne n° 2 : le chemin vers le cœur actif
| Action | Résultat attendu | Résultat obtenu |
|---|---|---|
| shutdown sur Gi0/1 de SW-ACC | Gi0/2 devient le chemin actif (FWD) en quelques secondes | |
| Le ping reprend-il ? | Oui | |
| no shutdown sur Gi0/1 | Retour au chemin principal | |

## 6. Test de panne n° 3 : panne complète du cœur actif (HSRP)
Méthode : ping -t 10.99.20.10 depuis PC-A, puis coupure de SW-CORE1.

| Mesure | Réglages par défaut (hello 3 s, hold 10 s) | Après timers 1 3 |
|---|---|---|
| Nombre de pings perdus | | |
| Temps de reprise estimé | | |
| État de SW-CORE2 pendant la panne | Active | Active |
| Retour de SW-CORE1 (preempt) : combien de temps avant de redevenir Active ? | | |

Calcul du temps de reprise : nombre de pings perdus x 1 seconde environ (un ping par seconde).

## 7. Captures
- tests/captures/hsrp-etherchannel.png
- tests/captures/hsrp-stp-sw-acc.png
- tests/captures/hsrp-avant-core1.png et hsrp-avant-core2.png
- tests/captures/hsrp-panne-core2.png
- tests/captures/hsrp-ping-panne.png

## 8. Problèmes rencontrés
| Problème | Cause | Solution |
|---|---|---|
| [ ... ] | [ ... ] | [ ... ] |

## 9. Conclusion
[ 3 ou 4 phrases : ce que la redondance a permis, combien de temps le réseau a
été coupé, et ce que ça change pour l'entreprise. Exemple : « Sans HSRP, la panne
de SW-CORE1 aurait coupé tout le réseau jusqu'à une intervention humaine. Avec HSRP,
la reprise a pris environ X secondes. » ]