# Journal des décisions techniques

Chaque choix important est noté ici avec sa raison et l'alternative écartée. En entretien, la question « pourquoi as-tu choisi X ? » revient toujours : les réponses sont ici.

| Date | Décision | Pourquoi | Alternative écartée |
| --- | --- | --- | --- |
| 01/12/2026 | Dataset Olist Brazilian E-Commerce | Données réelles anonymisées, 9 tables reliées, horodatages détaillés qui permettent de simuler un flux | Données générées de zéro (moins crédibles) |
| 01/12/2026 | Historique 2016-2017 chargé en batch, 2018 rejoué par un simulateur | Reproduire les deux situations réelles : migration initiale puis ingestion quotidienne | Tout charger d'un coup (pas d'incrémental à gérer) |
| 01/12/2026 | Architecture médaillon Bronze / Silver / Gold | Séparer brut, nettoyé et métier ; pouvoir tout rejouer depuis Bronze | Transformer directement à l'ingestion |
| 01/12/2026 | PostgreSQL comme entrepôt | Gratuit, SQL standard, connecteur natif Power BI | Base cloud (payante), DuckDB (moins proche d'un entrepôt partagé) |
| 01/12/2026 | Tout lancer avec Docker Compose | Environnement reproductible sur n'importe quelle machine | Installation manuelle de chaque service |
| 08/12/2026 | Python 3.12 dans un environnement virtuel | Isoler les librairies du projet | Python global |
| 08/12/2026 | `python -m pip` au lieu de `pip` | Le contrôle des applications de Windows bloque les `.exe` non signés du `.venv` | Désactiver la protection Windows (irréversible) |
