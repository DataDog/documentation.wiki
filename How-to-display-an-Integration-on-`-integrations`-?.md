Most of the Datadog integrations are automatically pulled from:

* [Integrations-core](https://github.com/DataDog/integrations-core)
* [Integrations-extras](https://github.com/DataDog/integrations-extras)
* Datadog internal repo

For each integration, we use the following files to generate the documentation page:

* Readme.md
* metadata.csv

The `Readme.md` is used to generate the main content, `metadata.csv` is used to generate the metrics table in the **Data Collected** section.

In order to display an integration in `/integrations` you need to : 

1. Push your integrations in one of the source repositories: integrations-core or integrations-extras [by following the new integrations creation rules](https://docs.datadoghq.com/developers/integrations/integration_sdk/).

2. Add you integrations logo in `documentation` repository in the `/src/images/integrations_logos`
 
 