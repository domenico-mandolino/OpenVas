# OpenVas

Analyse et Sécurisation d'Infrastructures avec OpenVAS

Introduction du sujet
Vous êtes analyste en cybersécurité, chargé d’évaluer la sécurité des
systèmes d’une entreprise. Celle-ci utilise plusieurs machines, certaines sans
mises à jour récentes, ce qui pourrait présenter des vulnérabilités.

PS : Merci de lire complètement le sujet avant de commencer !

Job 01

Vous devez installer et configurer un serveur openvas depuis une VM debian
12

Job 02

Pour tester le serveur vous allez créer des VM « vulnérables » ( sans maj après
installation )
Pour cela vous allez créer une VM Windows 10 sans MAJ ( déconnecter la
carte réseau pendant l’installation ).



Et aussi une ou 2 VM debian 11 sans MAJ avec apache/nginx mysql/mariadb
et serveur FTP

Job 03

Ajoutez les VM cibles dans OpenVas , créez des tâches pour le scan CVE
uniquement .
Notez le temps requis et les vulnérabilités identifiées.

Job 04

Créez des tâches pour le scan complet et lancer les .
Notez le temps requis et les vulnérabilités identifiées.

Job 05

Notez les différences entre ce scan et le précédent en termes de résultats

Job 06

Comparez les rapports des deux types de scans pour chaque machine :
-Quelles vulnérabilités ont été détectées uniquement dans le scan complet ?
-Les vulnérabilités critiques identifiées dans le scan CVE apparaissent-elles
également dans le scan complet ?

Recherchez les détails des CVE critiques :
- Quels services ou logiciels sont affectés ?
- Quels risques ces vulnérabilités posent-elles à l’entreprise ?



Job 07

Correction des vulnérabilités : vous allez mettre à jours vos VM

1. Relancez les deux types de scans après correction :
- Un scan CVE uniquement.
- Un scan complet.
2. Analysez les nouveaux rapports :
- Les vulnérabilités critiques sont-elles corrigées ?
- Les correctifs appliqués ont-ils introduit de nouvelles vulnérabilités ?

Job 08

faire une synthèse des :
- Résultats des scans :
- Résumé des vulnérabilités détectées par chaque type de scan.
- Comparaison des résultats.
- Analyse des vulnérabilités critiques (CVE).

- Corrections appliquées :
- Description des actions entreprises.
- Résultats des scans post-correction.

Pour Aller plus loin

Maintenant vous voulez visualiser les résultats des scans de vulnérabilités
dans un tableau de bord dédié.



Vous devez intégrer OpenVAS avec un SIEM :
ELK Stack, Splunk,Wazuh,Graylog

Compétences visées

➔ Administrer et sécuriser les infrastructures systèmes
➔ Mettre en œuvre et optimiser la supervision des infrastructures
➔ Participer à la détection et au traitement des incidents de sécurité

Rendu

L’évaluation se fera sous forme de présentation en soutenance avec
support à l’équipe pédagogique.

Base de connaissances

➔ Greenbone
➔ Base CVE
➔ openvas
➔ Forum de la communauté Greenbone
➔ Outils pour la gestion des CVE
