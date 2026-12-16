# MATHIS CYBER LAB

Plateforme web éducative de cybersécurité, au thème Matrix noir et vert, conçue pour mobile, tablette et ordinateur.

## Projet
Le projet vise un catalogue de 80 modules : OSINT public, réseau, sécurité Web/API, SQL, cryptographie, mini-SOC, forensic, analyse Android, threat intelligence, Linux, Windows, Wi-Fi, cloud, conteneurs, sécurité IA, réponse aux incidents, conformité, CTF et bien plus.

Le détail complet est dans [CATALOGUE_MODULES.md](CATALOGUE_MODULES.md).

## Lancer le site
Ouvrir `index.html` dans un navigateur moderne. Pour le publier, activer GitHub Pages dans Settings > Pages et choisir GitHub Actions comme source.

## État réel
La version actuelle de `index.html` est un prototype fonctionnel comprenant notamment :
- recherches OSINT publiques via moteurs externes ;
- consultation RDAP ;
- requêtes DNS-over-HTTPS ;
- analyse structurelle d'URL ;
- calcul SHA-256 et génération de mots de passe ;
- inspection locale et empreinte de fichiers ;
- SQLite local via SQL.js (chargé depuis CDN).

Les autres modules du catalogue sont des objectifs de développement tant qu'ils ne sont pas implémentés et testés. Aucun résultat fictif ne doit être présenté comme réel.

## Sécurité
Usage éducatif et défensif uniquement, sur systèmes possédés ou explicitement autorisés. Aucun DDoS offensif, intrusion non autorisée, vol d'identifiants, contournement de comptes ou collecte de données privées. Les fonctions qui exigent un serveur, une clé API ou une permission spécifique doivent l'indiquer clairement.
