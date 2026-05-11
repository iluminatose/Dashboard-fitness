# 📱 FitTrack — Guide d'installation & d'utilisation

---

## 1. Installation sur iPhone / iPad

### Étape 1 — Ouvrir l'application
1. Envoie le fichier `index.html` sur ton iPhone (AirDrop, iCloud Drive, Mail, etc.)
2. Ouvre **Safari** (pas Chrome, pas Firefox — Safari uniquement pour "Ajouter à l'écran d'accueil")
3. Appuie sur le fichier → il s'ouvre dans Safari

### Étape 2 — Ajouter à l'écran d'accueil
1. Dans Safari, appuie sur l'icône **Partager** (carré avec flèche vers le haut)
2. Fais défiler → **"Sur l'écran d'accueil"**
3. Nomme l'app **FitTrack** → **Ajouter**

✅ L'app apparaît maintenant comme une vraie app sur ton écran d'accueil !

### Accès hors ligne
- L'app fonctionne **100% hors ligne** une fois le fichier ouvert
- Toutes les données sont stockées dans le **localStorage de Safari**
- Ne pas vider le cache Safari sans avoir exporté tes données avant !

---

## 2. Utilisation quotidienne

### 📊 Dashboard
Affiché automatiquement au démarrage. Se met à jour en temps réel.

### 🥗 Onglet Nutrition
**"Ajouter repas"** :
- Sélectionne la date, le type de repas
- Tape un aliment dans la barre de recherche (base de 50+ aliments intégrée)
- Clique sur l'aliment → calories et macros se remplissent automatiquement
- Ajuste la quantité → les valeurs recalculent en temps réel
- Clique **Ajouter l'aliment**

**"Aujourd'hui"** : résumé du jour avec barres de progression calories/protéines

**"Historique"** : graphiques des 14 derniers jours

### 🏋️ Onglet Training
- Remplis le formulaire pour chaque exercice de ta séance
- Tu peux logger plusieurs exercices pour la même date/séance
- Les graphiques montrent tes séances par semaine

### ❤️ Onglet Santé
- Poids quotidien, pas, sommeil, énergie, stress, glycémie
- Mensurations (taille, poitrine, bras, cuisse)
- Un seul enregistrement par date (le dernier remplace le précédent)

### 🎯 Onglet Objectifs
- Modifie tous tes objectifs ici
- **Appuie sur "Enregistrer"** après toute modification
- Section Import/Export en bas

### 🏅 Onglet Badges
- Se débloquent automatiquement selon ta progression
- Vérifié à chaque saisie de données

---

## 3. Import de données CSV

### Format des fichiers
**nutrition** :  `date,repas,aliment,quantite,calories,proteines,glucides,lipides`
**entrainement** : `date,seance,exercice,series_prevues,reps_prevues,charge_cible,series_reelles,reps_reelles,charge_reelle,cardio_duree,ressenti`
**sante** : `date,poids,pas,sommeil,energie,stress,glycemie_matin,tour_taille,tour_poitrine,tour_bras,tour_cuisse,commentaire`

### Comment importer
1. Onglet **Objectifs** → section Import
2. Appuie sur la zone correspondante (Nutrition / Entraînement / Santé)
3. Sélectionne ton fichier CSV ou JSON
4. Les données s'importent instantanément

> ⚠️ L'import **ajoute** les données existantes, il ne les remplace pas.

---

## 4. Export des données

Dans **Objectifs → Exporter** :
- **JSON** : export complet de tout (nutrition + training + santé + objectifs + badges)
- **CSV Nutrition** : seulement les repas
- **CSV Training** : seulement les séances
- **CSV Santé** : seulement les données santé/poids/pas

### Recommandation
**Exporte en JSON chaque semaine** comme sauvegarde. En cas de problème (cache vidé, changement d'appareil), tu réimportes ce JSON et tout revient.

---

## 5. Modifier les objectifs

Dans l'onglet **Objectifs** :

| Champ | Valeur par défaut | Description |
|-------|------------------|-------------|
| Poids de départ | 135 kg | Ton poids au 1er jour |
| Poids objectif | 110 kg | Ta cible finale |
| Calories objectif | 2800 kcal | Apport journalier cible |
| Protéines min | 200 g | Minimum journalier |
| Protéines max | 220 g | Maximum journalier |
| Pas min | 8 000 | Objectif bas |
| Pas max | 10 000 | Objectif haut |
| Séances min | 4 | Minimum par semaine |
| Séances max | 5 | Maximum par semaine |

**Toujours cliquer "Enregistrer les objectifs"** après modification.

---

## 6. Transférer sur un nouvel appareil

1. Sur l'ancien appareil : **Objectifs → Export JSON**
2. Envoie le fichier JSON sur le nouvel appareil (AirDrop, iCloud, etc.)
3. Sur le nouvel appareil, ouvre `index.html` dans Safari
4. **Objectifs → Import** → sélectionne le fichier JSON
5. Toutes tes données sont restaurées ✅

---

## 7. Base d'aliments intégrée (50+ aliments)

L'app connaît automatiquement les calories et macros de :
- Viandes : poulet, dinde, bœuf, saumon, thon, crevettes, œufs
- Laitages : skyr, fromage blanc, yaourt, cottage cheese, whey
- Féculents : riz, pâtes, avoine, quinoa, patate douce
- Légumes : brocoli, épinards, courgette, tomate, carottes...
- Légumineuses : lentilles, pois chiches, haricots
- Fruits : banane, pomme, avocat, fraise, myrtille
- Matières grasses : huile d'olive, amandes, noix, beurre de cacahuète

Pour un aliment non référencé, saisis les macros manuellement.

---

## 8. Sauvegardes recommandées

| Fréquence | Action |
|-----------|--------|
| Chaque jour | Aucune — données sauvegardées automatiquement |
| Chaque semaine | Export JSON + CSV |
| Avant vider cache | Export JSON obligatoire |
| Changement d'iPhone | Export JSON + réimport |

---

*FitTrack — Application locale 100% privée. Aucune donnée envoyée en ligne.*
