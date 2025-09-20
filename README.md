"""
SQL-driven Data Quality Engine with Auto-Repair Suggestions
Single-file program demonstrating data quality detection and repair suggestions.
"""

import psycopg
import pandas as pd
from sklearn.linear_model import LogisticRegression

DB_URL = "postgresql://postgres:postgres@localhost:5432/data_quality_db"

SAMPLE_DATA = [
    {"id":1,"name":"Alice","value":10},
    {"id":2,"name":None,"value":20},
    {"id":3,"name":"Charlie","value":None},
    {"id":3,"name":"Charlie","value":30}  # duplicate id
]

def init_db():
    with psycopg.connect(DB_URL, autocommit=True) as conn:
        with conn.cursor() as cur:
            cur.execute("""
            CREATE TABLE IF NOT EXISTS dataset (
                id INT PRIMARY KEY,
                name TEXT,
                value INT
            );
            """)

def ingest_data(data):
    with psycopg.connect(DB_URL, autocommit=True) as conn:
        with conn.cursor() as cur:
            for row in data:
                try:
                    cur.execute("""
                    INSERT INTO dataset (id,name,value) VALUES (%s,%s,%s)
                    ON CONFLICT (id) DO NOTHING
                    """, (row["id"], row["name"], row["value"]))
                except:
                    pass
    print(f"Ingested {len(data)} rows.")

def detect_issues():
    with psycopg.connect(DB_URL) as conn:
        df = pd.read_sql("SELECT * FROM dataset", conn)
        issues = []
        # Missing values
        for col in ["name","value"]:
            missing = df[df[col].isnull()]
            for idx in missing.index:
                issues.append(f"Missing {col} at row id={df.loc[idx,'id']}")
        # Duplicates
        dup_ids = df[df.duplicated("id", keep=False)]["id"].unique()
        for d in dup_ids:
            issues.append(f"Duplicate id={d}")
        return issues

def suggest_repairs(issues):
    repairs = []
    for issue in issues:
        if "Missing name" in issue:
            repairs.append(issue.replace("Missing name", "Repair: UPDATE dataset SET name='Unknown' WHERE id=?"))
        elif "Missing value" in issue:
            repairs.append(issue.replace("Missing value", "Repair: UPDATE dataset SET value=0 WHERE id=?"))
        elif "Duplicate id" in issue:
            repairs.append(issue.replace("Duplicate id", "Repair: DELETE FROM dataset WHERE id=? AND ctid IN (SELECT ctid FROM dataset WHERE id=? LIMIT 1)"))
    return repairs

if __name__ == "__main__":
    init_db()
    ingest_data(SAMPLE_DATA)
    print("\nData Quality Issues Detected:")
    issues = detect_issues()
    for i in issues:
        print(f"* {i}")
    print("\nSuggested Repairs:")
    repairs = suggest_repairs(issues)
    for r in repairs:
        print(f"* {r}")
