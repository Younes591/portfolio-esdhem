# Portfolio – Younes Chihani (L2 ESDHEM, TDE)

Site statique publié sur GitHub Pages.

| Fichier | Rôle |
| --- | --- |
| `index.html` | Accueil : parcours, thèmes maîtrisés, prestations, lien vers la page de contact |
| `contact.html` | Formulaire (nom, email, organisation, message, date_souhaitee, heure_souhaitee) envoyé en POST au Webhook n8n ; affiche la référence renvoyée |
| `style.css` | Mise en page |

Le formulaire appelle l'URL de production du Webhook n8n `portfolio-contact`
(workflow « TP Portfolio – Page de contact »). Aucune clé ni donnée personnelle n'est stockée dans le code.
