AEM Developers working in Maven projects would benefit from having the full product CND embedded in the uber-jar artifacts released by Adobe, linked by a `Sling-Nodetypes` header in each jar's MANIFEST.MF file.

This is a convention established for the [Sling JCR Initial Content Loader](https://sling.apache.org/documentation/bundles/content-loading-jcr-contentloader.html#declared-node-type-registration)
, so that bundles containing JCR content can avoid constraint violations without depending on the installation of additional artifacts over different channels, such as via filevault packages.