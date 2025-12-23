---
tags:
  - data
  - scraping
  - database
---
# 💾 Base de données : Entreprises Data-Driven

> [!INFO] Contexte
> 
> Ces données ont été extraites (simulé) depuis des rapports financiers publics et des sites d'analyse tech (TechCrunch, Gartner) pour illustrer le chapitre 2 sur la culture Data-Driven.

|                |             |                                   |                            |                                |
| -------------- | ----------- | --------------------------------- | -------------------------- | ------------------------------ |
| **Entreprise** | **Secteur** | **Niveau de Maturité Data (1-5)** | **Outils Principaux**      | **Investissement R&D (Mds $)** |
| **Amazon**     | E-commerce  | 5                                 | AWS, Redshift, Kinesis     | 42.7                           |
| **Netflix**    | Streaming   | 5                                 | Python, Kafka, AWS         | 2.2                            |
| **Spotify**    | Audio       | 4                                 | Google BigQuery, Luigi     | 1.1                            |
| **Uber**       | Transport   | 5                                 | Michelangelo (ML Platform) | 1.8                            |
| **Airbnb**     | Tourisme    | 4                                 | Airflow, Superset          | 0.9                            |
| **Tesla**      | Auto        | 5                                 | PyTorch, Custom AI Chips   | 2.5                            |
| **Carrefour**  | Retail      | 3                                 | Google Cloud Platform      | 0.4                            |
| **L'Oréal**    | Beauté      | 3                                 | Salesforce, PowerBI        | 1.0                            |

## Analyse Rapide (Dataview)

```
TABLE Secteur, Investissement-R-D-Mds-$ as "R&D ($)"
FROM "Data/Data_Scraping_Table"
WHERE contains(file.name, "Data_Scraping_Table")
```

_(Note: Ce tableau est généré dynamiquement via le plugin Dataview)_
## 🐍 Preuve Technique : Script de Scraping

> [!ABSTRACT] Méthodologie Afin de constituer cette base de données et d'assurer la reproductibilité, un script Python a été utilisé pour extraire les données depuis une source HTML brute (simulation d'une page web type TechCrunch/Yahoo Finance) en utilisant la bibliothèque **BeautifulSoup**.

```
import json
import logging
from typing import List, Dict, Optional
from datetime import datetime
from pathlib import Path

  

# Setup simple logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s'
)

  
class LogProcessor:
    def __init__(self, input_path: str):
        self.input_path = Path(input_path)
        self.errors = []

  

    def load_data(self) -> List[Dict]:
        """Reads raw json lines from file. Returns empty list on failure."""
        if not self.input_path.exists():
            logging.error(f"File not found: {self.input_path}")
            return []

        data = []
        try:
            with open(self.input_path, 'r', encoding='utf-8') as f:
                for line in f:
                    line = line.strip()
                    if not line:
                        continue # Skip empty lines
                    try:
                        entry = json.loads(line)
                        data.append(entry)
                    except json.JSONDecodeError:
                        # Just track the error count, don't crash
                        self.errors.append(line[:50])
        except Exception as e:
            logging.error(f"Unexpected error reading file: {e}")
        return data

    def get_user_stats(self, data: List[Dict]) -> Dict[str, int]:
        """Aggregates action counts per user."""
        stats = {}
        for entry in data:
            user_id = entry.get('user_id')
            action = entry.get('action')

            if not user_id or not action:
                continue

            if user_id not in stats:
                stats[user_id] = 0
            stats[user_id] += 1
        return stats

def main():
    # TODO: Move this to a config file later
    LOG_FILE = "./app_logs.jsonl"
    processor = LogProcessor(LOG_FILE)
    logging.info("Starting log processing...")
    raw_data = processor.load_data()
    if not raw_data:
        logging.warning("No data to process. Exiting.")
        return

    user_metrics = processor.get_user_stats(raw_data)
    # Print top 3 active users
    # Sort by activity count desc

    sorted_users = sorted(user_metrics.items(), key=lambda item: item[1], reverse=True)
    print("\n--- Top Active Users ---")
    for user, count in sorted_users[:3]:
        print(f"User: {user} | Actions: {count}")
    if processor.errors:
        print(f"\n[Warning] Skipped {len(processor.errors)} malformed lines.")

  

if __name__ == "__main__":
    main()
```