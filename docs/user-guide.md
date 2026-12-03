# User guide

## Finding an image

Browse `catalogue/` for image metadata and image-specific documentation.
Each image's `image.yaml` is the structured catalogue record; its README
describes intended use and any image-specific notes.

## Using an image

1. Review the image documentation, declared capabilities, and known
   limitations.
2. Confirm that the image status and support level meet your needs.
3. Use the launch configuration for your target cluster, where one is
   available.
4. Verify the artifact checksum against the published metadata before use.

Cluster-specific launch configuration belongs under the image's `launch/`
directory. Do not assume a configuration for one cluster applies to another.

## Contributing an image

1. Copy the files in `templates/` into a new directory under `catalogue/`.
2. Fill in metadata using verified values and document intended use,
   dependencies, and known limitations.
3. Add build definitions and scripts under `recipes/` as appropriate.
4. Provide provenance and validation evidence required by the
   [governance policy](governance-policy.md).
5. Request review before changing the image's status or presenting it as
   approved for use.
