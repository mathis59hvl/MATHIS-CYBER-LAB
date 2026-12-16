# MATHIS CYBER LAB — Catalogue complet des modules

Objectif : une plateforme web responsive (mobile, tablette, ordinateur), éducative et défensive. Ce catalogue décrit les modules prévus ; un module n'est considéré comme opérationnel que lorsque son outil est réellement implémenté et testé. Les intégrations nécessitant serveur, permission, compte ou clé API doivent l'indiquer clairement.

## Modules principaux déjà définis

1. **OSINT public** — recherche de pseudonymes, profils et mentions publiques, domaines, sous-domaines, DNS, RDAP/WHOIS, dépôts publics, archives Web, réputation, métadonnées EXIF, corrélation sourcée et rapports.
2. **Réseau et infrastructure** — IP, DNS, ASN, RDAP, latence, traceroute lorsque possible, inventaire local autorisé, vérification de ports autorisée, TLS, certificats et cartographie.
3. **Sécurité Web et API** — HTTP, cookies, redirections, CSP, CORS, HSTS, robots.txt, sitemap, REST, GraphQL, JSON, XML, JWT et tests non destructifs.
4. **SQL et bases de données** — SQLite dans le navigateur, éditeur SQL, schéma, import/export ; MySQL et PostgreSQL uniquement avec serveur configuré.
5. **Cryptographie** — SHA-256/512, comparaison de hash, Base64, AES, RSA, signatures, certificats de test, génération et évaluation de mots de passe.
6. **Mini-SOC et défense** — journaux, alertes, anomalies, indicateurs DDoS, surveillance et atténuation, tests de charge limités aux infrastructures détenues ou autorisées, réponse à incident.
7. **Forensic** — métadonnées, EXIF, PDF et documents, empreintes, comparaison, hexadécimal, journaux, chronologie, conservation des preuves et rapports.
8. **Analyse Android** — APK statique, manifeste, permissions, composants exportés, signatures et audit de configuration.
9. **Threat Intelligence** — CVE, CVSS, MITRE ATT&CK, réputation, phishing, SPF/DKIM/DMARC, règles YARA en environnement isolé et veille publique légale.
10. **Académie et CTF** — cours progressifs, quiz, missions, glossaire, laboratoires isolés Web, Linux, réseau, API, SQL, crypto et forensic.
11. **Automatisation** — scripts dans bac à sable, tâches planifiées, historique, favoris, projets, liste de cibles autorisées, secrets protégés et exports PDF/CSV/JSON.
12. **Interface et espace de travail** — tableau de bord, recherche globale, navigation, notifications, paramètres, sources, niveau de confiance et état réel de chaque fonction.
13. **Audit de sécurité** — configurations Windows/Linux/Android, correctifs, services, comptes, permissions, pare-feu, sauvegardes et recommandations.
14. **Linux et terminal pédagogique** — commandes, fichiers, processus, permissions, utilisateurs, Bash/Python et exercices dans un bac à sable.
15. **Windows et administration** — inventaire, journaux, services, comptes, droits, pare-feu, tâches planifiées et diagnostic à partir de données autorisées.
16. **Wi-Fi et sécurité sans fil** — réseaux visibles avec permission, signal, configuration routeur, WPA2/WPA3/WPS, chiffrement et anomalies dans les journaux.
17. **Comptes et mots de passe** — robustesse, phrases secrètes, coffre local chiffré, MFA, politiques et vérification de fuites via services autorisés.
18. **Sécurité e-mail** — analyse d'en-têtes, SPF/DKIM/DMARC, liens suspects, pièces jointes et sensibilisation au phishing.
19. **Sécurité cloud** — audit AWS/Azure/GCP, IAM, stockage exposé, journaux, secrets et configuration.
20. **Docker et conteneurs** — images, ports, privilèges, Dockerfile, dépendances et environnement isolé.
21. **Code et chaîne logicielle** — analyse statique, dépendances vulnérables, secrets publiés, configuration Git, SBOM et rapports.
22. **Sécurité mobile** — permissions, stockage, communications, configurations et contrôles inspirés des référentiels mobiles.
23. **Bluetooth et IoT** — inventaire autorisé, configuration, firmware, journaux, protocoles et sécurité des objets connectés.
24. **Gestion des incidents** — tickets, sévérité, chronologie, preuves, playbooks, actions correctives et bilan.
25. **Gouvernance et conformité** — ISO 27001, NIST CSF, OWASP, RGPD, risques, actifs, continuité et reprise.
26. **CTF avancé** — challenges Web, réseau, Linux, crypto, forensic et reverse engineering dans des environnements conçus pour l'entraînement.

## Modules supplémentaires à ajouter

27. **Gestion de surface d'attaque (ASM)** — inventaire des domaines, actifs et services déclarés par l'organisation, suivi des changements et priorisation des expositions.
28. **Gestion des vulnérabilités** — suivi des constats, CVE associées, criticité, preuves, responsables, échéances et vérification des corrections.
29. **Modélisation des menaces** — diagrammes de flux, actifs, frontières de confiance, menaces STRIDE, scénarios d'abus et mesures de réduction des risques.
30. **Architecture Zero Trust** — identité, appareil, contexte, segmentation, moindre privilège et contrôles d'accès.
31. **IAM et contrôle d'accès** — rôles RBAC/ABAC, matrice de permissions, comptes à privilèges, cycle de vie des accès et revue périodique.
32. **Authentification et sessions** — MFA, passkeys, cookies, durée de session, révocation, récupération de compte et tests sur application de laboratoire.
33. **Sécurité DNS avancée** — DNSSEC, CAA, enregistrements MX, détection de mauvaises configurations et surveillance de changements.
34. **PKI et certificats** — chaîne de confiance, expiration, SAN, révocation, ACME et inventaire des certificats.
35. **Sécurité des navigateurs** — extensions, permissions, politiques, stockage local, CSP, isolation et paramètres de confidentialité.
36. **Sécurité des sauvegardes** — stratégie 3-2-1, chiffrement, immutabilité, tests de restauration et suivi des sauvegardes.
37. **Continuité d'activité** — BIA, RTO/RPO, scénarios de panne, plans de reprise et exercices.
38. **Sécurité des réseaux d'entreprise** — segmentation, VLAN, règles de filtrage, architecture, flux autorisés et revue des ACL.
39. **Protocoles réseau** — analyse pédagogique de PCAP fournis, filtres, DNS, TCP, UDP, HTTP, TLS et détection d'anomalies.
40. **Analyse de malwares défensive** — triage statique de fichiers fournis, hashes, chaînes, métadonnées et indicateurs, sans exécution sur le poste.
41. **Reverse engineering pédagogique** — formats de fichiers, désassemblage de binaires de démonstration et exercices CTF hors ligne.
42. **Sécurité IA et LLM** — prompt injection, fuite de données, permissions d'agents, validation des sorties, risques de plugins et tests sur banc d'essai.
43. **Sécurité des applications IA** — inventaire des modèles, données d'entraînement, contrôle d'accès, journaux, évaluation et gouvernance.
44. **Sécurité des API avancée** — schémas OpenAPI, authentification, autorisation objet, quotas, validation, inventaire et tests en environnement autorisé.
45. **Sécurité des Webhooks et WebSockets** — authentification, signatures, rejeu, origine, validation des messages et limitation de débit.
46. **Sécurité des paiements de démonstration** — bonnes pratiques PCI DSS, protection des données de test et analyse de flux fictifs ; aucune donnée bancaire réelle.
47. **Protection de la vie privée** — minimisation, analyse des permissions, suivi, cookies, consentement, données personnelles et risques de ré-identification.
48. **Sécurité physique et poste de travail** — verrouillage, chiffrement disque, mises à jour, périphériques, politique USB et checklist de durcissement.
49. **Gestion des secrets et clés** — détection de secrets dans des dépôts autorisés, rotation, coffre, variables d'environnement et journalisation sans divulgation.
50. **Conformité et preuves d'audit** — contrôles, pièces justificatives, écarts, plans d'action, responsables, historique et exports.
51. **Gestion des fournisseurs** — inventaire tiers, questionnaires, dépendances, risques, clauses de sécurité et suivi des plans correctifs.
52. **Veille et bulletin sécurité** — flux CVE, avis éditeurs, CERT/CSIRT, alertes filtrées et résumé des changements.
53. **Tableau de bord des actifs** — inventaire des appareils, logiciels, propriétaires, criticité, versions et dates de contrôle.
54. **Gestion des correctifs** — suivi des versions, priorisation par exposition, fenêtres de maintenance et validation après mise à jour.
55. **Détection d'hameçonnage** — analyse de domaine, URL, en-têtes et indicateurs, avec explication des signaux et faux positifs.
56. **Analyse de fichiers suspects** — type réel, signature, hash, taille, métadonnées, macros détectables et extraction sûre de chaînes.
57. **Sécurité des dépôts Git** — branches protégées, secrets, dépendances, signatures de commits, actions CI et règles de revue.
58. **Sécurité CI/CD** — permissions des workflows, provenance des artefacts, secrets, dépendances d'actions et contrôles avant déploiement.
59. **Infrastructure as Code** — analyse statique Terraform, Kubernetes YAML et fichiers de configuration pour repérer les erreurs courantes.
60. **Sécurité Kubernetes** — RBAC, namespaces, secrets, images, politiques réseau, admission et audit de manifests fournis.
61. **Sécurité des bases de données** — privilèges, chiffrement, sauvegardes, journaux, configuration et détection d'exposition.
62. **Sécurité des serveurs Web** — configuration TLS, en-têtes, permissions, répertoires, versions et recommandations de durcissement.
63. **Sécurité des systèmes Linux** — SSH, sudo, permissions, services, mises à jour, journaux et profils de durcissement.
64. **Sécurité des systèmes Windows** — Defender, pare-feu, audit policy, PowerShell logging, comptes et configuration de sécurité.
65. **Gestion des alertes** — déduplication, corrélation, enrichissement, escalade, acquittement et suivi du temps de résolution.
66. **Règles de détection** — bibliothèque de règles documentées, tests sur journaux synthétiques et correspondance MITRE ATT&CK.
67. **Chasse aux menaces (Threat Hunting)** — requêtes sur jeux de journaux fournis, hypothèses, indicateurs, résultats et notes d'investigation.
68. **Analyse de journaux avancée** — parsing, normalisation, filtres, recherche, tableaux et corrélation temporelle.
69. **Rapports et gestion de preuves** — modèles personnalisables, pièces jointes, empreintes, horodatage, journal d'accès et export.
70. **Gestion multi-projets** — espaces séparés, actifs autorisés, notes, tâches, historique et rapports par projet.
71. **Centre de documentation** — glossaire, fiches techniques, commandes, schémas, liens de référence et procédures.
72. **Simulateur de sensibilisation** — scénarios fictifs de phishing, mots de passe, MFA, pièces jointes et bonnes pratiques.
73. **Laboratoire de cryptographie avancée** — encodages, certificats, courbes elliptiques, échanges de clés et exercices de cryptanalyse jouets.
74. **Analyse de données structurées** — JSON, XML, CSV, YAML, validation de schémas, recherche et masquage de données sensibles.
75. **Surveillance de disponibilité** — vérification périodique de services que l'utilisateur contrôle, historique de disponibilité et alertes.
76. **Gestion de configuration** — références de configuration, comparaison, dérive, validation et historique des changements.
77. **Inventaire des licences** — composants logiciels, licences, versions, dépendances et alertes de conformité.
78. **Tableau de bord de maturité** — niveaux de capacité, indicateurs, écarts, objectifs et progression.
79. **Gestion des risques** — registre, probabilité, impact, traitement, acceptation, propriétaire et revue.
80. **Centre d'aide interactif** — assistant de navigation, explication des résultats, définitions, dépannage et parcours guidés.

## Règles de réalisation

- Site web uniquement : pas d'APK requis.
- Interface responsive et accessible sur téléphone, tablette et ordinateur.
- Chaque outil affiche son état : **opérationnel**, **API requise**, **serveur requis**, **permission requise**, **laboratoire uniquement** ou **à développer**.
- Ne jamais afficher de faux résultats ou prétendre qu'un test a été exécuté lorsqu'il ne l'a pas été.
- Les scans et tests actifs doivent être limités aux actifs possédés ou explicitement autorisés.
- Aucun DDoS offensif, botnet, vol d'identifiants, intrusion non autorisée, contournement de comptes ou collecte de données privées.
- Les résultats OSINT doivent citer leurs sources, signaler les incertitudes et éviter les conclusions d'identité non vérifiées.
