import os
import requests

API_URL = "https://healthstats-api.example.com/records"
API_KEY = os.getenv("API_KEY")

def anonymize(record):
    return {
        "patient_id": hash(record["email"]),
        "age_group": record["date_of_birth"][:4],
        "zip_prefix": record["zip_code"][:3],
        "job_category": record["job_title"],
        "diagnosis_notes": record["diagnosis_notes"]
    }

records = []

for page in range(1, 11):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()

    cleaned = [anonymize(r) for r in data["results"]]
    records.extend(cleaned)

save_to_database(records)
