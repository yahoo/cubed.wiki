# What is Cubed?
Cubed is a self-serve data mart and funnel analysis pipeline management platform.

# Motivation
Most large Internet companies have one or more huge data warehouses that store users’ online activities and use them for applications such as clickstream analysis and ad targeting. However, it’s very difficult to directly derive insights from such wide and sparse datasets given their sizes. For many of the analytics tasks, we only need a certain slice of data. For example, for tasks like calculating e-commerce customer conversions, data analysts may only need a small subset of data related to commerce.

[Data marts](https://en.wikipedia.org/wiki/Data_mart) can come to the rescue, but they are difficult to build. To build a data mart end-to-end, the team needs to take care of many error-prone tasks such as data ingestion, data modeling, distributed big data systems onboarding, storage choices and optimization, data pipeline CI/CD, and this list goes on.

So we'd like to build a platform that hides the complexity of data mart infrastructures under the hood, and present to users a neat UI so that they can focus on defining their business needs. The platform can parse users' data mart definition and automatically deploy the corresponding data pipeline.

# Features
Cubed has the following core features:

* Connects a set of tech stacks that are essential for building ETL data pipelines, and establishes a pattern to create data marts end-to-end. Once the Cubed service and its associated clusters are set up, the stack can be reused to create other pipelines conveniently.
* Allows data analysts to create data marts on demand. They are not required to write any code or configurations. They can experiment with the data, define data marts on the UI, and deploy the pipeline in one click.
* Business Intelligence (BI) tool agnostic. Analysts can easily plug in any of their favorite BI tools that support Druid (such as [Turnilo](https://github.com/allegro/turnilo), [Superset](https://superset.apache.org/), [Yavin](https://github.com/yavin-dev/framework), [Looker](https://looker.com/), or [Tableau](https://www.tableau.com/)) for visualizations and reporting.
* Allows analysts to create data marts specifically designed for funnel conversion analysis.

Aside from the core features above, Cubed also:

* Makes it easy to onboard multiple schemas.
* Employs [Apache DataSketches](https://datasketches.apache.org/) - a software library of stochastic streaming algorithms -  which can produce results orders of magnitude faster and with mathematically proven error bounds.
* Employs [hive-funnel-udf](https://github.com/yahoo/hive-funnel-udf), enabling funnel analysis to be performed easily and efficiently on Hive tables.
* Allows analysts to run ad-hoc queries to test their data marts against streaming data via [Bullet](https://bullet-db.github.io/) - a real-time query engine for very large data streams, or test their funnel marts against batch data via Hive, before deploying a pipeline.
