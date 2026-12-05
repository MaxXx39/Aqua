# Suivi aquarium : page Home Assistant

Page web en un seul fichier (`index.html`, sans dépendance) qui remplace la saisie dans le Google Sheet :

- **Saisie** rapide sur téléphone : boutons − / +, clavier numérique, couleur en direct (bleu = bas, vert = OK, rouge = haut), dernier résultat et écart affichés. La salinité accepte `1.025`, `1025` ou `33` ppt.
- **Tableau** : dernières valeurs, tendance, mini-graphique, alertes, doses ReefDose du jour.
- **Analyse** : graphique par paramètre avec la zone cible et la tendance, consommation de KH, Ca et Mg (tests + doses ReefDose + ajouts manuels), dose conseillée, correction ponctuelle, conseils NO3/PO4.
- **Historique** : tableau coloré comme le Google Sheet, modification en touchant une ligne, export CSV et JSON.
- **Données stockées dans Home Assistant**, liées à ton utilisateur HA, avec une copie locale de secours. Ton historique du Google Sheet (déc. 2025 → déc. 2026) est importé au premier lancement.
- **Capteurs HA** publiés à chaque enregistrement : `sensor.aquarium_kh`, `_ca`, `_mg`, `_no3`, `_po4`, `_sal`, `sensor.aquarium_dernier_test` (attributs : statut, min, max, tendance…).

## Installation (5 minutes)

1. Copie `index.html` dans `/config/www/aquarium/index.html` sur ton HA, avec l'add-on *File editor* ou *Samba*. Crée le dossier `www` s'il n'existe pas, puis **redémarre HA** si `www` vient d'être créé.
2. **Paramètres → Tableaux de bord → Ajouter un tableau de bord → Page Web**
   - URL : `/local/aquarium/index.html`
   - Titre : `Aquarium`, icône : `mdi:fishbowl`
3. Ouvre le dashboard « Aquarium » dans l'appli HA : la pastille en haut indique **Home Assistant** en vert. Pas de token à saisir : la page réutilise ta session HA.
4. Onglet **Réglages** :
   - saisis le **volume net** du bac ;
   - pour chaque tête ReefDose, choisis le **produit** et l'**entité de dose journalière** créée par ha-reefbeat. Les entités contenant « dose » sont en tête de liste. Pour trouver la bonne : *Outils de développement → États*, filtre `dose`. Il faut celle qui vaut tes ml/jour programmés.
   - Si ton entité est un cumul « dosé aujourd'hui » remis à 0 à minuit, choisis le type *Cumul du jour*.

> Après une mise à jour de `index.html`, force le rafraîchissement dans l'appli : glisse vers le bas, ou vide le cache de l'appli.

## À savoir

- **Doses ReefDose** : la page lit l'historique HA des entités de dose (10 jours par défaut dans HA) et le mémorise jour par jour à chaque ouverture. L'historique de doses s'allonge donc à l'usage.
- **Capteurs `sensor.aquarium_*`** : HA ne les conserve pas après un redémarrage. Ils reviennent dès la prochaine ouverture de la page ou le prochain enregistrement. Ils permettent des automatisations, par exemple une notification si `statut` passe à `Bas`.
- **Effet des produits** (1 ml dans 100 L, modifiable dans Réglages) :
  - Red Sea Foundation A : +2 mg/L Ca ; B : +0,1 dKH ; C : +1 mg/L Mg (données Red Sea).
  - All For Reef : +0,056 dKH, +0,4 mg/L Ca, calculés à partir de l'étiquette. **À vérifier.**
- **Calcul de consommation** : `consommation/j = apport ReefDose moyen + ajouts manuels/j − évolution mesurée/j`, sur les 30 derniers jours (ou les 4 derniers tests, jusqu'à 90 jours, si les tests sont espacés). Avec des tests espacés ou dispersés, l'estimation est indicative : change la dose par paliers de 10 à 20 %.
- **Hors de HA** (navigateur seul) : la page fonctionne avec un stockage local. Pour la connecter, saisis l'URL et un token longue durée dans Réglages.

## Import de l'historique : choix faits

- Colonnes « Ajout » du tableau : Ca → Foundation A, KH → Foundation B, Mg → Foundation C (en ml).
- Colonne All for Reef : importée comme ajout manuel d'All For Reef (ml) à la date indiquée.
- `1025 33` (17/09) → salinité 33 ppt ; `35` (12/10) → 35 ppt.
- La ligne datée `12/11/2026`, placée entre le 06/10 et le 18/10, a été importée au **12/10/2026** (faute de frappe probable).
