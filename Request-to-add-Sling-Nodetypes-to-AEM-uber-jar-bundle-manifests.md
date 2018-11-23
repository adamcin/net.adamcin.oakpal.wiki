## TL;DR

AEM Developers working in Maven projects would benefit from having the full product CND embedded in the uber-jar artifacts released by Adobe, linked by a `Sling-Nodetypes` header in each jar's MANIFEST.MF file.

## Background

The `Sling-Nodetypes` header is a convention established for the [Sling JCR Content Loader](https://sling.apache.org/documentation/bundles/content-loading-jcr-contentloader.html#declared-node-type-registration)
, so that bundles containing JCR content can avoid constraint violations when loading initial content without depending on the installation of additional artifacts over different channels, such as via filevault packages.

Even though the uber-jar artifacts are not intended for deployment in an AEM server or other OSGi environment, there are two main use-cases to support adopting this convention regardless, both related to testing JCR-dependent functionality during AEM project builds. 

1. *Unit testing using Sling Mocks*

The Sling Mocks unit testing library provides several [ResourceResolver mock types](https://sling.apache.org/documentation/development/sling-mock.html#choosing-resource-resolver-mock-type). Two of these types (`JCR_OAK` and `JCR_JACKRABBIT`) support JCR nodetype registration by scanning the classpath for Manifests which declare a `Sling-Nodetypes` header, even though the mocks do not require execution within an OSGi framework. 

The benefits for AEM developers in this regard would be 1) to allow testing of functionality which directly or indirectly depends on proprietary nodetypes like `cq:Page` and 2) to make it easier to test functionality which directly or indirectly depends on Sling nodetypes like `sling:Folder`, which may be provided by individual Sling bundles, but whose Java APIs are otherwise already included in whichever monolith `uber-jar` dependency is listed as a dependency on the `provided`- or `test`-scope classpath.

2. *Package validation using `oakpal-maven-plugin`*

The `oakpal-maven-plugin` has adopted the Sling Mocks pattern for classpath nodetype discovery using the `Sling-Nodetypes` header as one of the available methods for providing JCR nodetypes to install prior to observing a package installation in a transient Oak repository (see [slingNodeTypes parameter](http://adamcin.net/oakpal/oakpal-maven-plugin/scan-mojo.html#slingNodeTypes)).

## What is Requested

The 


*Automated FileVault Package Validation*

A filevault package may embed `nodetypes.cnd` files that will be registered upon package installation to support any nodetypes referenced by the content included in the package, but packages are not required to do so. For AEM content packages, the most common practice is not to include any such `cnd` files if the imported content requires only the nodetypes that are present in a fresh AEM repository. To validate such packages during a Maven execution currently requires pursuing one of two strategies: 

  - The `localhost:4502` strategy: installation of the package in a full-fledged AEM server using the `content-package-maven-plugin` and parsing the response progress tracker log to detect errors

  - The `crx-from-scratch` strategy: using the CRX/de lite `Export node type` tool to save a complete CND for the platform in one's project source tree, and implementing an adhoc installation step into custom logic that spins up a JcrPackageManager from scratch using the filevault API. 

The `localhost:4502` strategy is more common, because it is the natural approach supported by Adobe's official maven archetypes and it allows developers to test all their features by hand in a browser, without sacrificing much efficiency in practice, once they have installed and started the application (manually). 

It has several drawbacks when one's objective is to perform deterministic automated testing. The application takes several minutes to install, about a minute to restart, consumes well over a gigabyte of disk space and occupies over 1Gb of RAM. This makes it very expensive to repeatedly restore the underlying JCR repository to a known precondition state. In addition, the involvement of an OSGi framework (which, for example, responds to some JCR change events by momentarily deactivating the package management HTTP API itself) serves as a built-in chaos monkey whose real objective is to trick you into secretly creating a `/crx/packmgr/service.jsp` node on every server. Other common issues endemic to this strategy include developers ignoring or failing to notice non-terminal errors during installation (`Package imported (with errors, check logs!)`) and manual installation of package dependencies (namespaces, nodetypes, root nodes) in a local AEM server that aren't appropriately added to source before committing changes to the maven project, leading to CI deployment failures.  

On the other hand, the `crx-from-scratch` strategy fully supports deterministic unit testing built on top of JCR operations, and for those who are already investing in this kind of test-driven approach (using a tool like oakpal-maven-plugin), the manual export step is already only a small price to pay, once you get past the obscurity of the tool and come to a decision about how the exported CND will be kept up-to-date across product upgrades. 

