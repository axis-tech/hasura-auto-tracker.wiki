# Release Notes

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
