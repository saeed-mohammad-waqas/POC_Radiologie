# POC_Radiologie
Ce projet présente un Proof of Concept (PoC) d’une architecture réseau sécurisée dédiée à la téléradiologie. Il vise à assurer le transfert, le traitement et la restitution d’images médicales entre établissements de santé et radiologues distants, tout en garantissant la confidentialité, l’intégrité et la disponibilité des données.

# PoC GNS3 - Plateforme de téléradiologie sécurisée

## Objectif
Ce projet simule une infrastructure réseau de téléradiologie sécurisée sous GNS3.
Le prototype vise à valider :
- la segmentation VLAN,
- le routage inter-VLAN,
- le routage inter-sites via OSPF,
- l’intégration d’un pare-feu VyOS,
- une DMZ applicative avec plateforme web.

## Contexte
Le PoC s’appuie sur des exigences de sécurité liées aux données de santé :
- DICOM
- HL7
- HDS
- RGPD

## Architecture
- 3 sites internes : Paris, Lyon, Marseille
- 1 pare-feu central VyOS
- 1 DMZ applicative
- 2 zones Extranet : radiologues et établissements
- 1 zone Cloud

## Technologies
- GNS3
- Cisco 3725 / 3750 / 3660
- VyOS
- Debian 12 / 13.3
- Apache2
- OSPF
- VLAN / 802.1Q
- Router-on-a-Stick

## Adressage
Voir `docs/adressage/plan-adressage.md`

## Sécurité
- segmentation réseau par VLAN
- filtrage stateful avec VyOS
- isolation de la DMZ
- accès différenciés selon les rôles

## Fichiers importants
- `gns3/` : projet GNS3
- `configs/` : configurations des équipements
- `web/` : fichiers web de la plateforme TeleRad Pro
- `rapport/` : rapport du jalon 4

## Reproduction
1. Importer le projet GNS3
2. Associer les appliances nécessaires
3. Recréer ou rattacher les VMs Debian/VyOS locales
4. Charger les configurations
5. Vérifier l’OSPF, les VLAN et le firewall
