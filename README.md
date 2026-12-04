# covid19-patient-analysis

# COVID-19 Patientendatenanalyse (Python & Jupyter Notebook)

Explorative Datenanalyse (EDA) und Bereinigung eines codierten COVID-19-Patientendatensatzes mit `pandas`, `numpy`, `matplotlib` und `seaborn`.

## Projektübersicht
- **Datenvorbereitung & Bereinigung:** Ersetzen von Platzhalterwerten (`97`, `98`, `99`, `'9999-99-99'`) durch `np.nan`, Bereinigung fehlender Werte in `SEX`, Typkonvertierung (`category`) und Erstellung der binären Zielvariable `DECEASED`.
- **Gruppierung & Aggregation:** Einteilung in Altersgruppen (`Age_Group`), Berechnung der Mortalitätsrate nach Geschlecht und Alter sowie Auszählung von `DIABETES` und `HIPERTENSION` bei bestätigten Fällen (`CLASIFFICATION_FINAL <= 3`).
- **Visualisierung:** Altersverteilung (`sns.histplot`) sowie Mortalitätsraten nach Altersgruppe und Geschlecht (`sns.barplot`).

## Setup & Ausführung
```bash
git clone <DEIN-GITHUB-REPO-URL>
cd covid19-patient-analysis
pip install -r requirements.txt
jupyter notebook notebooks/covid19_analysis.ipynb