# MageSuite_Nfz

## Overview

- Module: `MageSuite_Nfz`
- Namespace: `MageSuite\Nfz`
- Package: `creativestyle/magesuite-nfz`
- GitLab repo: `magesuite/nfz`
- Project: reusable MageSuite module
- Depends on:
  - `Smile_ElasticsuiteCore` (sequenced via `Smile_ElasticsuiteCatalog`): search request builder used to fetch product IDs
  - `MageSuite_Sorting`: preference for the toolbar block; `ProductList::getToolbarFromLayout()` declares `MageSuite\Sorting\Block\Product\ProductList\Toolbar` as return type
  - `MageSuite_Frontend` (not declared): `MageSuite\Frontend\Helper\Category\View::getSortDirection` in the page layout XML
  - `Magento_Catalog`: `ListProduct` parent block and `Magento_Catalog::product/list.phtml`
- Admin config: MageSuite tab, section `nfz`, group `elasticsearch`
- ACL: `MageSuite_Nfz::configuration`
- Config reader: `Helper/Configuration.php`

## Summary

Health-check page for uptime monitoring (e.g. Uptrends): a non-FPC-cached storefront page that queries Elasticsearch for the first N products, renders them as regular product tiles and answers HTTP 500 when no product is found or the listing fails. The same page lists the secure base URL host of every active store with a flag whether its SSL certificate is valid.

## Features

### 1. Elasticsearch health check page (MGS-5066, MOPS-338)

- Why: one URL to check that the app node, database, Redis and Elasticsearch work and respond within budget; the ES query must not depend on the (possibly very complex) virtual category setup
- Entry:
  - `Controller/Router.php`, added to `Magento\Framework\App\RouterList` in `etc/frontend/di.xml` as `nfzHealthcheck`, sortOrder 40; forwards to `nfz/healthcheck/elasticsearch`
  - `Controller/Healthcheck/Elasticsearch.php` (GET), layout `view/frontend/layout/nfz_healthcheck_elasticsearch.xml`, page layout `view/frontend/page_layout/healthcheck.xml` (header, footer and top bar removed), robots `NOINDEX,NOFOLLOW`
  - `Block/Elasticsearch/ProductList.php` (block `nfz.product.list`, `cacheable="false"`)
- Config: `nfz/elasticsearch/healthcheck_url` (default `healthcheck/elasticsearch`), `nfz/elasticsearch/limit` (default `25`), read at store scope
- Logic:
  - search request on container `catalog_view_container` with no category filter, size = `limit`; the returned IDs feed a plain product collection with `catalog_config` attributes (MGS-5682 removed `addAttributeToSelect('*')`)
  - `product_list_limit`, `p`, `product_list_order`, `product_list_dir`, `product_list_mode` request params are honoured
  - empty collection throws `NotFoundException`; `Plugin/Framework/View/Layout/Generator/Block/ProductListErrorHandler.php` (around `createBlock` on `Magento\Framework\View\Layout\Generator\Block`, frontend, no sortOrder) sets HTTP 500 for any exception while creating the blocks listed in its `blockList` argument (`nfz.domain.list`, `nfz.product.list`) and rethrows
- Gotchas:
  - the page is also reachable via the standard route `nfz/healthcheck/elasticsearch`
  - the product collection is loaded in `_construct()`, i.e. during block creation, so the error handler plugin catches it; moving the load to `_beforeToHtml()` would break the 500 status
  - `getIdentities()` returns `[]` on purpose: tiles are block-cached (which checks Redis), the page itself is never FPC-cached
  - the toolbar lookup returns `false` with a non-nullable return type when no toolbar block name is set; the layout always sets it

### 2. SSL certificate check of store domains (MGS-5705)

- Entry: `ViewModel/DomainList.php` + `Model/DomainVerifier.php`, block `nfz.domain.list`, template `view/frontend/templates/domain/list.phtml`
- Logic:
  - hosts from `web/secure/base_url` of all active stores, deduplicated
  - TLS connect to `<host>:443` with peer verification, 10 s timeout per host; "Yes" when the certificate validates and has not expired
- Gotchas:
  - an invalid certificate only prints "No"; the response stays 200, so the monitor must check the page content
  - runs on every request of the page: N stores with dead hosts can add N x 10 s to the response time

## Known inaccuracies

- `etc/module.xml` sequences `Magesuite_Sorting`; the module is `MageSuite_Sorting`, so the entry has no effect
- `etc/changelog.xml` uses module id `Creativestyle_Nfz`; the 1.0.3 commit cites MGS-5056 while the changelog cites MGS-5066
- `etc/adminhtml/system.xml` hides the section and group at store view (`showInStore="0"`), while the fields allow it and the reader uses store scope

## Tests

- `Test/Integration/Controller/Healthcheck/ElasticsearchTest.php`: 200 with products after a full reindex, 500 without products
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-nfz/Test/` (run as in `mgs-cli`)
- Not covered: the SSL domain check, the custom health-check URL config
