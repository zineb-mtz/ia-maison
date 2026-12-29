# IA maison — une passerelle multi-LLM souveraine pour un foyer

[🇬🇧 English](README.md) · 🇫🇷 Français

> Une interface de chat unique, trois voies de modèles selon la sensibilité des données, des budgets plafonnés, aucun service exposé sur Internet.
> Auto-hébergé sur du matériel grand public : un NAS et un ordinateur personnel.

## Pourquoi

1. **Autonomie** : ne dépendre d'aucun fournisseur d'IA unique, et pouvoir changer de modèle sans changer d'outil.
2. **Sécurité des données** : les données sensibles ne quittent pas la maison. Le reste part vers le fournisseur adapté, avec des règles explicites.

## Architecture

```
Appareils du foyer
   │  réseau privé chiffré (VPN maillé), aucun port ouvert
   ▼
┌──────────── NAS (conteneurs isolés) ────────────┐
│  Interface de chat  ──►  Passerelle LLM          │
│  (Open WebUI)            (Bifrost : clés         │
│                           virtuelles, budgets,   │
│                           journaux)              │
└───────────────────────┬─────────────────────────┘
       ┌────────────────┼────────────────┐
       ▼                ▼                ▼
   LOCALE           EUROPE            MONDE
   modèle ouvert    hébergeur UE      fournisseur
   sur un poste     (API)             international (API)
   du foyer
```

| Voie | Où tourne le calcul | Pour quoi | Coût |
|---|---|---|---|
| Locale | un ordinateur du foyer | santé, documents personnels, tâches d'arrière-plan | nul |
| Europe | hébergeur européen | textes courants sans données sensibles | faible |
| Monde | fournisseur international | travail complexe, sans données personnelles | plafonné |

**Règle d'usage** : une conversation sensible ne change jamais de voie. Changer de modèle en cours de conversation renvoie tout l'historique au nouveau modèle : pour changer de voie, on ouvre une nouvelle conversation.

## Principes

1. **L'humain d'abord**.
2. **L'open source d'abord**.
3. **Ne rien construire qui existe déjà** : la passerelle est un logiciel existant, pas du code maison.
4. **Défense en profondeur** : plusieurs verrous indépendants plutôt qu'une seule protection.

## Choix techniques

| Besoin | Choix | Écarté, et pourquoi |
|---|---|---|
| Interface | Open WebUI | alternatives moins adaptées à un usage familial multi-comptes |
| Passerelle | Bifrost | LiteLLM : incidents de sécurité sur sa chaîne de publication ; passerelle maison : inutile |
| Accès distant | VPN maillé (Tailscale), service publié **uniquement** sur le réseau privé | tunnel d'un tiers qui déchiffre le trafic ; ouverture de ports : exclue |
| Hébergement | NAS du foyer | serveur loué : l'historique des conversations serait stocké hors de la maison |
| Modèle local | Ollama sur un poste du foyer | sur le NAS : puissance insuffisante |
| Voie Europe | hébergeur européen d'API de modèles ouverts | appel direct à un fournisseur hors UE |

## Sécurité

Voir [`SECURITY.fr.md`](SECURITY.fr.md) pour le modèle de menace complet ([English](SECURITY.md)).

| Risque | Mesure |
|---|---|
| Accès depuis Internet | Aucun port ouvert ; les services ne sont publiés que sur le réseau privé |
| Accès depuis le réseau local | Ports des conteneurs liés à la boucle locale uniquement ; le modèle local n'écoute que sur l'interface du réseau privé |
| Modèle local sans authentification | Règle d'accès du VPN (seul le NAS peut le joindre) + pare-feu du poste |
| Usage non autorisé de la passerelle | Authentification obligatoire sur chaque appel de modèle (clé virtuelle) |
| Dépenses incontrôlées | Budgets mensuels par clé et par fournisseur, plus une limite chez chaque fournisseur |
| Fuite des clés des fournisseurs | Elles restent dans la passerelle ; les applications ne reçoivent que des clés virtuelles révocables |
| Données sensibles envoyées pour générer un titre | Les tâches d'arrière-plan de l'interface utilisent la voie Locale |
| Comptes non voulus | Inscriptions libres désactivées |
| Mise à jour piégée ou cassante | Versions figées, mises à jour manuelles après sauvegarde et lecture des notes de version |
| Conteneur compromis | Réseau de conteneurs isolé ; règle de pare-feu du NAS limitée au seul réseau du projet |
| Secrets | Jamais dans le dépôt ; gestionnaire de mots de passe |

## Déploiement (résumé)

Les valeurs (versions, ports, adresses) sont volontairement absentes : elles se définissent dans un fichier `.env` local, jamais publié.

1. **NAS** : voir [`deploy/`](deploy/). Créer les dossiers de données avec le propriétaire attendu par l'image de la passerelle, remplir `.env`, lancer `docker compose up -d`, publier les deux services sur le réseau privé uniquement, puis vérifier qu'aucun port n'est lié à une autre interface que la boucle locale.
2. **Passerelle** :
   - exiger une clé virtuelle sur chaque appel ;
   - déclarer les trois fournisseurs (le fournisseur local nécessite d'autoriser les adresses privées) ;
   - créer une clé virtuelle par application, avec ses modèles autorisés et un budget.
3. **Interface** :
   - se connecter à la passerelle avec la clé virtuelle ;
   - choisir le modèle local comme modèle de tâches ;
   - désactiver les inscriptions libres.
4. **Poste local (macOS)** : modèle de service dans [`mac/`](mac/).
   1. Empêcher l'application Ollama de se lancer à la connexion (elle démarrerait sa propre instance sur la boucle locale).
   2. Copier le modèle de service dans `~/Library/LaunchAgents/`, remplir les valeurs, puis le charger avec `launchctl load`.
   3. Autoriser le binaire `ollama` lui-même, et pas seulement l'application, dans le pare-feu macOS (`socketfilterfw --add` puis `--unblockapp`).
   4. Vérifier avec `lsof` que le modèle n'écoute que sur l'adresse du réseau privé.
   5. Empêcher la mise en veille quand le poste est sur secteur.

   Retour arrière : `launchctl unload`, puis supprimer le fichier.

## Pièges rencontrés

| Symptôme | Cause réelle | Solution |
|---|---|---|
| La passerelle redémarre en boucle (« not writable ») | Le dossier monté n'appartient pas à l'utilisateur du conteneur | Donner le dossier à l'utilisateur prévu par l'image |
| Les conteneurs ne résolvent aucun nom | **Le pare-feu du NAS bloquait tout trafic sortant des réseaux Docker** : ce n'était pas le DNS | Règle d'autorisation pour le réseau du projet, placée avant la règle de refus |
| Changer de serveur DNS dans compose ne change rien | Même cause : rien ne sortait | Tester d'abord un `ping` vers une adresse IP depuis un conteneur |
| Le NAS ne joint pas le poste local | Appareils sur deux comptes VPN ; un appareil partagé est en quarantaine (il ne peut pas initier de connexion) | Partage croisé + connexions sortantes du VPN activées sur le NAS |
| Le modèle local ne répond pas au NAS | Service arrêté avec le terminal, ou lancé par l'application sur la boucle locale | Service de démarrage dédié + binaire autorisé dans le pare-feu |
| Beaucoup de jetons pour peu de questions | Titres, étiquettes et suggestions générés en arrière-plan | Modèle de tâches local, ou tâches désactivées |

### Règles d'accès du VPN

Quand le NAS et le poste local appartiennent à deux comptes VPN différents, chacun est partagé vers l'autre. N'autoriser que deux flux :

- appareils du foyer → NAS, sur les seuls ports publiés ;
- NAS → poste local, sur le seul port du modèle.

Méthode : sauvegarder la politique existante, valider le flux NAS → poste **avant** de restreindre, puis remplacer la règle « tout vers tout » et retester immédiatement. Entre deux comptes, la politique qui s'applique n'est pas toujours évidente : seul le test fait foi.

## Feuille de route

- [ ] Resserrer les règles d'accès du VPN entre les deux comptes
- [ ] Conversations privées entre utilisateurs
- [ ] Traitement des documents (embeddings) par le modèle local
- [ ] Pseudonymisation avant les voies externes

## Licence

MIT.
