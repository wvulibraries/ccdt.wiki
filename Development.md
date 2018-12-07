Want to develop on top of the CSS project? You are at the right place.

## Database Relations

## Extending Views

## Controller Methods

## Testing With PHPUnit
To run your tests use the following command from the project-css folder

    vendor/bin/phpunit

Also if you want the results saved as html page run

    vendor/bin/phpunit --coverage-html=coveragetest

## Feature Requests & Ideas
Here are some thoughts on additional features that we would like to see in future releases.
1. Analytics (As described in the presentation, Ability to see where correspondence are coming from in a more visual way)
1. Table Modification (Ability to modify a tables field names after import through a web interface)
1. Elastic Search Integration (Optional ability to use elastic search instead of the current mysql full text search)
1. Ability to modify the search index on an existing table.
1. Integrate auto detection of field types in the flat file import.
1. Allow users to choose between between basic import and advanced import which will allow users to have more control of field types.
1. Additional options on the Schema page that will allow selecting which fields to include in the search index.
1. Allow users to rebuild the search index if they want to change which fields are included.
