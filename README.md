# Arrêtés de comptes – tableau de bord Power BI

Dépôt : https://github.com/doriantino/arretes-de-comptes-power-bi

Tableau de bord d'audit des arrêtés de comptes (agios, intérêts, commissions, TVA) d'une banque fictive, la **Banque du Littoral** (Cameroun, 15 agences), construit sur la structure des tables du core banking Amplitude.

Le rapport raconte une histoire en six actes, plus un sommaire, un épilogue et une annexe (21 pages). Il couvre les 122 contrôles du kit de contrôles :

1. **Découverts** : autorisations, dépassements, débits qui durent
2. **Dates de valeur** : jours de valeur, écritures rétroactives, échelle d'intérêts
3. **Agios facturés** : taux, commissions, TVA, retenue, taux d'usure
4. **Faveurs** : dérogations, revue, profils et fusions
5. **Comptabilisation** : du ticket d'arrêté à l'écriture, balance, créances en souffrance
6. **Habilitations** : séparation des tâches, comptes génériques, forçages

Exercice étudié : 2026 (janvier à novembre), comparé à la même période de 2025. Montants en FCFA, en euros en option.

![Sommaire du tableau de bord : chiffres clés, six actes et pages d'entrée par métier](images/sommaire.png)

## Voir le tableau de bord

- **Fichier Power BI prêt à l'emploi :** téléchargez `Arretes_de_comptes_Banque_du_Littoral.pbix` (591 Mo) depuis la [Release v1.0](https://github.com/doriantino/arretes-de-comptes-power-bi/releases/tag/v1.0) et ouvrez-le dans Power BI Desktop (gratuit). Les données sont déjà chargées : vous pouvez parcourir les 21 pages, filtrer et survoler les visuels sans rien actualiser.
- **Sans Power BI :** consultez l'export PDF `Arretes_de_comptes_PBIP.pdf`.

## Contenu du dépôt

| Élément | Description |
|---|---|
| `Arretes_de_comptes_PBIP.pbip` | Projet Power BI (format PBIP) à ouvrir dans Power BI Desktop |
| `Arretes_de_comptes_PBIP.Report/` | Pages et visuels du rapport (PBIR) |
| `Arretes_de_comptes_PBIP.SemanticModel/` | Modèle sémantique (TMDL) : tables, relations, mesures DAX |
| `Arretes_de_comptes_PBIP.pdf` | Export PDF du rapport (exercice 2026) |
| `Histoire du dashboard – Arrêtés de comptes.docx` | Le récit du tableau de bord, page par page |
| `Kit de contrôles – Arrêtés de comptes.xlsx` | Les 122 contrôles couverts |

## Données

Les données ne sont pas dans le dépôt : environ 12 Go de fichiers CSV entièrement fictifs. Aucun client, aucun collaborateur et aucune entreprise réels n'y figurent ; les utilisateurs sont désignés par des codes (par exemple AKW.GS3).

Pour actualiser le modèle, placez les tables dans un dossier `Donnees\Tables\`, puis remplacez la valeur d'exemple du paramètre Power Query `P_Dossier_Donnees` (`C:\Chemin\vers\Donnees\`) par le chemin de votre dossier `Donnees\`.

Le dictionnaire de données Amplitude de l'éditeur n'est pas diffusé.

## Contexte

Ce projet prolonge mon intervention technique dans la formation « Analyse des données dans l'environnement Amplitude Bank – ex Delta Bank », organisée par GFL Consulting Partners à Douala du 25 au 27 novembre 2026. J'y ai animé la partie technique : l'organisation des données et des paramètres d'Amplitude, les scripts et requêtes d'extraction, et la détection d'anomalies par l'analyse des données. Ce tableau de bord applique cette démarche à un cas complet, des tables Amplitude jusqu'aux contrôles chiffrés.

## Contact

dikoume383@gmail.com

© 2026 Dorian DIKOUME · Tous droits réservés · voir [LICENSE](LICENSE)
