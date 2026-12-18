# Pipeline CV Zero-Trust (Sécurité ATS)

Proposition d'architecture pour l'étape 2 chez Relevance Studio (poste de développeur·se senior — front-end, full-stack et intégrations).

## Le problème de départ
Quand un candidat dépose un CV sur un portail carrière, on ne peut pas se fier à ce qu'il prétend être. Un fichier de 2 Go, un HTML caché derrière une extension `.pdf` ou un document piégé ne doit jamais s'exécuter dans le navigateur de la recruteuse ni se retrouver accessible depuis un autre compte client (locataire).

## Parcours d'un fichier, de l'envoi à la lecture
1. **Entrée et garde-fous** : le navigateur reçoit une URL pré-signée à durée limitée vers `quarantine/{tenant_id}/{upload_id}`. Le plafond de taille coupe net les fichiers hors normes (comme 2 Go) et la vérification des en-têtes binaires (*magic bytes*) filtre les faux formats dès l'arrivée.
2. **File d'attente et dédoublonnage** : l'envoi déclenche un message vers une file de type Service Bus. Un *worker* idempotent calcule l'empreinte SHA-256 pour éviter de retraiter deux fois le même document.
3. **Antivirus et nettoyage (CDR)** : passage à l'antivirus, puis reconstruction/aplatissement du PDF (sans JavaScript ni champs interactifs). Un fichier HTML déguisé en PDF est écarté ou isolé plutôt que servi tel quel.
4. **Classement étanche** : selon le verdict, le fichier part vers `clean/{tenant_id}/{candidate_id}/{doc_id}` (avec chiffrement propre au locataire) ou vers `blocked/`.
5. **Diffusion maîtrisée** : l'aperçu passe par un domaine distinct, sans cookies de session ATS, avec une `Content-Security-Policy` stricte, `X-Content-Type-Options: nosniff` et une vérification d'accès (`user.tenant_id == doc.tenant_id`).

## Si l'antivirus tombe en panne : mode *fail-closed*
- Le document reste en `SCAN_PENDING` : *circuit breaker*, reprises exponentielles et alerte côté SRE/SecOps.
- Aucun passage en `CLEAN` et aucun téléchargement du fichier brut tant que la validation n'est pas revenue.
- Côté recruteuse, la fiche reste consultable avec ses métadonnées et un simple badge *« Analyse de sécurité en cours »*, sans bloquer le reste du travail.

## Ce qu'on a volontairement écarté
- **Scanner en direct dans la requête HTTP** : trop exposé aux *timeouts* et aux pics mémoire.
- **Faire confiance à l'extension ou au `Content-Type`** : trop facile à contourner.
- **Laisser passer en cas de doute (*fail-open*)** : le risque XSS ou malware colle mal avec la Loi 25 et SOC 2 Type II.