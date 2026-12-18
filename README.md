# SAP Fiori Rekrutterings-app med AI-assistent

Dette projekt er udviklet som afslutning på SAP-specialiseringen hos **Specialisterne Academy** (25. november 2026). Løsningen demonstrerer, hvordan **SAP S/4HANA (ABAP Cloud)**, **SAP Fiori Elements** og **lokale sprogmodeller (LLM)** kan kombineres til at automatisere og kvalitetssikre screening af kandidater i en rekrutteringsproces.

[![Demo af SAP Fiori-appen](https://github.com/user-attachments/assets/210ee6c7-d4d3-4d8f-972b-d1a7777d39dd)](https://1drv.ms/v/c/dff00683a4bc7cb9/IQAG580iFxMfQZm_L_asCF16AWqSu3eH5AxWxwhTcO8HKc4?e=mkXwJy)

🎥 **[Se demo-video af SAP Fiori-appen her](https://1drv.ms/v/c/dff00683a4bc7cb9/IQAG580iFxMfQZm_L_asCF16AWqSu3eH5AxWxwhTcO8HKc4?e=mkXwJy)**

---

## Om SAP

* SAP er et stort ERP-system med gennemprøvede, internationale standardskabeloner. 
* Virksomheder kan købe licenser til de moduler, der passer til deres behov.

<img width="908" height="669" alt="SAP moduler oversigt" src="https://github.com/user-attachments/assets/900dec50-09cc-47de-a8d8-09ff86b311f6" />

---

## 📋 Projektoversigt

Projektet består af tre hovedkomponenter:
1. **Databasemodel i ABAP:** Oprettelse af en transparent databasetabel (`ZSPAC112_ATS`) til lagring af kandidatdata, jobkrav, match-scores og AI-genereret feedback.
2. **Automatiseret Data-indlæsning (ETL):** En ABAP-klasse (`ZSPAC112_CL_LOAD_ATS`), der via HTTP GET henter store CSV-datasæt direkte fra GitHub, parser dem og indlæser dem i SAP Cloud – uden behov for manuel copy-paste.
3. **AI-baseret CV-job match & Fiori UI:** Beregning af match-scores og generering af kvalificeret tekst-feedback ved hjælp af en lokal sprogmodel (**Gemma 3 12B**), præsenteret i en brugervenlig **SAP Fiori Elements**-applikation.

---

## 🏗️ Arkitektur & Tekniske Komponenter

Alle ABAP-artefakter (databasetabeller, CDS-views, Behavior Definitions, Service Bindings og ABAP-klasser) er synkroniseret via **abapGit** og findes i mappen [`src/`](https://github.com/nielsthaumann/SAP/tree/main/src).

### 1. Databasetabel (`ZSPAC112_ATS`)
Tabellen er defineret i ABAP Dictionary og rummer både stamdata for ansøgere/jobopslag samt beregnede nøgletal:
* **Nøglefelter:** `client`, `resume_id`
* **Kandidat- & Jobdata:** `resume_text`, `resume_skills`, `experience_years`, `education_level`, `projects`, `certifications`, `job_role`, `required_skills`, `job_experience_required`, `job_description`
* **Scores & AI-analyse:** `skill_match_score`, `experience_match`, `education_match`, `final_score`, `shortlisted`, `similarity_score`, `ai_score`, `ai_feedback`
* **Metadata:** `created_by`, `created_at`, `last_changed_by`, `last_changed_at`

👉 *Se koden i [zspac112_ats.tabl.xml](https://github.com/nielsthaumann/SAP/blob/main/src/zspac112_ats/zspac112_ats.tabl.xml).*

### 2. Automatiseret Data-loader (`ZSPAC112_CL_LOAD_ATS`)
I SAP BTP ABAP Environment (Trial) indlæses testdata normalt manuelt. For at håndtere større datamængder effektivt er klassen `ZSPAC112_CL_LOAD_ATS` (med interfacet `if_oo_adt_classrun`) udviklet til at:
1. Oprette en HTTP-klient (`cl_web_http_client_manager`) mod rådata-URL'en.
2. Validere HTTP-statuskode (`200 OK`) og parse CSV-strengen til rækker og kolonner.
3. Konvertere datatyper (`CONV #(...)`) og indsætte posterne i `ZSPAC112_ATS`.

👉 *Se ABAP-klassen i [zspac112_cl_load_ats.clas.abap](https://github.com/nielsthaumann/SAP/blob/main/src/zspac112_cl_load_ats.clas.abap).*

### 3. AI-evaluering & Benchmarking
Til evaluering af CV'er op imod jobbeskrivelser er der anvendt **Gemma 3 12B** (lokalt afviklet LLM med ca. 8,5 mia. parametre i Multi-Layer Perceptron-lagene). 
* **Proces:** Modellen vurderer kandidatens profil op imod stillingskravene, genererer en numerisk `ai_score` samt en konkret begrundelse (`ai_feedback`) på dansk.
* **Ydeevne:** En lokal evaluering tager ca. 45 sekunder pr. CV-job match på en standard laptop.
* **Validering:** Statistisk validering (logistisk regression) viser, at AI'ens match-score forklarer **87 % af variationen** i rekrutteringskonsulenters faktiske shortlisting af backend-udviklere.
* **Teknisk baggrund:** AI bygger på perceptronen (opfundet i 1958 til tegnklassificering). Gemma 3 12B består af 72 % Multi-Layer Perceptroner med ca. 8,5 mia. parametre, der er trænet i at klassificere betydninger.

<img width="650" height="346" alt="Perceptron og MLP arkitektur" src="https://github.com/user-attachments/assets/fa0e5f17-d6cd-4132-be09-557ba444edda" />

### Logistisk Regression: AI Match Score vs. Human Shortlisting

<img width="650" height="450" alt="benchmark_logistic_Backend_Developer_100_cases" src="https://github.com/user-attachments/assets/6a93e53c-aa2f-4668-b214-dd663d4d7139" />

*Figur 1: Sandsynligheden for, at en kandidat bliver shortlisted af en rekrutteringskonsulent (Y-aksen), som funktion af AI'ens match-score (X-aksen) for 100 Backend Developer-cases.*

---

## 📂 Datasæt og Benchmark-filer i Repository

Udover ABAP-koden indeholder dette repository de rå data og testresultater fra projektet:

* **[`ats_resume_dataset_elite_v3.csv`](https://github.com/nielsthaumann/SAP/blob/main/ats_resume_dataset_elite_v3.csv)** – Primært datasæt med CV'er, jobbeskrivelser og match-scores, som indlæses i SAP via ABAP (baseret på [Kaggle ATS Resume Dataset](https://www.kaggle.com/datasets/amaymishra11/resume-screening-dataset-ats-and-nlp-ready)).
* **Benchmark-resultater (100 cases pr. jobrolle):**
  * [`benchmark_resultater_Backend_Developer_100_cases.csv`](https://github.com/nielsthaumann/SAP/blob/main/benchmark_resultater_Backend_Developer_100_cases.csv)
  * [`benchmark_resultater_Data_Analyst_100_cases.csv`](https://github.com)
  * [`benchmark_resultater_Data_Scientist_100_cases.csv`](https://github.com/nielsthaumann/SAP/blob/main/benchmark_resultater_Data_Scientist_100_cases.csv)
  * [`benchmark_resultater_Frontend_Developer_100_cases.csv`](https://github.com/nielsthaumann/SAP/blob/main/benchmark_resultater_Frontend_Developer_100_cases.csv)
  * [`benchmark_resultater_ML_Engineer_100_cases.csv`](https://github.com/nielsthaumann/SAP/blob/main/benchmark_resultater_ML_Engineer_100_cases.csv)  
  * [`benchmark_resultater_Software_Engineer_100_cases.csv`](https://github.com/nielsthaumann/SAP/blob/main/benchmark_resultater_Software_Engineer_100_cases.csv)

---

## 🛠️ Teknologier anvendt
* **SAP:** SAP S/4HANA / BTP ABAP Environment, ABAP Cloud, SAP Fiori Elements, Eclipse (ADT), abapGit
* **AI & Data:** Gemma 3 12B (lokal LLM), Python, CSV/ETL, Logistisk Regression

---

## 👤 Forfatter
**Niels Trusbak Haumann**  
[LinkedIn](https://www.linkedin.com/in/nielsthaumann/) | [GitHub](https://github.com/nielsthaumann)
