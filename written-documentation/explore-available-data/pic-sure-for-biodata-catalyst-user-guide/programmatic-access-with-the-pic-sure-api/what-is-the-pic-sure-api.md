# What is the PIC-SURE API?

## About PIC-SURE API

Accessing and managing data across various types and formats can be challenging. The Patient-Centered Information Commons: Standardized Unification of Research Elements (PIC-SURE) is a tool designed to address this challenge by simplifying the exploration and use of diverse data.

PIC-SURE integrates different data types at the participant level, allowing researchers to define inclusion criteria across these diverse data types. This means researchers can combine phenotypic and genomic queries to filter and identify a specific group of participants.

The PIC-SURE Application Programming Interface (API) lets you do this with code instead of the point-and-click interface. Using Python, R, or any HTTP client, you can search for variables, apply inclusion criteria, and export data. Results are returned as a Python or R data frame, so you can move straight into analysis with the statistical packages you already use.

{% hint style="warning" %}
In June 2026, the PIC-SURE Python and R API was updated to enable expanded functionality, like advanced query building and faceted search.

The previous version of the Python and R API will no longer be supported. We recommend updating your code to use the new version to avoid issues.
{% endhint %}

<p align="center"><a href="https://github.com/hms-dbmi/Access-to-Data-using-PIC-SURE-API/" class="button primary">Access to Data using PIC-SURE API</a></p>

## Why use the API instead of the user interface?

The PIC-SURE user interface works well for exploring data and building a cohort once. The API is a better fit when you want to:

* **Make your work reproducible.** Your inclusion criteria live in code, so you or a collaborator can rerun the exact same query later and get a cohort built the same way.
* **Work at scale.** Search across many variables or studies, or build many cohorts, without repeating manual steps.
* **Go straight to analysis.** Pull data directly into a notebook or RStudio session instead of exporting and re-importing files.
* **Build pipelines and tools.** Developers can call PIC-SURE endpoints directly from their own applications.

## Where to find it

Keys, tokens, example code, and interactive endpoint documentation are all on the [**API** page of _BDC-PIC-SURE_](https://picsure.biodatacatalyst.nhlbi.nih.gov/api).

{% hint style="warning" %}
The **API** page was previously called **Prepare for Analysis**. If older instructions, notebooks, or tutorials send you to "Prepare for Analysis," use the **API** page instead.
{% endhint %}
