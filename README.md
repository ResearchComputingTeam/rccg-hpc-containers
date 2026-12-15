# RCCG HPC Container Catalogue

This repository is the source of truth for RCCG container metadata, recipes,
documentation, launch configuration and version history. It does not store SIF
images.

## Platform architecture

- **GitHub** holds this catalogue, recipes, documentation, launch configurations
  and their history.
- **SharePoint** archives approved SIF artifacts and backups.
- **Cluster storage** holds deployed SIF images. Its intended logical
  organization separates staging, golden and release areas; implementation
  and paths are defined as part of deployment design.
- **Environment modules and wrappers** provide the researcher-facing runtime
  interface. Their commands and names are documented when implemented.

The catalogue describes and governs artifacts; it is not a container registry.
Build or import artifacts are archived in SharePoint and deployed to cluster
storage for controlled publication through the cluster's user interface.
Selected experimental images may be published for researcher early access
before formal approval; incoming or unfinished staging files are not exposed.
Approved artifacts are immutable: a rebuild or modification receives a new
revision and checksum. The lifecycle is Import/Build, Experimental, Validation,
Approved, Deprecated, then Archived. See the [governance policy](docs/governance-policy.md).

## Repository layout

```text
catalogue/<image-id>/       Image metadata, README and launch/<cluster>/ configs
docs/                       Governance policy and researcher user guide
recipes/definitions/        Image build definitions
recipes/scripts/            Supporting build scripts
templates/                  Starting points for image entries
```

## Catalogue records

Each image directory contains `image.yaml` for structured metadata and a README
for purpose, software inventory, capabilities, limitations, artifact details
and provenance. Recipes describe how an image is built; they are distinct from
metadata, which describes the resulting image. `launch/<cluster>/` contains
cluster-specific runtime configuration and is kept separate from both.

Images are classified as `base`, `application` or `custom`. Their catalogue
status is `experimental`, `approved` or `deprecated`; support is recorded
separately as `rccg-supported`, `community-supported` or `unsupported`.
Technical capabilities describe declared and validated functionality.

Capability values use `true` for validated and supported, `false` for assessed
unavailable or unsupported, and `null` for unassessed or not established.

Cluster availability is represented by an image's `launch/<cluster>/`
configuration directory. A directory should exist only when it contains a
configuration or documented implementation; an empty placeholder does not
establish compatibility. Check the image README and launch files before use.

## Contributing and discovery

Browse [`catalogue/`](catalogue/) to discover entries and their cluster launch
configurations. Follow the [researcher user guide](docs/user-guide.md) to review
an image, and use [templates/](templates/) when proposing an entry. Only verified
facts and validation evidence belong in the catalogue. An entry's presence does
not by itself mean it is approved or available.
