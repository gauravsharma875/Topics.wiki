# Design

### Block Diagram
![](https://github.com/ConnectedHomes/bg-mod-openapi/blob/master/docs/Architecture.png)

### Sequence Diagram
![](https://github.com/ConnectedHomes/bg-mod-openapi/blob/master/docs/Microservices%20Open%20API%203%20Documentation.png)

# Code 

## Repos
1. https://github.com/ConnectedHomes/bg-mod-openapi

    This has common code related to Open API 3 documentation e.g. Converters for converting Java object to Json API object

2. https://github.com/ConnectedHomes/bg-mod-models

    This has models which need to be annotated so that they can be part of Open API 3 spec

3. https://github.com/ConnectedHomes/bg-mod-build

    This has gradle plugin `bg-openapi3` which will add a task `generateDoc` to generate the open api documentation
    
5. https://github.com/ConnectedHomes/bg-support-api-service

     This is API service which will have an api to generate the API doc and publish a static webapp to S3

6. https://github.com/ConnectedHomes/bg-support-api-joiner

     This is a node service which joins multiple API docs together and is used by API Service

### Github cards
[EPIC](https://github.com/ConnectedHomes/bg-rest-api/issues/418)

[Generate docs from annotations](https://github.com/ConnectedHomes/bg-rest-api/issues/1233)


### PRs to generate doc (**DO NOT MERGE**)
These prs are part of design poc.

These can be merged when the development is complete

### [mod-openapi](https://github.com/ConnectedHomes/bg-mod-openapi/pull/9)
### [mod-models](https://github.com/ConnectedHomes/bg-mod-models/pull/502)
### [mod-build](https://github.com/ConnectedHomes/bg-mod-build/pull/41)
### [core-meters](https://github.com/ConnectedHomes/bg-core-meters/pull/349)

### S3 bucket
Base path `web-application-store/api-docs/bg-open-api`

Folder structure
```
├── docs
│   ├── bg-openapi3-2018-12-14T10:39:29.184Z.yaml
│   ├── bg-openapi3-2018-12-14T10:40:36.072Z.yaml
│   ├── bg-openapi3-2018-12-14T14:58:05.472Z.yaml
│   ├── bg-openapi3-2018-12-14T16:16:43.135Z.yaml
│   ├── bg-openapi3-2018-12-18T16:27:44.929Z.yaml
│   └── bg-openapi3-2018-12-18T16:33:23.508Z.yaml
└── renderers
    └── redoc
        ├── bg-logo-mobile.svg
        ├── index.html
        ├── redoc.standalone.2.0.0-alpha.17.js
        ├── redoc.standalone-2.0.0-alpha.41.js
        └── test-redoc.standalone-2.0.0-alpha.23.js
```

### API docs url
https://api-docs.bgdigital.xyz/bg-open-api/renderers/redoc/index.html


## How to migrate from API Blueprint to Open API 3
1. Add gradle plugins repository to `repositories` section in the `buildcript` block
          `maven { url "https://plugins.gradle.org/m2/" }`. 
(Ignore if already present)

2. Apply gradle buildscript dependency

          `classpath "io.swagger.core.v3:swagger-gradle-plugin:2.0.7"`

(
          NOTE This is not needed if you're using [Common build script](https://github.com/ConnectedHomes/bg-rest-api/wiki/Common-build-script-and-bg-microservice-gradle-plugin). 

          Use `commonBuildScriptFileName=microservice-build-script_2.gradle` in `gradle.properties`
)

3. Apply `bg-openapi3` gradle plugin from [mod-build](https://github.com/ConnectedHomes/bg-mod-build)
([mod-build](https://github.com/ConnectedHomes/bg-mod-build) should be already on the classpath dependency)

4. Annotate models and resources using [Swagger Annotations](https://github.com/swagger-api/swagger-core/wiki/Swagger-2.X---Annotations). Please refer [Meters PR](https://github.com/ConnectedHomes/bg-core-meters/pull/349) and [Models PR](https://github.com/ConnectedHomes/bg-mod-models/pull/502). If you think there is a code which can be used across multiple micro-services, you can add it here [bg-mod-openapi](https://github.com/ConnectedHomes/bg-mod-openapi) <br>
[Home Service Sales Changes](https://github.com/ConnectedHomes/bg-core-home-servicessales/pull/621)

5. Run `./gradlew clean generateApiDoc` to auto-generate API documentation at `docs/<project-name>.openapi3.yaml`. API documentation is NOT supposed to be edited manually.

Sometimes if there are compile warnings, `generateApiDoc` task is not executed.
In that case, try excluding compileJava task first `./gradlew clean generateApiDoc -x compileJava`.
(This will not generate entire document.)
Then run the `./gradlew clean generateApiDoc` task as usual 


6. Run `./gradle clean build` which by default runs gradle task `verifyApiDoc`. This task first generates
API document in build folder and compares it with already generated one and fails the build if these don't match.

7. Put any other old API docs in `archive` folder

## External Documentation
[Open API 3 specification](https://github.com/OAI/OpenAPI-Specification)

[Swagger annotations](https://github.com/swagger-api/swagger-core/wiki/Swagger-2.X---Annotations)

[Extending Swagger](https://github.com/swagger-api/swagger-core/wiki/Swagger-2.X---Extensions)

[Swagger Gradle Plugin](https://github.com/swagger-api/swagger-core/tree/master/modules/swagger-gradle-plugin)

[Swagger editor](https://editor.swagger.io/)

[Redoc renderer](https://github.com/Rebilly/ReDoc)


## How does this change the design PR process?
Not much really. Only thing is the design document would be generated using `./gradlew clean generateApiDoc` for which you will need to put annotations on resources and models.

epic version of `bg-mod-models` should be referred in microservice (by its full release name less the .jar) until it is tested and later on the code and document moves to master.

NOTE : Just like you get epic jars for the microservice , you have epic jars for modules like `bg-mod-models`, `bg-mod-jsonapi`. This is irrespective of openapi changes.


## If I want to generate a brand new API document without having a service for it?

1. Create a new package for your resources

2. Edit build script for any service that already has openapi integration with the following changes

```
generateApiDoc {
    resourcePackages = ["uk.co.britishgas.api.core.your.package"]
}
```

3. Run `./gradlew clean generateApiDoc` which will generate the api doc only for the resources
defined at `uk.co.britishgas.api.core.your.package`

4. Copy the generated document to your repository for raising a pr. Eventually when you write a service for it and integrate with openapi, code and document will need to be in sync which will be enforced by `verifyApiDoc` task which runs as part of build.


## Curl command to manually trigger the publish API docs
```bash
curl -X POST \
  https://api1.bgdigitaltest.co.uk/microservices-support/api/publish-docs \
  -H 'auth_token: Basic <auth-token-configured-on-config-server>'
```