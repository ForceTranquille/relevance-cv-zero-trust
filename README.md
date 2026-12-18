\# Zero-Trust CV Pipeline (ATS Security)



Architecture proposée pour l'étape 2 de candidature chez Relevance Studio

(\*Développeur·se senior — Front-end, Full-stack et intégrations\*).



\## Problème

Un fichier téléversé sur un site carrière (HTML déguisé en PDF, 2 Go, malware) ne doit

jamais s'exécuter dans la session de la recruteuse ni fuiter vers un autre locataire.



\## Flux de bout en bout

1\. \*\*Ingress \& Quota\*\* : URL pré-signée courte vers un conteneur `quarantine/{tenant\_id}/{upload\_id}`

&#x20;  (plafond de taille + validation des \*magic bytes\*, rejet immédiat des 2 Go).

2\. \*\*Événement \& Idempotence\*\* : publication sur file type Service Bus -> worker idempotent

&#x20;  (déduplication par empreinte SHA-256).

3\. \*\*Scan \& Désarmement (CDR)\*\* : scan AV + réécriture/aplatissement PDF (sans JS ni formulaires) ;

&#x20;  rejet ou isolation d'un HTML déguisé en PDF.

4\. \*\*Promotion cloisonnée\*\* : `clean/{tenant\_id}/{candidate\_id}/{doc\_id}` (chiffrement par locataire)

&#x20;  ou `blocked/`.

5\. \*\*Egress sécurisé\*\* : domaine séparé sans cookies de session ATS, `Content-Security-Policy`

&#x20;  stricte, `X-Content-Type-Options: nosniff`, contrôle ABAC/RBAC (`user.tenant\_id == doc.tenant\_id`).



\## Panne antivirus (fail-closed)

\- Statut `SCAN\_PENDING`, \*circuit breaker\* + \*retry\* exponentiel, alerte SRE/SecOps.

\- Aucune promotion en `CLEAN` ni téléchargement brut tant que le scan n'est pas validé.

\- UX recruteuse : badge \*« Analyse de sécurité en cours »\* sans bloquer la fiche ni les métadonnées.



\## Compromis écartés

\- \*\*Scan synchrone HTTP\*\* : \*timeouts\* et saturation mémoire.

\- \*\*Confiance MIME / extension\*\* : contournable (HTML déguisé en PDF).

\- \*\*Fail-open\*\* : risque XSS/malware incompatible avec Loi 25 et SOC 2 Type II.

