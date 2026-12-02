
# FIȘA PROIECTULUI

## 1. Titlul proiectului

Monitorizarea inteligentă și mentenanța predictivă a unui compresor industrial utilizând Machine Learning și Big Data.

## 2. Descrierea problemei

Proiectul urmărește dezvoltarea unui sistem de analiză și monitorizare a unui compresor industrial, utilizând date colectate de la senzori instalați pe unitatea de producere a aerului (Air Production Unit – APU) a unui tren de metrou.

Parametrii monitorizați includ presiunea, temperatura uleiului, curentul motorului și semnalele electrice asociate funcționării compresorului.

Prin analiza acestor date se urmărește identificarea tiparelor de funcționare, a relațiilor dintre parametrii monitorizați și a eventualelor comportamente neobișnuite.

De asemenea, vor fi dezvoltate modele de Machine Learning pentru estimarea valorilor viitoare ale unor parametri de funcționare.

## 3. Sursa datelor

- Nume: MetroPT-3 Dataset
- Sursă: UCI Machine Learning Repository
- Link: https://archive.ics.uci.edu/dataset/791/metropt+3+dataset
- Autori: Narjes Davari, Bruno Veloso, Rita Ribeiro și Joao Gama
- DOI: 10.24432/C5VW3R
- Licență: Creative Commons Attribution 4.0 International (CC BY 4.0)
- Număr de înregistrări: 1.516.948
- Număr de variabile: 15 variabile provenite de la senzori
- Perioada: februarie – august 2020

Datele provin de la senzori analogici și digitali instalați pe compresorul unui tren de metrou.

## 4. Structura setului de date

Fiecare rând reprezintă o înregistrare temporală a parametrilor măsurați de senzorii compresorului.

Setul de date conține următoarele variabile:

### 4.1. Variabile analogice

| Variabilă | Descriere | Unitate |
|---|---|---|
| TP2 | Presiunea la nivelul compresorului | bar |
| TP3 | Presiunea generată la panoul pneumatic | bar |
| H1 | Presiunea asociată filtrului separatorului ciclonic | bar |
| DV_pressure | Căderea de presiune la uscătoarele de aer | bar |
| Reservoirs | Presiunea din rezervoarele de aer | bar |
| Oil_temperature | Temperatura uleiului | °C |
| Motor_current | Curentul unei faze a motorului | A |

### 4.2. Variabile digitale

| Variabilă | Descriere |
|---|---|
| COMP | Semnalul electric al valvei de admisie a aerului |
| DV_eletric | Semnalul electric al valvei de evacuare |
| Towers | Semnalul de selectare a turnurilor de uscare |
| MPG | Semnalul de pornire a compresorului sub sarcină |
| LPS | Semnalul de detectare a presiunii scăzute |
| Pressure_switch | Semnalul asociat evacuării turnurilor de uscare |
| Oil_level | Semnalul de detectare a nivelului scăzut de ulei |
| Caudal_impulses | Impulsurile asociate debitului de aer |

Pe lângă variabilele senzorilor, fișierul conține și:
- index: identificatorul înregistrării;
- timestamp: data și ora măsurătorii.

## 5. Întrebările de cercetare

### Întrebarea 1
Cum evoluează presiunea TP2 în perioada monitorizată?

Metodă de analiză:
- Calcularea valorilor medii, minime și maxime ale presiunii.
- Gruparea valorilor în funcție de zi.

Reprezentare grafică:
- Grafic de tip Time Series.

### Întrebarea 2
Există o relație între curentul motorului și presiunea TP2?

Metodă de analiză:
- Calcularea coeficientului de corelație Pearson.
- Analizarea distribuției valorilor celor două variabile.

Reprezentare grafică:
- Scatter Plot și matrice de corelație.

### Întrebarea 3
Cum variază temperatura uleiului în funcție de starea de funcționare a compresorului?

Metodă de analiză:
- Compararea temperaturilor în diferite stări de funcționare.
- Calcularea mediilor și a valorilor extreme.

Reprezentare grafică:
- Box Plot și Bar Chart.

### Întrebarea 4
Cum evoluează presiunea TP2, TP3 și Reservoirs în raport cu timpul?

Metodă de analiză:
- Compararea evoluției celor trei variabile.
- Calcularea diferențelor dintre valorile măsurate.

Reprezentare grafică:
- Grafic Time Series cu mai multe serii.

### Întrebarea 5
În ce măsură poate fi estimată presiunea TP2 la următoarea înregistrare pe baza parametrilor actuali ai compresorului?

Metodă de analiză:
- Dezvoltarea și evaluarea modelelor de regresie.
- Compararea valorilor reale cu cele estimate.

Reprezentare grafică:
- Grafic Real vs. Predicted.

## 6. Obiectivul de Machine Learning

Problema va fi abordată ca o problemă de regresie.

Variabila țintă (target) va fi TP2_next, reprezentând valoarea presiunii TP2 din următoarea înregistrare temporală.

Variabilele de intrare vor include:
- TP2;
- TP3;
- H1;
- DV_pressure;
- Reservoirs;
- Oil_temperature;
- Motor_current;
- semnalele digitale relevante;
- caracteristici temporale derivate din timestamp.

Vor fi implementate și comparate următoarele modele:
1. Model naiv de referință.
2. Linear Regression.
3. Random Forest Regressor.

Performanța modelelor va fi evaluată prin:
- MAE (Mean Absolute Error);
- RMSE (Root Mean Squared Error);
- R² (Coefficient of Determination).

Datele vor fi împărțite cronologic în set de antrenare și set de testare, pentru a evita utilizarea informațiilor din viitor.

## 7. Generarea și utilizarea datelor Big Data

Pentru componenta Big Data va fi dezvoltat un generator de date sintetice, pornind de la distribuțiile și relațiile statistice observate în setul de date real.

Se urmărește generarea unui volum de minimum 1.000.000 de înregistrări.

Datele sintetice vor păstra structura generală și caracteristicile statistice ale datelor originale, fără a fi prezentate drept măsurători reale.

Acestea vor fi:
- Salvate în format Parquet.
- Analizate utilizând DuckDB.
- Comparate cu rezultatele obținute prin Pandas.
- Utilizate pentru demonstrarea procesării volumelor mari de date.

Pentru simularea transmiterii datelor în timp real va fi implementat un flux utilizând Apache Kafka.

## 8. Tehnologii utilizate

- Python – dezvoltarea aplicației și prelucrarea datelor.
- Pandas și NumPy – manipularea și analiza datelor.
- Jupyter Notebook – explorarea și experimentarea.
- Scikit-learn – dezvoltarea modelelor Machine Learning.
- PostgreSQL – stocarea datelor.
- SQL – interogarea bazei de date.
- Grafana – vizualizarea și monitorizarea rezultatelor.
- Docker – gestionarea serviciilor.
- Parquet – stocarea datelor sintetice.
- DuckDB – analiza volumelor mari de date.
- Apache Kafka – procesarea fluxurilor de date.
- Git și GitHub – gestionarea codului și colaborarea echipei.

## 9. Rezultatul final urmărit

Rezultatul proiectului va consta într-un sistem integrat de analiză și monitorizare a unui compresor industrial.

Sistemul va permite:
- Prelucrarea și curățarea datelor provenite de la senzori.
- Analizarea statistică a parametrilor de funcționare.
- Stocarea și interogarea datelor prin PostgreSQL.
- Estimarea valorilor viitoare prin modele de Machine Learning.
- Compararea performanțelor modelelor.
- Vizualizarea rezultatelor prin dashboard-uri Grafana.
- Procesarea unui volum mare de date prin DuckDB.
- Simularea transmiterii și procesării datelor în timp real prin Kafka.
