# Baseline de sécurité du réseau Téranga Express

Dernière mise à jour : [date]
Remarque : tous les mots de passe de ce laboratoire sont fictifs et n'existent nulle part ailleurs.
Ils ne sont volontairement pas écrits dans ce document.

## 1. Règles communes à tous les équipements

| Mesure | Commande principale | Raison |
|---|---|---|
| Mode administrateur protégé | enable secret | Empêche l'accès aux réglages |
| Mots de passe simples masqués | service password-encryption | Protection faible mais utile |
| Administration chiffrée seulement | transport input ssh sous line vty 0 4 | Telnet envoie tout en clair |
| SSH version 2 | ip ssh version 2 | Version plus sûre |
| Compte local nommé | username admin secret ... | Chaque accès est identifiable |
| Console protégée | line console 0, password, login, exec-timeout 5 0 | Accès physique |
| Bannière d'avertissement | banner motd | Rappel légal |
| Configuration sauvegardée | write memory | Survit au redémarrage |

## 2. Mesures par équipement

| Équipement | SSH | ACL appliquées | Ports libres éteints | Port-security | DHCP snooping | Autre |
|---|---|---|---|---|---|---|
| SW-CORE | [ ] | INVITES-IN (vlan 40), OPS-IN (vlan 20), DIRECTION-IN (vlan 10) | Optionnel | Non (pas de prise utilisateur) | Non (c'est le serveur DHCP) | OSPF : interfaces vlan en passive |
| SW-ACCESS | [ ] | Non | Fa0/5 à Fa0/24 | Fa0/1 à Fa0/4 | VLAN 10,20,30,40, trust Gi0/1 | |
| R-HQ | [ ] | [ ] | Non utilisés | Sans objet | Sans objet | OSPF |
| R-THIES | [ ] | EMP-IN (Gi0/0.10), INV-IN (Gi0/0.40) | Sans objet | Sans objet | Sans objet | OSPF : sous-interfaces en passive |
| R-STLOUIS | [ ] | EMP-IN (Gi0/0.10), INV-IN (Gi0/0.40) | Sans objet | Sans objet | Sans objet | OSPF : sous-interfaces en passive |
| SW-THIES | [ ] | Non | Fa0/2 à Fa0/24 | Fa0/1 | VLAN 10,40, trust Gi0/1 | |
| SW-STLOUIS | [ ] | Non | Fa0/2 à Fa0/24 | Fa0/1 | VLAN 10,40, trust Gi0/1 | |

Coche `[x]` quand c'est fait ET vérifié. Si une mesure manque, écris « À faire ».

## 3. Segmentation des flux

Voir docs/flow-matrix.md.
Résumé : les invités n'accèdent qu'à Internet ; les Opérations accèdent aux serveurs
mais pas à la Direction ni à la Gestion ; la Direction accède aux serveurs et aux Opérations ;
les employés des agences n'accèdent qu'aux serveurs du siège.

## 4. Limitation de l'administration (bonus)

L'accès SSH est limité par une ACL standard SSH-ADMIN appliquée sous line vty 0 4
(access-class) : seuls les réseaux de la Direction (10.10.10.0/24) et de la Gestion
(10.10.99.0/24) peuvent administrer les équipements.
Équipements concernés : [ liste ]

## 5. Contrôles à refaire après chaque modification

1. show running-config : vérifier qu'aucune mesure n'a disparu
2. show access-lists : les compteurs de règles évoluent comme prévu
3. show port-security et show ip dhcp snooping
4. Tester un ping autorisé et un ping refusé
5. write memory, puis nouvelle sauvegarde du fichier .pkt

## 6. Limites connues (à améliorer)

- Les ACL ne gardent pas la mémoire des connexions
- Le trafic vers Internet n'est pas simulé dans ce laboratoire
- Il n'y a pas d'authentification centralisée (RADIUS ou TACACS)
- L'inspection ARP dynamique (DAI) n'est pas encore activée
- Les journaux ne sont pas encore centralisés (étape 7)