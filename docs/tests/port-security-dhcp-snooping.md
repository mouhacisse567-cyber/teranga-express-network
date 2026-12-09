# Tests : port-security et DHCP snooping

Date : [jour/mois/2026]
Fichier de laboratoire : labs/packet-tracer/etape5-3-ports-securises.pkt

## 1. Ports inutilisés

| Switch | Ports éteints et placés dans le VLAN 999 | Vérification | Résultat obtenu |
|---|---|---|---|
| SW-ACCESS | Fa0/5 à Fa0/24 | show ip interface brief : administratively down | |
| SW-THIES | Fa0/2 à Fa0/24 | idem | |
| SW-STLOUIS | Fa0/2 à Fa0/24 | idem | |

## 2. Port-security

Configuration appliquée : maximum 1 adresse MAC, apprentissage sticky,
violation en mode shutdown.

| Test | Résultat attendu | Résultat obtenu |
|---|---|---|
| show port-security interface fastEthernet 0/1 avant l'intrus | Secure-up, 1 MAC apprise | |
| Branchement de PC-INTRUS sur Fa0/1 puis ping | Le port s'éteint | |
| show port-security interface fastEthernet 0/1 après l'intrus | Secure-shutdown, 1 violation | |
| Port Fa0/1 dans show ip interface brief | err-disabled | |
| Rebranchement de PC-Direction, puis shutdown / no shutdown | Le port redevient actif | |

Captures : tests/captures/port-security-avant.png, port-security-apres.png

## 3. DHCP snooping sur SW-ACCESS

Configuration appliquée : VLAN 10, 20, 30, 40 surveillés ; Gi0/1 de confiance ;
limite de 10 messages DHCP par seconde sur Fa0/1 à Fa0/4.

| Test | Résultat attendu | Résultat obtenu |
|---|---|---|
| show ip dhcp snooping | Activé, VLAN listés, Gi0/1 Trusted | |
| Sans protection : PC-Direction face à FAUX-DHCP | Il peut recevoir la fausse passerelle 10.10.10.254 | |
| Avec protection : PC-Direction face à FAUX-DHCP | Il reçoit la vraie passerelle 10.10.10.1 | |
| show ip dhcp snooping binding | PC-Direction listé avec son port Fa0/1 | |
| Les autres PC obtiennent toujours une adresse | Oui | |

Captures : tests/captures/snooping-etat.png, faux-dhcp-avant.png,
faux-dhcp-apres.png, snooping-binding.png

## 4. Même protection sur les agences

| Switch | VLAN surveillés | Port de confiance | PC obtient une adresse ? |
|---|---|---|---|
| SW-THIES | 10, 40 | Gi0/1 | |
| SW-STLOUIS | 10, 40 | Gi0/1 | |

## 5. Problèmes rencontrés

| Problème | Cause | Solution |
|---|---|---|
| [ exemple : les PC n'avaient plus d'adresse ] | [ option 82 ] | [ no ip dhcp snooping information option ] |

## 6. Conclusion

[ 2 ou 3 phrases : ce que ces protections empêchent, et ce qu'elles
ne protègent pas. Exemple : un intrus qui copie l'adresse MAC d'un
appareil autorisé pourrait encore contourner la port-security. ]