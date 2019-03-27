# Release Notes

## 2.1

In this release we have provided an example of using the custom relationship names and suggest using the two example functions provided in run_hat.js (refer example code). The functions attempt to create a succinct name for each array or object relationship. The methodology used is straight-forward and referring to the code will be easier than a verbous explanation here.

We have implemented the Hasura admin secret to use secure connections during the auto-configuration process.

This release also introduces a check to ensure the target schema exists, which is useful in the continuous integration process to ensure database setup has been completed.

## 2.0.1

Users requested the ability to create standard views which can be tracked, i.e. the need for JSON values to be exposed in the view is not always a requirement. The columns node has been made optional to facilitate this use case.

The relationships node in a view specification is also optional, as not all views with have relationships to other database entities.

## 2.0.0

Major internal reworking of the configuration workflow to enable the CLI to execute tasks in isolation of each other, e.g. untrack tables as a separate operation from tracking tables, views and relationships.

Dropped internal use of async methods.

## 1.6.5

Key achievements:

## New configuration sections to enable bulk SQL script execution
This feature may prove useful to:

* Create functions required by the additional views built from the `scripts` section
* Generate test data
* Automate database tasks after a build has occurred

The new `scripts` section comprises a `beforeViews` and `afterViews` section as indicated below...

````
{
    "hasuraEndpoint": "http://localhost:4010/v1/query",
    "targetSchema": "hasura_test",
    "primaryKeySuffix": "Id",
    "logOutput": true,
    "scripts": {
        // An array of filenames - SQL scripts to be executed in the specified sequence
        // These scripts will be executed before additional views are created
        "beforeViews": [
            {
                "source": "./example/beforeViews.sql"
            }
        ],

        // An array of filenames - SQL scripts to be executed in the specified sequence
        // These scripts will be executed after additional views are created
        "afterViews": [
            {
                "source": "./example/afterViews.sql"
            }
        ]
    },
    "views"...
}
````

## 1.6.3

Key achievements:

* Stabilise the code for automatic table and view tracking
* Support automatic and custom naming of relationships
* Enable creation of custom views and automatic creation of relationships between custom views and other database entities
* Add a CLI
