# MATHIS CYBER LAB

Laboratoire éducatif de cybersécurité, au thème Matrix noir et vert.

## Modules disponibles dans cette première version
- OSINT public : ouverture de recherches web et GitHub (les résultats doivent être vérifiés manuellement).
- RDAP : consultation des informations publiques d'enregistrement de domaines.
- DNS-over-HTTPS : requêtes A, AAAA, MX, TXT, NS et CNAME via Cloudflare.
- Analyse structurelle d'URL côté navigateur.
- SHA-256 via Web Crypto et génération aléatoire de mots de passe.
- Inspection locale de fichiers et empreinte SHA-256.
- SQL SQLite local via SQL.js (chargé depuis CDN).

## Lancer
Ouvrir `index.html` dans un navigateur moderne. Le projet Android contient la même interface dans une WebView.

## APK
GitHub Actions > Build Android APK > artifact `MATHIS-CYBER-LAB-APK`.

## Site
Activer GitHub Pages dans Settings > Pages, source GitHub Actions. Le workflow publie ensuite `index.html`.

## Sécurité et limites
Usage éducatif et défensif uniquement, sur systèmes possédés ou autorisés. Pas de DDoS offensif, intrusion, vol d'identifiants ou collecte de données privées. Les requêtes externes dépendent de la disponibilité des services et des restrictions CORS. Les outils nécessitant serveur, clés API ou permissions spéciales ne sont pas présentés comme opérationnels.
