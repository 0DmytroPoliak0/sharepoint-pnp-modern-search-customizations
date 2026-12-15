# FH DTS Collaboration Technology — PnP Modern Search

This repository contains the Fraser Health/HealthBC coexistence build of
[PnP Modern Search](https://github.com/microsoft-search/pnp-modern-search).
It is based on upstream release `4.23.3` and is used during the controlled
migration from Aequos Modern Data Visualizer to the official PnP Modern Search
package.

## HealthBC customization

The package has a separate SharePoint Framework solution ID and separate IDs
for the Search Box, Search Results, Search Filters, and Search Verticals web
parts. This lets the temporary HealthBC package coexist with Aequos and the
official PnP package during migration.

The SharePoint web-part picker titles end in `HealthBC`, making the temporary
components distinguishable from the official PnP components. The current
HealthBC package version is `4.23.3.2`.

See [HEALTHBC_BUILD.md](HEALTHBC_BUILD.md) for the exact identities, package
hash, build procedure, and deployment constraints.

## Build

Use Node.js `22.14.x` and the package manager version recorded in
`search-parts/package.json`:

```powershell
cd search-parts
corepack pnpm install --frozen-lockfile
corepack pnpm run build
```

The generated package is:

`search-parts/sharepoint/solution/pnp-modern-search-parts-v4-healthbc.sppkg`

## Deployment scope

Deploy the HealthBC package only to approved migration sites. Do not make it
automatically available to all sites. After every target page has been
converted and verified against the official PnP package, remove the temporary
HealthBC package according to the approved migration procedure.

## Upstream project and licence

The upstream project documentation is available at
[microsoft-search.github.io/pnp-modern-search](https://microsoft-search.github.io/pnp-modern-search/).
This derivative remains licensed under the MIT License; see [LICENSE](LICENSE).
