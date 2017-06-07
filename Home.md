**OpenDataHub@UDL**

**Project Outline**: Finding good datasets on-line is hard. The aim of this project is to automate data provision, auditing and meta-data generation of datasets from well known on-line sources to an open-access central data-hub. Such Hadoop and CKAN-based data-hub can be a central place for data-experts, and can be used for data-landscape discovery.

Sub Projects:
* **[Landscape4Data](https://github.com/mgalas/Landscape4Data)** - finding useful datasets on-line can be tricky, therefore, we want to have a common place with a list of open-access as well as licensed datasets divided by categories.

* **[ETL4Data](https://github.com/mgalas/ETL4Data)** - building ETLs is quite repetitive and data source specific, therefore, we want to provide an off-the-shelf set of ETLs for as many of the data sources listed in **Landscape4Data** as possible. This will give the user an ability to automate data harvesting and existing data updates

* **[Scheme4Data](https://github.com/mgalas/Scheme4Data)** - to perform data audit or generate meta-data on the datasets imported with **ETL4Data** we want to create a standard data scheme capable of supporting all data types listed in **Landscape4Data**.

* **[Audit4Data](https://github.com/mgalas/Audit4Data)** - datasets tend to be patchy, therefore, we want to provide a policy-driven data-audit mechanism capable of identifying standard issues (e.g. outliers, missing datapoints), fixing the identified issues (based on a pre-defined policy) and reporting the state of data to users.

* **[Meta4Data](https://github.com/mgalas/Meta4Data)** - while working with data it often happens that one requires general information about the dataset (e.g. size, distribution of datapoints, source, licence information, list of key features etc). The goal of this project is to enrich raw meta-data with all such extra information.

* **OpenDataHub@UDL** - we want to put to work all the above developed functionalities to provide users with an open-access data-hub that will utilize Hadoop and CKAN.