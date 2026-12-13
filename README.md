# Hacking éthique

Index des notes et ressources de cybersécurité présentes dans ce dépôt. Les explications détaillées se trouvent dans les fichiers Markdown liés ci-dessous.

> **Utilisation autorisée uniquement.** Travaillez sur vos propres systèmes, dans un laboratoire isolé ou avec une autorisation écrite. Les ressources liées aux vulnérabilités, au phishing, aux malwares et au déni de service servent à l’apprentissage, à la défense et aux tests contrôlés.

## Parcourir les catégories

| Catégorie | Contenu | Notes |
|---|---|---|
| Cryptographie | Encodage, hachage, chiffrement et conversion de données. | [Présentation](Cryptographie/README.md) · [Outils](Cryptographie/site.md) |
| Forensics | Analyse de fichiers, métadonnées et images. | [Présentation](Forensics/README.md) · [Outils](Forensics/site.md) |
| OSINT | Recherche en sources ouvertes, géolocalisation, imagerie et veille. | [Présentation](OSINT/README.md) · [Catalogue classé](OSINT/site.md) |
| Sécurité web | Familles de vulnérabilités et méthodes de correction. | [Note](faille%20et%20hack/faille.md) |
| Injection SQL | Exercices et vérifications sur une application locale. | [Note de laboratoire](faille%20et%20hack/faille_SQL.md) |
| Malwares et Metasploit | Analyse et apprentissage en machines virtuelles isolées. | [Note](faille%20et%20hack/hack_les%20malwars.md) |
| Phishing et ingénierie sociale | Risques, sensibilisation et tests autorisés. | [Note](faille%20et%20hack/hack_phishing.md) |
| Résilience réseau | Notes sur le déni de service et les tests de charge contrôlés. | [Note](faille%20et%20hack/hack_ddos.md) |
| IA et programmation | Assistants, outils de développement et modèles locaux. | [Note](autre/coding.md) |
| Ressources générales | Apprentissage, documentation et ressources complémentaires. | [Note](autre/site.md) |

## Laboratoires web d’entraînement

Ces applications sont volontairement vulnérables. Exécutez-les en local ou dans un réseau de laboratoire isolé. Ne les exposez pas à Internet.

- [DVWA — Damn Vulnerable Web Application](https://github.com/digininja/DVWA) est une application PHP/MariaDB destinée à pratiquer des vulnérabilités web à différents niveaux. Son projet déconseille explicitement de l’installer sur un serveur accessible depuis Internet.
- [OWASP WebGoat](https://owasp.org/www-project-webgoat/) est un environnement pédagogique interactif qui enseigne des vulnérabilités fréquentes dans des applications Java. OWASP recommande de limiter son exposition et de le faire fonctionner en environnement sûr.

Les procédures d’exercice sont dans [la note sécurité web](faille%20et%20hack/faille.md) et [la note SQL](faille%20et%20hack/faille_SQL.md). Elles sont prévues pour `localhost` ou une cible couverte par une autorisation écrite.

## Site CYBER INDEX

La version statique existante est rangée dans [`speed site/`](speed%20site/). Après l’activation de Pages dans les paramètres du dépôt avec la source **GitHub Actions**, lancez manuellement le workflow [Publier CYBER INDEX sur GitHub Pages](.github/workflows/pages.yml) depuis l’onglet **Actions**.

## Index des notes

- [Cryptographie](Cryptographie/README.md) · [Forensics](Forensics/README.md) · [OSINT](OSINT/README.md)
- [Sécurité web](faille%20et%20hack/faille.md) · [Injection SQL](faille%20et%20hack/faille_SQL.md)
- [Malwares / Metasploit](faille%20et%20hack/hack_les%20malwars.md) · [Phishing](faille%20et%20hack/hack_phishing.md) · [Résilience réseau](faille%20et%20hack/hack_ddos.md)
- [IA et programmation](autre/coding.md) · [Ressources générales](autre/site.md)

## Sources OSINT

Le catalogue OSINT distingue les outils de recherche, de géolocalisation, d’imagerie et de veille. Il regroupe également des références pédagogiques et des communautés. Les ressources absentes des dossiers concernés ne sont pas dupliquées : par exemple, **Jimpl** et **AperiSolve** restent classés dans [Forensics](Forensics/site.md).
