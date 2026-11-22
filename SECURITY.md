# Politique de sécurité

## Signaler une vulnérabilité

Utiliser le signalement privé : onglet **Security** du dépôt concerné, puis
**Report a vulnerability**.

Ne pas ouvrir d'issue publique pour une vulnérabilité, et ne pas joindre de
détail d'exploitation dans un canal public.

## Délais

- accusé de réception : 72 heures ;
- première évaluation : 7 jours ;
- correctif : selon la gravité, en coordination avec la personne qui a signalé.

## Périmètre

Sont concernés : les applications web, desktop et mobile, le backend, la
passerelle temps réel, l'infrastructure et les contrats partagés.

## Bonnes pratiques attendues

- aucun secret dans le code ou dans l'historique Git ;
- dépendances maintenues à jour ;
- droits d'accès aux salons vérifiés côté serveur, jamais côté client seul ;
- journaux sans donnée personnelle exploitable.
