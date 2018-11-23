AEM Developers working in Maven projects would benefit from having the full product CND embedded in the uber-jar artifacts released by Adobe, linked by a `Sling-Nodetypes` header in each jar's MANIFEST.MF file.

This is a convention established for the [Sling JCR Initial Content Loader](https://sling.apache.org/documentation/bundles/content-loading-jcr-contentloader.html#declared-node-type-registration)
, so that bundles containing JCR content can avoid constraint violations without depending on the installation of additional artifacts over different channels, such as via filevault packages.

Even though the uber-jar artifacts are not intended for deployment in an AEM server or other OSGi environment, there are two main use-cases to support adopting this convention regardless, both related to testing JCR-dependent functionality during AEM project builds. 

1. *Unit testing using Sling Mocks*

The Sling Mocks unit testing library provides several [ResourceResolver mock types](https://sling.apache.org/documentation/development/sling-mock.html#choosing-resource-resolver-mock-type). Two of these types (`JCR_OAK` and `JCR_JACKRABBIT`) support JCR nodetype registration by scanning the classpath for Manifests which declare a `Sling-Nodetypes` header, even though the mocks do not require execution with an OSGi framework. 


2. *FileVault Package Validation*