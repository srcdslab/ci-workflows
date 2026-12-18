# ci-workflows
Shared CI Workflow for organization projects

## Workflows

- `shared_build_release_am_extension.yml`: builds an AlliedModders extension (SourceMod
  `master`, `1.12-dev` and 1.13.0.7427) and releases the packages on tags.
- `shared_release_plugin.yml`: releases the `package-sm*` artifacts of a SourceMod plugin
  build job, as the rolling `latest` release on the default branch or as the release of a
  pushed tag. Call it after the build job:

  ```yaml
  release:
    needs: build
    permissions:
      contents: write
      actions: read
    uses: srcdslab/ci-workflows/.github/workflows/shared_release_plugin.yml@v1
  ```

  An artifact named `package` gives a single `<repo>-<version>.tar.gz` (include libraries).
  With `artifact-pattern` + `prepackaged: true`, the `.tar.gz` files the caller already
  built are released as they are.
