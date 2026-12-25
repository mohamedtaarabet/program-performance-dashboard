# Program performance dashboard

One results-monitoring system for the program, from the entry form to interactive Excel and Power BI dashboards. It covers three projects: INECO (economic inclusion), QUALTRAV (quality of work) and REZSOINE (reconstruction of the disaster-affected area).

- **Program:** Moroccan-Belgian bilateral cooperation program 2024–2029, Enabel, Morocco
- **My role:** Project Lead for the whole process, from design to dashboards
- **Tools and methods:** Power BI · Excel · Microsoft Forms · SharePoint · Power Automate · Theory of change · Data modeling · Impact, outcome and output indicators · Results monitoring · Design thinking
- **Author:** [Mohamed Taarabet](https://mohamedtaarabet.github.io/)

![Adapted view of the dashboard. Figures are blurred and chart sizes are illustrative.](images/activities-dashboard.webp)

*Adapted view of the dashboard. Figures are blurred and chart sizes are illustrative.*

## Context

The Moroccan-Belgian bilateral cooperation program 2024–2029, implemented by Enabel, includes three projects covered by this system: INECO (economic inclusion), QUALTRAV (quality of work) and REZSOINE (reconstruction of the disaster-affected area). Activities are delivered directly, through grants or through agreements with partners, so the data had to be comparable across all channels.

## Who uses it

Project teams, to record and follow their activities. Program managers, to report and decide. Evaluators, who draw on the same data for the final and impact evaluations.

## What I did

I was Project Lead for the whole process. I supported monitoring, evaluation and learning for the program from 2024 to 2026. I ran design sessions with stakeholders, designed the data model and the forms, structured the databases, built the Excel and Power BI dashboards and presented the results to the teams.

## Result

One system covers the activities of all three projects. Teams can follow indicators and break them down by partner, area, sector or gender. In Power BI, they also see where sites are located and how they are spread across provinces.

## How it was built

| Stage | How it works |
|---|---|
| Data sources | Activities, results and learning topics of the three projects, across every delivery channel: direct delivery, grants and agreements with partners. |
| Collection | Microsoft Forms, with the same fields for every activity. Quantitative and qualitative data are both covered. |
| Preparation | The shared fields keep the data uniform and structured, so projects and channels can be compared. |
| Data model | Two streams, each with its own Excel database on SharePoint: one for activities, indicators and results, the other for learning topics. |
| Dashboards | Interactive Excel dashboards read the databases, with filters by year, project, partner, area, sector and gender. A Power BI report covers the reconstruction work, with a map of the sites. |
| Automation | Power Automate runs the chain, from the Microsoft Forms answers to the Excel databases on SharePoint and to both the Excel dashboards and the Power BI report. |

```mermaid
flowchart LR
  A["Three projects<br/>INECO, QUALTRAV, REZSOINE"] --> B["Microsoft Forms<br/>activities and results"]
  A --> C["Microsoft Forms<br/>learning topics"]
  B -->|"Power Automate"| D[("Excel on SharePoint<br/>activities, indicators, results")]
  C -->|"Power Automate"| E[("Excel on SharePoint<br/>learning topics")]
  D -->|"Power Automate"| F["Interactive Excel dashboards"]
  E -->|"Power Automate"| F
  F --> H["Reporting, learning<br/>and evaluations"]
  D -->|"Power Automate"| G["Power BI report<br/>reconstruction, with site map"]
  G --> H
```

## How the system works

### 1. Design with the users

Design thinking sessions brought stakeholders together to agree on needs before building anything.

### 2. Model the data flow

The model has two streams. One tracks activities and results, the other tracks learning, meaning lessons to document and action research. It combines quantitative and qualitative data.

![Data flow, from collection to storage, visualization and sharing](images/data-flow.webp)

*Data flow, from collection to storage, visualization and sharing*

### 3. Standardize collection

Each activity is recorded in Microsoft Forms with the same fields, such as title, start and end dates, person in charge and project, as soon as it is completed.

![Unified entry form: easy to fill in, standardized, responsive and time-saving](images/entry-form-overview.webp)

*Unified entry form: easy to fill in, standardized, responsive and time-saving*

![Entry form for results and activities](images/entry-form.webp)

*Entry form for results and activities*

### 4. Structure the databases

Answers feed two Excel databases, one for activities, indicators and results, the other for learning topics.

### 5. Build the dashboards

Interactive dashboards read the databases. They follow program activities, indicators, results and learning topics, over time, by project and by delivery channel, with filters by year, partner, area, sector and gender.

See the image at the top of this page.

### 6. Map the results in Power BI

A Power BI report follows one part of the program, the reconstruction of basic services in the area hit by the earthquake, over 2024 to 2026. Its pages cover context, objectives, targets, results and location, with sites in five provinces shown on a map.

![Location page of the Power BI report. Figures are blurred on purpose.](images/power-bi-location-page.webp)

*Location page of the Power BI report. Figures are blurred on purpose.*

### 7. Share and use the results

Results are presented to the teams, and the data feeds reporting, learning and evaluations.

## About the data

This repository is a case study. It has no source code or data files. The program data belongs to the program and is not shared here. The activities dashboard is an adapted view: figures are blurred and chart sizes are illustrative. Figures on the Power BI page are blurred too.

Most screens shown here are in French.

## Résumé en français

**Tableau de bord de performance du programme**

Un dispositif unique de suivi des résultats du programme, du formulaire de saisie aux tableaux de bord interactifs Excel et Power BI. Il couvre trois projets : INECO (inclusion économique), QUALTRAV (qualité du travail) et REZSOINE (reconstruction de la zone sinistrée).

**Qui l’utilise :** Les équipes de projet, pour enregistrer et suivre leurs activités. Les responsables du programme, pour rendre compte et décider. Les évaluateurs, qui s’appuient sur les mêmes données pour les évaluations finales et d’impact.

**Ce que j’ai fait :** J’étais chef de projet (Project Lead) pour tout le processus. J’ai appuyé le suivi, l’évaluation et l’apprentissage du programme de 2024 à 2026. J’ai animé des ateliers de conception avec les parties prenantes, conçu le modèle de données et les formulaires, structuré les bases de données, construit les tableaux de bord Excel et Power BI et présenté les résultats aux équipes.

**Résultat :** Un seul dispositif couvre les activités des trois projets. Les équipes suivent les indicateurs et les détaillent par partenaire, zone, secteur ou genre. Dans Power BI, elles voient aussi où se trouvent les sites et comment ils se répartissent entre les provinces.

**Comment il a été construit :** Les activités des trois projets sont saisies dans Microsoft Forms, rangées dans deux bases Excel sur SharePoint, puis lues par des tableaux de bord Excel interactifs. Un rapport Power BI couvre la reconstruction, avec une carte des sites. Power Automate automatise toute la chaîne, pour les tableaux de bord Excel comme pour le rapport Power BI.

---

More projects: [portfolio](https://mohamedtaarabet.github.io/#projects) · [GitHub profile](https://github.com/mohamedtaarabet)
