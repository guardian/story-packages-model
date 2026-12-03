# story-packages-model

This repository contains the Thrift schema required for displaying story packages.

## Downloading

To download you should be able to simply add a dependency similar to the following (with your desired version):

`"com.gu" %% "story-packages-model" % "x.y.z"`

## How to release

This repo uses [`gha-scala-library-release-workflow`](https://github.com/guardian/gha-scala-library-release-workflow)
to publish both full and preview releases to Maven Central and npm. See
[**Making a Release**](https://github.com/guardian/gha-scala-library-release-workflow/blob/main/docs/making-a-release.md).

Run the `Release` workflow from the Actions tab. Choose `main` for a full release, or a feature branch for a preview
release (for example to try an unmerged PR in a consuming project). Version numbers are worked out automatically.
Preview releases are published to npm under the `preview` tag.
