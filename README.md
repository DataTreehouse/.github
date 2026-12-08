<p align="left">
  <img src="./fastrdf-logo.svg" alt="fastrdf logo" height="56">
</p>

# Data Treehouse

**Your data platform knows where the data is. We add what it means.**

Data Treehouse is a Norwegian company that builds fast knowledge graph software on open standards. We started from PhD research on knowledge graph systems and now work with energy grid operators, rail and transport, and the public sector to turn the data they already have into models they can query, validate and reason over.

We don't ask you to replace your databases. We build a semantic layer on top of them, using RDF, SPARQL, SHACL and OWL, so your data and your model stay portable and under your control.

---

## fastrdf

**[fastrdf](https://github.com/DataTreehouse/fastrdf)** is a knowledge graph engine for Python, written in Rust on Polars and Apache Arrow. It builds, queries, reasons over and validates RDF graphs straight from DataFrames, with no server or triple store to set up.

```bash
pip install fastrdf
```

| | What it does |
| --- | --- |
| **Map** | Turn DataFrames into RDF with OTTR templates. JSON, XML and relational data through Façade-X, R2RML and RML. |
| **Query** | SPARQL SELECT returns a Polars DataFrame. CONSTRUCT and SPARQL Update change the graph. |
| **Validate** | SHACL validation, with reports returned as DataFrames. |
| **Reason** | Datalog rules, RDFS and OWL profiles, and recursive SPARQL CONSTRUCT. |
| **Connect** | Federated queries over time-series and data platforms: DuckDB, Snowflake, BigQuery, Databricks, Microsoft Fabric, InfluxDB, OPC UA, OSIsoft PI and Cognite Data Fusion. |
| **Ship** | In memory, hybrid or on disk. Reads and writes S3, Google Cloud and Azure storage, and Turtle, TriG, N-Triples, N-Quads, RDF/XML, JSON-LD, HDT, Jelly and CIM/XML. |

**Measured, and peer reviewed**

- **9–22× faster SHACL validation** than Jena, RDF4J and TopBraid on the ERA SHACL benchmark (*IEEE Access*).
- **10–85× faster federated time-series queries** than Ontop (*Expert Systems with Applications*, Elsevier).

📖 [Documentation](https://datatreehouse.github.io/fastrdf/) · [Usage guide](https://datatreehouse.github.io/fastrdf/usage.html) · [API reference](https://datatreehouse.github.io/fastrdf/api/fastrdf/index.html) · [Migrating from maplib](https://datatreehouse.github.io/fastrdf/migration.html) · [PyPI](https://pypi.org/project/fastrdf)

> **Coming from maplib?** fastrdf builds on the research behind maplib. The [migration guide](https://datatreehouse.github.io/fastrdf/migration.html) shows what changed.

**Using Claude Code?** fastrdf ships with a skill:

```text
/plugin marketplace add DataTreehouse/fastrdf
/plugin install fastrdf@fastrdf
```

## fastrdf Studio

**[fastrdf Studio](https://www.data-treehouse.com/studio.html)** is a workspace for building and maintaining a knowledge model as a team, from the questions the model must answer to the data mapped into it:

- **Competency questions** in several languages, linked to the ontology, with draft SPARQL generated from them
- **Taxonomies** (SKOS) and **ontologies** (OWL), editable as forms, graphs or Turtle
- **SHACL validation** with reports by severity, shape and constraint
- **Rules** in Datalog, SHACL or SPARQL, with derived facts traced back to their rules
- **A SPARQL library** you can share as REST endpoints, plus GeoSPARQL maps
- **Data mapping** from tables to the ontology, and collaboration through a data catalogue, change log, comments and links to Jira or GitHub issues

fastrdf Studio is available on request: [request a demo](https://www.data-treehouse.com/index.html#demo).

## What people use it for

- **Data integration:** one knowledge graph across many databases, files and operational systems, rebuilt when the sources change.
- **Standards and compliance:** data modelled to DCAT, SKOS, CPSV, ERA or IEC CIM and checked with SHACL before it is published or submitted.
- **Validation in the pipeline:** full SHACL validation fast enough to run on every change.
- **Reasoning:** implied facts derived from rules, so topology and impact questions become simple queries.
- **Digital sovereignty:** runs as a Python library on your own or air-gapped machines.

We work in **energy grids** (keeping a CIM grid model current), **rail and transport** (validating signalling, track and asset data against ERA shapes) and the **public sector** (catalogues, vocabularies and service descriptions). See [use cases](https://www.data-treehouse.com/use-cases.html).

## Licence

fastrdf is source-available under the [Business Source License 1.1](https://github.com/DataTreehouse/fastrdf/blob/main/LICENSE). It is free for evaluation, development, testing, research, personal non-commercial use and accredited educational institutions. Other production use, including by companies and public bodies, needs a commercial licence from Data Treehouse AS. [Get in touch](mailto:info@data-treehouse.com) about licensing.

## Research

Our work is published in *IEEE Access* and *Expert Systems with Applications*, with funding from the Research Council of Norway. We collaborate with OsloMet, the University of Oslo, the University of South-Eastern Norway and Western Norway University of Applied Sciences (HVL).

---

🌐 [data-treehouse.com](https://www.data-treehouse.com) · ✉️ [info@data-treehouse.com](mailto:info@data-treehouse.com) · 💼 [LinkedIn](https://www.linkedin.com/company/data-treehouse/)

Data Treehouse AS · Borre, Norway
