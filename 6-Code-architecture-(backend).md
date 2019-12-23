![Application Architecture](images/application-architecture.png)

# eCampLib
Base classes and helper classes which are not specific to eCamp. All this code could in theory be outsourced to independent packages. No business logic here.

# eCampCore
Main container for eCamp business logic. 

| Folder| Description |
| ------------- | ------------- |
| `module/eCampCore/src/Entity` | Contains Doctrine entities. Definition of database data and relations with entities. |
| `module/eCampCore/src/EntityService` | Service layer for each entity implementing REST pattern. This is the place for the main business logic on how to interact with entities. |
| `module/eCampCore/src/Hydrator`| Hydrators for a single entity to extract/hydrate entities from/to objects ❗️ _Unsere Hydrators haben eine Dependency zu `HAL\Link`. Nicht so schön, weil ja HAL sehr API spezifisch ist und nicht unbedingt Core._ |
| `module/eCampCore/src/EntityFilter`| Query filters applied to all queries from Entites |
| `module/eCampCore/src/Service` | Other non-restful services |

# eCampApi
Expose the business logic from eCampCore via REST API. Based on Apigility.
Similar top layers could be implemented for CLI, direct web access, etc. if needed.

| Folder| Description |
| ------------- | ------------- |
| `module/ecampApi/src/eCampApi/V1/Rest` | Bucket for REST Resources and Collections. Not much code here. The main configuration is in `module/eCampApi/config/module.config.php`   |
| `module/ecampApi/src/eCampApi/V1/Rpc` | Controllers for non-REST interface (landing page and authentication) |

# How to update the diagram
[Click here](https://www.draw.io/?title=application-architecture.png&url=https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2Fecamp%2Fecamp3%2Fimages%2Fapplication-architecture.png%3Ft%3D0) to edit this image in a browser. Use the [Chrome App](https://chrome.google.com/webstore/detail/drawio-desktop/pebppomjfocnoigkeepgbmcifnnlndla) for native PNG+XML support.
At the moment, push to Github wikis is not supported directly from draw.io (only to regular Github repositories). You have to upload any changes manually to the Git repository. When exporting from draw.io, ensure that XML is included in PNG (File->Export as->PNG...->Include a copy of my diagram) to ensure that the next can edit the diagram.



