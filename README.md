# 🗄️ Analyseur JSON pour Supabase - Dofus Monsters Database

Scripts python pour analyser un fichier JSON contenant les monstres Dofus (4,915 monstres) et le préparer pour un import dans Supabase.

## 📋 Contenu du projet

```
.
├── analyse_json.py             # ✨ Analyseur principal
├── export_to_supabase.py       # 📤 Exportateur de données vers CSV
├── README.md                   # 📖 Ce fichier
└── supabase_export/            # 📁 Répertoire généré (fichiers CSV d'export)
```

## 🚀 Utilisation rapide

### 1. Analyser la structure du JSON

```bash
python3 analyse_json.py
```

Cela génère un rapport complet avec:
- 📊 **Statistiques**: nombre d'objets, champs, tableaux
- 🌳 **Structure hiérarchique**: tous les champs et leurs types
- 🗄️ **Schéma SQL recommandé**: DDL prêt à copier-coller
- 📥 **Guide d'import**: étapes à suivre

### 2. Exporter les données vers Supabase

```bash
python3 export_to_supabase.py
```

Génère des fichiers CSV:
- `supabase_export/monsters.csv` - Table principale
- `supabase_export/monster_grades.csv` - Grades de monstres
- `supabase_export/monster_drops.csv` - Loot tables
- `supabase_export/monster_spells.csv` - Spells des monstres
- `supabase_export/monster_anims.csv` - Animations

## 📊 Résultats de l'analyse

### Statistiques
- **Total d'objets**: 4,915 monstres
- **Champs root**: 3 (rid, type, data)
- **Champs imbriqués**: 39
- **Tableaux détectés**: 10
- **Objets imbriqués**: 12

### Structure détectée

#### 🔹 Champs principaux
| Champ | Type SQL | Présence |
|-------|----------|----------|
| rid | integer | 100% |
| type | jsonb | 100% |
| data | jsonb | 100% |

#### 📚 Tableaux détectés

1. **data.grades.Array** (25 colonnes)
   - Contient 6 grades par monstre (grades 1-6)
   - Colonnes: lifePoints, level, wisdom, resistances, xp, etc.

2. **data.drops.Array** (13 colonnes)
   - Loot tables
   - Colonnes: objectId, dropId, percentDrop, criterions, etc.

3. **data.animFunList.Array** (4 colonnes)
   - Animations du monstre
   - Colonnes: animId, animName, animWeight, entityId

4. **data.spells.Array** / **data.spellGrades.Array**
   - Spells du monstre

5. **data.subareas.Array**
   - Zones où apparaît le monstre

## 🗄️ Schéma SQL Supabase

### Table principale: `monsters`

```sql
CREATE TABLE monsters (
  id BIGSERIAL PRIMARY KEY,
  rid integer NOT NULL,
  type jsonb NOT NULL,
  data jsonb NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

### Tables pour les tableaux

```sql
-- Grades de monstres (1-6)
CREATE TABLE monster_data_grades (
  id BIGSERIAL PRIMARY KEY,
  monster_id BIGINT NOT NULL REFERENCES monsters(id) ON DELETE CASCADE,
  grade integer,
  level integer,
  lifePoints integer,
  actionPoints integer,
  movementPoints integer,
  strength integer,
  intelligence integer,
  wisdom integer,
  chance integer,
  agility integer,
  earthResistance integer,
  fireResistance integer,
  waterResistance integer,
  airResistance integer,
  neutralResistance integer,
  gradeXp integer,
  -- ... autres champs
  created_at TIMESTAMP DEFAULT NOW()
);

-- Loot
CREATE TABLE monster_data_drops (
  id BIGSERIAL PRIMARY KEY,
  monster_id BIGINT NOT NULL REFERENCES monsters(id) ON DELETE CASCADE,
  dropId integer,
  objectId integer,
  percentDropForGrade1 numeric,
  percentDropForGrade2 numeric,
  percentDropForGrade3 numeric,
  percentDropForGrade4 numeric,
  percentDropForGrade5 numeric,
  criterions text,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Animations
CREATE TABLE monster_data_animfunlist (
  id BIGSERIAL PRIMARY KEY,
  monster_id BIGINT NOT NULL REFERENCES monsters(id) ON DELETE CASCADE,
  animId integer,
  animName varchar(50),
  animWeight integer,
  entityId integer,
  created_at TIMESTAMP DEFAULT NOW()
);
```

## 📥 Procédure d'import

### Étape 1: Créer les tables dans Supabase

1. Allez sur https://app.supabase.com
2. Sélectionnez votre projet
3. Ouvrez la console SQL
4. Collez le SQL généré par le script d'analyse
5. Exécutez

### Étape 2: Exporter les données

```bash
python3 export_to_supabase.py
```

Les fichiers CSV sont maintenant dans `supabase_export/`

### Étape 3: Importer via Supabase UI

**Option A: Via la console SQL**
```sql
-- Adapter les chemins selon votre système
\COPY monsters(rid, type, data) FROM STDIN WITH (FORMAT csv, HEADER true);
```

**Option B: Via Python (supabase-py)**

```python
from supabase import create_client
import pandas as pd

supabase = create_client(URL, KEY)

# Importer les monstres
df = pd.read_csv('supabase_export/monsters.csv')
for _, row in df.iterrows():
    supabase.table('monsters').insert(row.to_dict()).execute()

# Importer les grades
df_grades = pd.read_csv('supabase_export/monster_grades.csv')
for _, row in df_grades.iterrows():
    supabase.table('monster_data_grades').insert(row.to_dict()).execute()
```

**Option C: Via PostgREST API**

```bash
curl -X POST "http://localhost:3000/monsters" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d @monsters.json
```

## 🔍 Détails des données

### Exemple d'objet monstre

```json
{
  "rid": 2396748898127592475,
  "type": {
    "class": "MonsterData",
    "ns": "Core.DataCenter.Metadata.Monster",
    "asm": "Ankama.Dofus.Core.DataCenter"
  },
  "data": {
    "id": 46,
    "nameId": 5782,
    "gfxId": 12,
    "race": 11,
    "look": "{4908|||130}",
    "grades": [
      {
        "grade": 1,
        "monsterId": 46,
        "level": 16,
        "lifePoints": 90,
        "actionPoints": 5,
        "movementPoints": 3,
        ...
      },
      ...
    ],
    "drops": [...],
    "spells": [...],
    ...
  }
}
```

## 💡 Conseils d'optimisation

### Pour Supabase

1. **Utilisez JSONB pour les données complexes**
   - Les champs `data`, `type`, `bonusCharacteristics` sont en JSONB
   - Permet des requêtes JSON complexes

2. **Indexez les colonnes fréquemment utilisées**
   ```sql
   CREATE INDEX idx_monsters_grade ON monster_data_grades(grade);
   CREATE INDEX idx_monsters_level ON monster_data_grades(level);
   ```

3. **Configurez les RLS** (Row Level Security)
   ```sql
   ALTER TABLE monsters ENABLE ROW LEVEL SECURITY;
   CREATE POLICY "Lecture publique" ON monsters
     FOR SELECT USING (true);
   ```

4. **Optimisez les recherches**
   ```sql
   -- Exemple: trouver tous les monstres de grade 1
   SELECT m.*, g.*
   FROM monsters m
   JOIN monster_data_grades g ON g.monster_id = m.id
   WHERE g.grade = 1;
   ```

## 📈 Scalabilité

Pour les 2 millions de lignes mentionnées:
- Les 4,915 monstres représentent les **définitions** (metadata)
- Pour 2M de lignes, il faudrait une table d'**instances** ou d'**événements** séparée
- La structure proposée peut facilement supporter cette séparation

## 🛠️ Dépannage

### Erreur: "JSON ne peut pas être parsé"
- Vérifiez que le fichier est complet
- Utilisez `python3 -m json.tool monsters.json` pour valider

### Erreur lors de l'import CSV
- Vérifiez l'encodage UTF-8
- Vérifiez les délimiteurs (virgule vs point-virgule)
- Vérifiez les guillemets d'échappement

### Performance lente
- Limitez l'import par batch de 100-1000 lignes
- Créez d'abord les tables sans index
- Ajoutez les index après l'import

## 📝 Notes importantes

- ✅ Le script préserve tous les IDs avec leur valeur complète (`rid`)
- ✅ Les tableaux imbriqués sont normalisés en tables séparées
- ✅ Les objets complexes sont stockés en JSONB
- ✅ Les relations parent-enfant via `monster_id` FOREIGN KEY
- ⚠️ Vérifiez les encodages de caractères spéciaux dans les données
- ⚠️ Les critères complex (`criterions`) sont stockés en texte

## 📚 Ressources

- [Supabase SQL Editor](https://app.supabase.com/)
- [PostgreSQL JSON Functions](https://www.postgresql.org/docs/current/functions-json.html)
- [Supabase Python Client](https://github.com/supabase-community/supabase-py)
- [PostgREST Documentation](https://postgrest.org/)

---