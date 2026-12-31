# BoostMyMail Signatures

*[English version below](#english)*

Claude rédige vos mails Outlook et y ajoute la signature officielle de votre entreprise, telle qu'elle est gérée dans [BoostMyMail](https://www.boostmymail.com/) : images, mise en forme et bannières comprises.

## Prérequis

- Une signature BoostMyMail active pour votre adresse mail.
- Un compte Microsoft 365 professionnel ou scolaire. Les comptes personnels (Outlook.com, Hotmail) ne sont pas pris en charge.
- L'accord d'un administrateur Microsoft 365, si votre organisation l'exige pour les autorisations `Mail.ReadWrite` et `Mail.Send`.

## Démarrer

1. Installez le plugin.
2. À la première utilisation, connectez `boostmymail-signatures` : approuvez l'accès sur la page BoostMyMail, puis connectez-vous avec votre compte Microsoft 365.
3. Demandez un mail à Claude.

## Exemples

- « Quelle est ma signature mail ? »
- « Prépare un brouillon pour paul@exemple.fr pour décaler la réunion de jeudi à vendredi 10 h. »
- « Donne-moi un mail de relance à copier-coller, avec ma signature. »
- « Envoie ce brouillon. »

## Contenu du plugin

| Élément | Rôle |
|---|---|
| Skill `rediger-mail-signe` | Indique à Claude comment rédiger le mail et y ajouter la bonne signature. |
| Serveur MCP distant `boostmymail-signatures` | `https://mcp.boostmymail.com/mcp`, exploité par Boost My Mail. |

Le serveur fournit trois outils :

| Outil | Action |
|---|---|
| `get_signature` | Lit votre signature. |
| `create_draft_with_signature` | Crée un brouillon ou une réponse dans Outlook. N'envoie rien. |
| `send_draft` | Envoie un brouillon, seulement si vous le demandez. |

Le plugin n'exécute aucun programme sur votre ordinateur.

## Données et confidentialité

- **Envoyé au serveur BoostMyMail :** votre adresse mail professionnelle, issue de votre connexion Microsoft, et, pour un brouillon, l'objet, le corps et les destinataires du mail.
- **Transmis à Microsoft :** le brouillon est créé dans votre propre boîte par Microsoft Graph. Pour une réponse, le serveur lit le brouillon préparé par Microsoft, qui cite le message d'origine.
- **Conservé :** vos signatures, dans un cache de 3 heures. Le contenu des mails n'est pas enregistré par le serveur. Ses journaux techniques peuvent contenir votre adresse mail.
- **Accès :** vous ne pouvez récupérer que votre propre signature.

Voir la [politique de confidentialité](https://www.boostmymail.com/politique-de-confidentialite/).

## Dépannage

| Problème | Solution |
|---|---|
| « Aucune signature trouvée » | Vérifiez qu'une signature est attribuée à votre adresse dans BoostMyMail. |
| « Impossible d'obtenir l'accès à votre boîte Outlook » | Demandez à votre administrateur Microsoft 365 d'approuver l'application. |
| Une signature modifiée n'apparaît pas encore | Attendez jusqu'à 3 heures, le temps que le cache se renouvelle. |
| « Demande expirée » pendant la connexion | Recommencez dans le même navigateur, avec les cookies autorisés. |

Aide : [contacter Boost My Mail](https://www.boostmymail.com/contact/).

---

## English

Claude drafts your Outlook emails and adds your official company signature as managed in [BoostMyMail](https://www.boostmymail.com/en/), including images, formatting and banners.

**Requirements:** an active BoostMyMail signature for your email address and a Microsoft 365 work or school account. Personal accounts (Outlook.com, Hotmail) are not supported. Your organization may require an administrator to approve the `Mail.ReadWrite` and `Mail.Send` permissions.

**Getting started:** install the plugin, connect `boostmymail-signatures` on first use (approve access on the BoostMyMail page, then sign in with Microsoft 365), and ask Claude for an email.

**Examples**

- "What is my email signature?"
- "Draft an email to paul@example.com to move Thursday's meeting to Friday at 10."
- "Write a follow-up email I can copy and paste, with my signature."
- "Send this draft."

**What it contains:** one skill, `rediger-mail-signe`, and one remote MCP server run by Boost My Mail, `https://mcp.boostmymail.com/mcp`. Its tools are `get_signature` (reads your signature), `create_draft_with_signature` (creates an Outlook draft or reply, never sends) and `send_draft` (sends a draft, only when you ask). The plugin runs no program on your computer.

**Data and privacy:** the server receives your work email address from your Microsoft sign-in and, for drafts, the subject, body and recipients. It creates the draft in your own mailbox through Microsoft Graph. For replies, it reads the draft prepared by Microsoft, which quotes the original message. Signatures are cached for 3 hours; the server does not store email content. Its technical logs may contain your email address. You can only retrieve your own signature. See the [privacy policy](https://www.boostmymail.com/en/privacy-policy/).

**Support:** [contact Boost My Mail](https://www.boostmymail.com/contact/).
