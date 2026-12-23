# TechCorp : un serveur Linux dans un domaine Active Directory

Un serveur Ubuntu reconnaît les comptes et les groupes d'un annuaire Windows, sans créer un seul
compte d'employé à la main. Les services (SSH, sudo, web, FTP) s'appuient tous sur ces groupes.

Projet de groupe (3 personnes), module Administration des systèmes et réseaux, ENSA Tétouan,
2026-2027, avec Marie Victoire Adanua et Lawpan David Balima. L'entreprise TechCorp est fictive.

**Ma part, présentée ici :** le réseau ZeroTier, le serveur Linux SRV-LNX01 et le poste CLIENT-01.

![Principe de l'intégration](images/principe.png)

## Ce que j'ai mis en place

| Élément | Réalisation |
|---|---|
| Réseau | réseau virtuel ZeroTier entre des machines virtuelles réparties sur trois PC |
| Identité | jonction au domaine avec realmd, SSSD et Kerberos |
| Accès | SSH limité à certains groupes, connexion directe en root interdite |
| Droits | commandes sudo selon le rôle, dossiers partagés avec ACL, quotas |
| Services | DNS (BIND), web (Apache) réservé à deux groupes, FTP (ProFTPD) avec TLS obligatoire |
| Pare-feu | nftables, tout est refusé sauf ce qui est autorisé |
| Automatisation | sauvegarde chaque nuit, page de supervision toutes les 5 minutes |

## Un incident résolu

- **Symptôme :** dès l'activation du pare-feu, le serveur ne joint plus le contrôleur de domaine.
- **Journal :** des paquets UDP sont refusés vers des ports inconnus.
- **Cause :** ZeroTier n'utilise pas seulement le port 9993, mais aussi des ports secondaires.
- **Correction :** le limiter au port 9993 ([zerotier_local.conf](config/zerotier_local.conf)).

**À retenir :** un pare-feu qui refuse tout par défaut doit laisser passer le transport du VPN.

## Preuves

| Test | Résultat |
|---|---|
| Ticket Kerberos obtenu auprès du domaine | [capture](images/ticket_kerberos.png) |
| SSH refusé à un compte non autorisé | [capture](images/ssh_refus.png) |
| Page de supervision refusée à un commercial | [capture](images/apache_refus.png) |
| Apache arrêté volontairement | alerte 36 secondes plus tard |

![Page de supervision](images/supervision.png)

## Limites

- Sur CLIENT-01, les lecteurs réseau et le déploiement de 7-Zip n'ont pas fonctionné : ZeroTier
  démarre après Windows, donc le domaine est injoignable au démarrage.
- Les règles sudo s'additionnent : un rôle limité n'a de sens que si la personne n'est pas aussi
  dans un groupe plus large.

## Fichiers

`config/` contient des **extraits** des fichiers de configuration, sans mot de passe. Les scripts
complets ne sont pas inclus.
