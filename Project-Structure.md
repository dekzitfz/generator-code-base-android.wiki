In this boilerplate project, you'll find some directory in `app/src/main/java/<YOUR_PACKAGE_NAME>`:

### base

Contains classes that used for abstraction used to provide a common interface and implementation for its subclasses. Which is for our case will be used to be implemented on our activities, fragments, and viewmodels.

### data

Contains classes that responsible for accessing app data. DataManager class will have important role to give & manage access to local database, shared preferences, and API endpoint.

### di

Contains classes that responsible to manage Dependency Injection using Dagger 2.

### feature

This directory will be the place that mostly we working on. It is should be contains sub directory that represents specific app feature such as authentication, home page, detail product, etc. 

### model

As the name suggest, all Model or Data classes should be stored here. Usually the data we get from the API.

### network

Contains our implementations of the API endpoints defined by the service interface.

### util

Contains helper class that we can used to make life simpler.