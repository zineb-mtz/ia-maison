# Sécurité

[🇬🇧 English](SECURITY.md) · 🇫🇷 Français

## Ce que ce dépôt ne contient pas, volontairement

- aucun secret, aucune clé, aucun jeton ;
- aucune adresse IP, aucun nom d'hôte, aucun nom de réseau privé ;
- aucun numéro de port ;
- aucune version exacte des logiciels déployés ;
- aucun modèle précis de matériel ;
- aucune capture d'écran des interfaces d'administration.

Ces informations ne servent à rien pour reproduire le projet, mais aideraient à cibler une installation réelle.

## Modèle de menace (résumé)

| Menace | Hypothèse | Protection |
|---|---|---|
| Attaquant sur Internet | Aucune surface exposée | Aucun port ouvert ; publication sur le réseau privé uniquement |
| Appareil malveillant sur le Wi-Fi du foyer | Possible (invités, objets connectés) | Services liés à la boucle locale ; modèle local lié au réseau privé |
| Appareil compromis sur le réseau privé | Possible | Règles d'accès du VPN au strict nécessaire ; clé virtuelle obligatoire ; pare-feu du poste |
| Fuite d'une clé virtuelle | Possible | Budget plafonné, révocation immédiate, vraies clés jamais exposées |
| Image de conteneur piégée | Possible | Versions figées, pas de mise à jour automatique, notes de version lues avant chaque mise à jour |
| Données sensibles envoyées hors du foyer | Erreur humaine | Règle « une conversation sensible ne change jamais de voie » ; tâches d'arrière-plan en local |

## Hygiène du dépôt

- `.env` et `data/` exclus par `.gitignore`.
- Scanner les secrets avant chaque commit (par exemple `gitleaks protect --staged`).
- Activer la détection de secrets et la protection des envois (« push protection ») de GitHub.
- Double authentification sur le compte GitHub.
- Relire chaque fichier avant de passer le dépôt en public ; ne jamais coller de journaux bruts dans les issues.

## Signaler un problème

Ouvrir une issue **sans** joindre de journal, d'adresse ni de configuration réelle.
