Le chef d'œuvre n'est pas un concours de start-up, pas une innovation, pas non plus un produit fini, pas même un MVP. C'est un prototype.

# Projet Spot Me

Le projet spot me permet de géolocaliser des évènement, des bon plans des bonnes tables pour les partager avec une communauté. L'application s'adresse au grand public qui utilisera majoritairement sont téléphone portable, cependant l'application sert utilisable avec un ordinateur de bureau. 

## Principal fonctionnalités :
- Ajouter des spots (spoter)
- Modifier des spots (spoter)
- Supprimer des spots (spoter propriétaire)
- Crée un compte (visiteur)
- S'authentifier (anonyme)
- Modifier son mot de passe (spoter)
- accéder aux spot des autre utilisateurs (tous)
- accéder a mes spot (spoter)
- ajouter des spot en favoris (spoter)
- retrouver ces spots favoris (spoter)

## Acteur du projet : 
- Spoter : utilisateur authentifier et qui partage ces spots.
- Visiteur : un futur utilisateur qui n'a pas encore crée de compte.
- Anonyme : utilisateur enregistrer qui n'est pas authentifier.

## Divers : 
- Persona : utilisateur idéal avec son identité, culture, objectifs, frustrations.
- Benchmark, SWOT, MOSCOW
- Gestion de projet
- A partir du moment ou des fonctionnalité sont détaillées: maquettage, charte graphique (couleur, iconographique, police)

## Conception et modélisation de la base de données

### Dictionnaire de donné

#### Entité : spot
| Attribut | Type | Longueur / Précision | Obligatoire | Exemple |
|---|---|---|---|---|
| **Nom** | texte | 200 | OUI | La bowling des dunes |
| Description | texte | 2000 | NON | Un super bowling en famille |
| Image | texte | 41 | NON | sdfhj-sodk-azmmod-lkk-vbdsf.png |
| **Latitude** | Décimal | 9,6 | OUI | 40.741895 |
| **Longitude** | Décimal | 9,6 | OUI | -73.989308 |

#### Entité : catégorie
| Attribut | Type | Longueur / Précision | Obligatoire | Exemple |
|---|---|---|---|---|
| **Nom** | texte | 100 | OUI | Restaurant, Cinéma, Bar |

### Model Conceptuel de Données (MCD)
![Capture d’écran 2024-07-25 142121](https://github.com/user-attachments/assets/c74892bc-d302-4519-8cb9-eadadd41456d)

### Model Logique des Données Relationnel (MLD-R)
![Capture d’écran 2024-07-25 142325](https://github.com/user-attachments/assets/8d1da23e-b88c-4b08-8df6-25fb8f7bef88)


### Model Physique des Données (MPD)
```sql
CREATE TABLE t_categories (
  category_name VARCHAR(100),
  CONSTRAINT t_category_pkey PRIMARY KEY (category_name)
);

CREATE TABLE t_spots(
   spot_name VARCHAR(200),
   spot_lat DECIMAL(9,6),
   spot_lng DECIMAL(9,6),
   spot_desc VARCHAR(2000),
   spot_img VARCHAR(41),
   category_name VARCHAR(100)
   CONSTRAINT t_spot_pkey PRIMARY KEY(spot_name, spot_lat, spot_lng)
   CONSTRAINT t_spots_categories_fkey FOREIGN KEY (category_name) REFERENCES t_categories(category_name)
);

```

## Implementation de la base de donnée.

### Script DDL de la mise en place de la base de donnée:

```sql
DROP TABLE IF EXISTS t_spots;
DROP TABLE IF EXISTS t_categories;


CREATE TABLE t_categories (
  id_category int GENERATED ALWAYS AS IDENTITY,
  category_name VARCHAR(100),
  CONSTRAINT t_category_pkey PRIMARY KEY (id_category),
  CONSTRAINT t_category_ukey UNIQUE (category_name)
);

CREATE TABLE t_spots(
	id_spot int GENERATED ALWAYS AS IDENTITY,
	spot_name VARCHAR(200),
	spot_lat DECIMAL(9,6),
	spot_lng DECIMAL(9,6),
	spot_desc VARCHAR(2000),
	spot_img VARCHAR(41),
	category_id int,
	CONSTRAINT t_spot_pkey PRIMARY KEY (id_spot),
	CONSTRAINT t_spot_ukey UNIQUE (spot_name, spot_lat, spot_lng),
	CONSTRAINT t_spots_category_fkey FOREIGN KEY (category_id) REFERENCES t_categories(id_category)
);
```

### Scrpit DML d'initialisation des données

```sql
DELETE FROM t_spots;

INSERT INTO t_spots (spot_name,spot_lat,spot_lng) VALUES 
('Hellfest corners', 48.86049270629883, 2.3502705097198486),
('Le bouillon belge',48.84734344482422, 2.395885944366455);
```