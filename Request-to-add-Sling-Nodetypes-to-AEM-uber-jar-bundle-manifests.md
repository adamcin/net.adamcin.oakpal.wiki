AEM Developers working in Maven projects would benefit from having the full product CND embedded in the uber-jar artifacts released by Adobe, linked by a `Sling-Nodetypes` header in each jar's MANIFEST.MF file.

This is a convention established for the [Sling JCR Initial Content Loader](https://sling.apache.org/documentation/bundles/content-loading-jcr-contentloader.html#declared-node-type-registration)
, so that bundles containing JCR content can avoid constraint violations without depending on the installation of additional artifacts over different channels, such as via filevault packages.

Even though the uber-jar artifacts are not intended for deployment in an AEM server or other OSGi environment, there are two main use-cases to support adopting this convention regardless, both related to testing JCR-dependent functionality during AEM project builds. 

1. *Unit testing using Sling Mocks*

The Sling Mocks unit testing library provides several [ResourceResolver mock types](https://sling.apache.org/documentation/development/sling-mock.html#choosing-resource-resolver-mock-type). Two of these types (`JCR_OAK` and `JCR_JACKRABBIT`) support JCR nodetype registration by scanning the classpath for Manifests which declare a `Sling-Nodetypes` header, even though the mocks do not require execution within an OSGi framework. 

The benefits for AEM developers in this regard would be 1) to allow testing of functionality which directly or indirectly depends on proprietary nodetypes like `cq:Page` and 2) to make it easier to test functionality which directly or indirectly depends on Sling nodetypes like `sling:Folder`, which may be provided by individual Sling bundles, but whose Java APIs are otherwise already included in the monolith uber-jar artifacts.

2. *FileVault Package Validation*

A filevault package may embed `nodetypes.cnd` files that will be registered upon package installation to support any nodetypes referenced by the content included in the package, but packages are not required to do so. For AEM content packages, the most common practice is not to include any such `cnd` files if the imported content requires only the nodetypes that are present in a fresh AEM repository. To validate such packages during a Maven execution currently requires pursuing one of two strategies: 1) installation of the package in a full-fledged AEM server using the `content-package-maven-plugin` and parsing the response progress tracker log to detect errors or 2) using the CRX/de lite `Export node type` tool to save a complete CND for the platform in one's project source tree, and implementing an adhoc installation step into custom logic that spins up a JcrPackageManager from scratch using the filevault API. 
The former strategy is more common, because it is the natural approach supported by Adobe's official maven archetypes and of course allows developers to test their features by hand in a browser, without sacrificing much efficiency in practice, once they have installed and started the application (manually). 