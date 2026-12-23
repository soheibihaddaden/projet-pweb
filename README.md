# Projet web (PHP)

Projet universitaire de groupe (2022) : site d'une section d'étudiants, avec inscription confirmée par e-mail et messagerie (`chatapp/`).

## Configuration

- PHP avec l'extension `mysqli`, et une base MySQL locale nommée `chat`.
- L'envoi des e-mails de confirmation lit le compte SMTP dans deux variables d'environnement :

| Variable | Contenu |
| --- | --- |
| `SMTP_USERNAME` | Adresse Gmail d'envoi |
| `SMTP_PASSWORD` | Mot de passe d'application de ce compte |

Ne jamais écrire ces valeurs dans le code.
