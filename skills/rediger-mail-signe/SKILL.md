---
name: rediger-mail-signe
description: Rédige un mail professionnel avec la signature officielle BoostMyMail de l'utilisateur. Utiliser quand l'utilisateur demande sa signature, ou d'écrire, préparer, répondre à ou envoyer un mail professionnel ou Outlook ("écris un mail à…", "prépare un brouillon pour…", "draft an email to…", "reply to this message").
---

# Rédiger un mail avec la signature officielle

Répondre et rédiger dans la langue de l'utilisateur, ou dans celle qu'il demande pour le mail.

La signature de l'entreprise est gérée par un service central. Ne jamais l'écrire de mémoire ni l'inventer : la récupérer avec l'outil `get_signature` du connecteur boostmymail-signatures.

## Étapes

1. **Identifier l'expéditeur.** Avec le connecteur boostmymail-signatures connecté via Microsoft 365, l'expéditeur est l'utilisateur connecté : inutile de passer son adresse. Sinon, utiliser son adresse si elle est connue (préférences, conversation), ou la demander une seule fois.
2. **Rédiger le corps du mail** en HTML simple (`<p>…</p>`). Terminer par une formule de politesse adaptée (« Cordialement, », « Bien à vous, »…), sans nom, fonction ni coordonnées : tout cela est dans la signature.
3. **Créer le brouillon avec `create_draft_with_signature`** (outil du connecteur boostmymail-signatures) dès que l'utilisateur veut un brouillon ou un envoi Outlook signé :
   - nouveau mail : `subject`, `bodyHtml`, `to`, éventuellement `cc` ;
   - réponse : `replyToMessageId` (identifiant Graph du message, trouvé par exemple avec la recherche de mails du connecteur Microsoft 365), `bodyHtml`, et `replyAll=true` pour répondre à tous ;
   - laisser `mode` vide : le serveur choisit la bonne signature (nouveau mail ou réponse, interne ou externe).
   L'outil insère lui-même la signature complète (images et mise en forme comprises). Si l'utilisateur préfère un autre outil de brouillon, suivre son choix.
4. **Envoyer, seulement sur demande explicite.** L'outil de brouillon n'envoie rien. Si l'utilisateur a demandé l'envoi, appeler ensuite `send_draft` avec l'identifiant renvoyé. Si la signature n'a pas pu être ajoutée, le signaler et demander confirmation avant d'envoyer.
5. **Sans brouillon Outlook** (mail à copier-coller), appeler `get_signature(mode, format="text")` et placer la signature telle quelle sous la formule de politesse, séparée par une ligne vide. Modes :
   - `newMail-external` : nouveau mail vers une adresse hors de l'entreprise ;
   - `newMail-internal` : nouveau mail vers un collègue (même domaine) ;
   - `reply-external` : réponse à un message venant de l'extérieur ;
   - `reply-internal` : réponse à un collègue.
6. **Livrer.** Indiquer que le brouillon est prêt à relire dans Outlook, ou que le mail est parti (avec le lien renvoyé s'il y en a un), ou donner le mail complet dans la réponse.

## En cas d'erreur

- Si `get_signature` ou `create_draft_with_signature` signale que la signature n'a pas pu être ajoutée, le dire en une phrase. Ne jamais fabriquer de signature de remplacement.
- Si `create_draft_with_signature` répond que la connexion Microsoft 365 ou les autorisations manquent, le dire à l'utilisateur ; ne pas se rabattre sur l'outil de brouillon Microsoft 365 sans le prévenir que la signature sera dégradée.
- Si l'utilisateur précise que l'add-in Outlook ajoute déjà la signature, ne pas appeler `get_signature`, pour éviter un doublon.
