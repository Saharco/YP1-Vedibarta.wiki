## Introduction
The app's database is Firebase Firestore. Except for when the database is used in production, we also need a non-live version in order to both perform automated integration tests and to manually play around with the app while the app is still being developed. That's why we implemented a very simple mechanism that split the database into multiple versions. Each version could be one of the following 3 version-types:
* [Development](https://github.com/Saharco/YP1-Vedibarta/wiki/Database-Versioning#development)
* [Production](https://github.com/Saharco/YP1-Vedibarta/wiki/Database-Versioning#production)
* [Test](https://github.com/Saharco/YP1-Vedibarta/wiki/Database-Versioning#test)

Every version-type is represented as a collection and resides in the root path of the database. All of these collections contains multiple documents, each representing a specific database version.  

## Retrieval of the Current Version
Using the object _DatabaseVersioning_, one can retrieve the current version of the app (may it be a production version or a development version) using the value _currentVersion_. In order to change the current version this value needs to be updated appropriately.  
In order to retrieve a fresh version for testing purposes, one can use the _getTestVersion_ method and supply to it the test's name.

### Development
A development version is a non-live version that's intended to be long lasting. That means that it may be changes only when necessary (a new major feature is added that needs different data structures than the existing ones). While the app is still in development, the current version should be of type _development_.

### Production
This is the production version of the database. It is live and hence, should be kept untouched while the app is still in development. Once the app leaves development, new production shouldn't be created. The only reason to have multiple production version is for early-access purposes, where real users can use the app but there's still no guarantee that their data will be kept forever. **Changing the production version should be done with great care.**  

### Test
Test version of the database are short living. They are used for a single run of the app, when an integration test revolving a real database is ran.