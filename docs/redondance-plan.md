# Plan du laboratoire de redondance

| VLAN | Réseau | Adresse virtuelle (passerelle) | SW-CORE1 | SW-CORE2 |
|---|---|---|---|---|
| 10 | 10.99.10.0/24 | 10.99.10.1 | 10.99.10.2 | 10.99.10.3 |
| 20 | 10.99.20.0/24 | 10.99.20.1 | 10.99.20.2 | 10.99.20.3 |

Hôtes : PC-A (VLAN 10) et PC-B (VLAN 20), adresses fixes à configurer :
PC-A : 10.99.10.10, passerelle 10.99.10.1
PC-B : 10.99.20.10, passerelle 10.99.20.1

Rôles prévus : SW-CORE1 = principal (actif) pour les deux VLAN ;
SW-CORE2 = secours (standby).
Les deux liens entre les cœurs seront regroupés en un seul (EtherChannel).