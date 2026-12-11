---
title: "NatTable 2.8.0 - New & Noteworthy"
date: 2026-12-11T00:00:00-00:00
summary: "Eclipse NatTable 2.8.0 released"
categories: ["news"]
---

The NatTable 2.8.0 release is mainly a dependency update release. The following dependencies needed to be handled:

- GlazedLists 1.11.0 -> 1.12.0  
  This fixes the vulnerability report related to GlazedLists 1.11.0
- Apache POI 5.5.1 -> 6.0.0  
  No changes are needed in code, but the version range needs to be extended in the related bundles.
- Eclipse Platform 2026-12  
  The Eclipse CSS rendering engine was updated and has breaking changes, which breaks the Nebula NatTable E4 extension. The update fixes this by increasing the dependency.
  Note that the breaking change was introduced with 2026-09 which means, if you use an Eclipse Platform older than 2026-09, you need to stick with NatTable 2.7.0 for the E4 Extension. With an Eclipse Platform from 2026-09 onwards you need NatTable 2.8.0. NatTable Core and the other extensions are not affected by this breaking change.

Almost every change in code is tracked via [GitHub Issues](https://github.com/eclipse-nattable/nattable/milestone/7?closed=1), so if you are curious about the details and all the bugs that are fixed and enhancements that were added with the 2.8.0 release, have a look there.

> There are no modifications in the NatTable RAP fragment for this release. The NatTable RAP fragment 2.6.0 works without modifications with the NatTable 2.8.0 release.

### API changes

The following modifications to the API were made.

Below is the list of new methods

* `GUIHelper#getInternalImageUrl(String, boolean, boolean, boolean)`  
  Allows to skip the svg usage via parameter `skipSvg`.
* `NatTableCSSHandler#onAllCSSPropertiesApplied(Object, CSSEngine, String)`  
  Necessary because of method name change in Eclipse Platform.

### Dependency Updates

We updated the dependencies to [Eclipse Platform 2026-12 (4.42)](https://eclipseide.org/release/noteworthy/2026-12/). The minimum required Java version of the SWT version in the Eclipse Platform 2026-12 is 25. This update is required to fix the breaking changes to the CSS Engine as described in [Platform and Equinox API - 4.41](https://eclipse.dev/eclipse/markdown/?f=news/4.41/platform_isv.md). An update to 4.41 would have been sufficient, but we wanted to benefit from the latest changes in 4.42 regarding the Equinox SPI implementation as described in [Platform and Equinox API - 4.42](https://eclipse.dev/eclipse/markdown/?f=news/4.42/platform_isv.md).

NatTable also updated the target platform to consume the versions of third-party-libraries provided by [Eclipse Orbit Aggregation 4.42.0](https://download.eclipse.org/tools/orbit/simrel/orbit-aggregation/release/4.42.0/index.html). This includes GlazedLists 1.12.0 to fix the reported vulnerability issue, and the support for Apache POI 6.0.0.