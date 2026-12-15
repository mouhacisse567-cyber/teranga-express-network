# Plan du VPN IPsec site à site (Siège vers Thiès)

| Élément | Valeur |
|---|---|
| Point d'extrémité siège (R-HQ, Gi0/1) | 172.16.0.1 |
| Point d'extrémité Thiès (R-THIES, Gi0/1) | 172.16.0.2 |
| Trafic protégé, siège vers Thiès | 10.10.0.0/16 vers 10.20.0.0/16 |
| Trafic protégé, Thiès vers siège | 10.20.0.0/16 vers 10.10.0.0/16 |

## Phase 1 (ISAKMP)
Chiffrement : AES 256 | Authentification : clé partagée | Hachage : SHA |
Groupe Diffie-Hellman : 2 | Durée de vie : 86400 s

## Phase 2 (IPsec)
Chiffrement : esp-aes 256 | Intégrité : esp-sha-hmac | Mode : tunnel

## Secret partagé
Clé de laboratoire, non écrite ici. Valeur fictive utilisée uniquement dans ce laboratoire.

## Limite connue
Le chemin de secours via Saint-Louis n'est pas chiffré tant qu'un second VPN n'est pas configuré.