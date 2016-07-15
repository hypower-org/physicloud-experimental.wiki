This code base is a re-implementation of [PhysiCloud](https://github.com/hypower-org/physicloud) that utilizes new clustering and abstraction tools provided by the Vertx framework. The core abstractions are the same, i.e. resources as channels and task based applications. By using a Java/Vertx based core, the new implementation is more resilient to node failures and creates a better separation of concerns. This wiki will describe the practical aspects of setup and runtime.

To get started deploying your own PhysiCloud, we have several pages that focus on setup and configuration on PCs and Raspberry Pis:
* [Runtime Dependencies](https://github.com/hypower-org/physicloud-experimental/wiki/Runtime-Dependencies)
* [Raspbery Pi Setup](https://github.com/hypower-org/physicloud-experimental/wiki/Raspberry-Pi-Setup)
* [Network Setup](https://github.com/hypower-org/physicloud-experimental/wiki/Network-Setup)
* [Example](https://github.com/hypower-org/physicloud-experimental/wiki/Example)

## Looking to the Future
PhysiCloud is not feature complete. The current [PhysiCloudRuntime](https://github.com/hypower-org/physicloud-experimental/blob/master/src/java/edu/hsc/hypower/physicloud/PhysiCloudRuntime.java) API is composed of low-level building blocks. Eventually there will be a Clojure wrapper library that provided idiomatic management and programming via [PhysiLang](https://github.com/hypower-org/physilang).

## Acknowledgements
This work was funded by the US National Science Foundation, Award # CNS-1547803.
