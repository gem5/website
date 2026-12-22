---
layout: documentation
title: "Release Procedures"
doc: gem5 documentation
parent: development
permalink: /documentation/general_docs/development/release_procedures/
---

Information on when releases are carried out, how the community is notified, versioning information, and how to contribute to a release can be found in our [CONTRIBUTING.md document](https://github.com/gem5/gem5/blob/stable/CONTRIBUTING.md#releases).
The purpose of this document is to outline specific procedures carried out during a release.

## gem5 repository

The [gem5 git repository](https://github.com/gem5/gem5) has two branches, [stable](https://github.com/gem5/gem5/tree/stable) and [develop](https://github.com/gem5/gem5/tree/develop).
The HEAD of the stable branch is the latest official release of gem5 and will be tagged as such.
Users are not permitted to submit patches to the stable branch, and instead submit patches to the develop branch.
At least two weeks prior to a release a staging branch is created from the develop branch.
This staging branch is rigorously tested and only bug fixes or inconsequential changes (format fixes, typo fixes, etc.) are permitted to be be submitted to this branch.

The staging branch is updated with the following changes:

* The `-werror` is removed.
This ensures that gem5 compiles on newer compilers as new/stricter compiler warnings are incorporated.
For example: <https://gem5-review.googlesource.com/c/public/gem5/+/43425>.
* The [Doxygen "Project Number" field](https://github.com/gem5/gem5/blob/v21.0.1.0/src/Doxyfile#34) is updated to the version ID.
For example: <https://gem5-review.googlesource.com/c/public/gem5/+/47079>.
* The [`src/base/version.cc`](https://github.com/gem5/gem5/blob/stable/src/base/version.cc) file is updated to state the version ID.
For example: <https://gem5-review.googlesource.com/c/public/gem5/+/47079>.
* The [`ext/testlib/configuration.py`](https://github.com/gem5/gem5/blob/stable/ext/testlib/configuration.py)  file's `default.resource_url` field is updated to point towards the correct Google Cloud release bucket (see [the Cloud Bucket release procedures](#gem5-resources-google-cloud-bucket)).
For example: <https://gem5-review.googlesource.com/c/public/gem5/+/44725>.
* The Resource downloader, `src/python/gem5/resources/downloader.py`, has a function `def _resources_json_version_required()`. This must be updated to the correct version of the `resources.json` file to use (see the [gem5 resources repository release procedures](#gem5-resources-repository)) for more information on this).
* The `tests/weekly.sh`, `tests/nightly.sh`, `tests/compiler-tests.sh`, and `tests/jenkins/presubmit.sh` should be updated ensure they remain stable across different gem5 releases. This is achieved by:
    1. Fix the docker pulls images by appending the version (example [here](https://gem5-review.googlesource.com/c/public/gem5/+/54470). This will be done after following the [docker image release procedures](#the-docker-images).
    2. Ensure the download links are downloading from the correct Google Cloud bucket for the release version.
* Hardcode the `rocm_patches/ROCclr.patch` download link in `util/dockerfiles/gcn-gpu` to the correct Google bucket.
* Update the `ext/sst/README.md` file for the current version. This simply means updating the download links.
See [here](https://gem5-review.googlesource.com/c/public/gem5/+/54703) for an example of how this is done.

When the staging branch is confirmed to be in a satisfactory state, it will be merged into both develop and stable.
There is then two additional actions:

1. The above changes to the staging branch are reverted on the develop branch.
2. The stable branch is tagged with the latest release version id at its HEAD.
    * For example, `git tag -a v21.1.0.0 -m "gem5 version 21.1.0.0" && git push --tags`

The [RELEASE-NOTES.md](https://github.com/gem5/gem5/blob/stable/RELEASE-NOTES.md) should be updated to notify the community of the major changes in this release.
This can be done on the develop branch prior to the creation of the staging branch, or on the staging branch.
It has been customary to create a blog post on <http://www.gem5.org> outlining the release.
While appreciated, it is not mandatory.

**Important notes:**
* You must a member of the "Project Owners" or "google/gem5-admins@googlegroups.com" Gerrit permission groups to push to the stable branch.
Please contact Bobby R. Bruce (bbruce@ucdavis.edu) for help pushing to the gem5 stable branch.

## gem5 resources repository

The [gem5 resources git repository](https://github.com/gem5/gem5-resources) has two branches, [stable](https://github.com/gem5/gem5-resources/tree/stable) and [develop](https://github.com/gem5/gem5-resources/tree/develop).
The HEAD of the stable branch contains the source for resources with known compatibility to the most recently release of gem5.
E.g., if the current release of gem5 is v22.3, the head of gem5 resources repository will contain the source for resources with known compatibility with v22.3.
The develop branch contains sources compatible with the develop branch of the gem5 repository.
Unlike the gem5 repo, changes to the gem5 resources repo may be submitted to the stable branch permitting the changes are compatible with the latest release of gem5.

As with the gem5 repository, a staging branch is created at least two weeks prior to a release.
The purpose of this staging branch is identical to that of the main gem5 repository, and it is merged into both the stable and develop branches upon a gem5 release.
Prior to this the following changes should be applied to the staging branch:

* A new Google Cloud Bucket directory should be created for that version (see the [the Cloud Bucket release procedures](#gem5-resources-google-cloud-bucket)), and all the resources from the staging branch must match that found within that Google Cloud Bucket directory (i.e., the compiled resources within the bucket are built from the sources in the staging branch).
* URL download links in the resources repo should be updated to point towards the correct Google Cloud Bucket directory.
* The `resources.json` file, found in the root of the repository, must be updated for the current release.
[This patch](https://gem5-review.googlesource.com/c/public/gem5-resources/+/54403) shows an example of doing this.
The `version` field must be updated to the version that matches that in the `src/python/gem5/resources/downloader.py` file.
The `previous-version` list must be updated to support all versions prior, inclusive of develop.
Each previous version must map to a file that may be downloaded.
* The `resources.json` `url_base` field must be updated to the correct directory from the Google Cloud Bucket.

When merged into the develop branch, the URL download links should reverted back to `http://dist.gem5.org/dist/develop`.

Immediately prior to merging, the stable branch is tagged with the previous release version ID.
For example, if the staging branch is for `v22.2,` and the content on the stable branch is for `v22.1`, the stable branch will be tagged as `v22.1` immediately prior to the merge.
This is because we want users to be able to revert the gem5 resources to get sources compatible with previous gem5 releases.
Therefore, if a user wished to get the resources sources compatible with the the v20.1 release, they'd checkout the revision tagged as `v20.1` on the stable branch.

### gem5 resources Google Cloud Bucket

The built gem5 resources are found within the gem5 Google Cloud Bucket.

The [gem5 resources git repository](#gem5-resources-repository) contains sources of the gem5 resources, these are then compiled and stored in the Google Cloud Bucket.
The gem5 resources repo [README.md](https://github.com/gem5/gem5-resources/blob/stable/README.md) contains links to download the built resources from the Google Cloud Bucket.

The Google Cloud Bucket, like the gem5 resources repository, is versioned.
Each resource is stored under `http://dist.gem5.org/dist/{major version}`.
E.g., the PARSEC Benchmark image, for version 20.1, is stored at <http://dist.gem5.org/dist/v20-1/images/x86/ubuntu-18-04/parsec.img.gz>, while the image for version 21.0 is stored at <http://dist.gem5.org/dist/v21-0/images/x86/ubuntu-18-04/parsec.img.gz> (note the `.` substitution with `-` for the version in the URL).
The build for the develop branch is found under <http://dist.gem5.org/dist/develop>.

As the gem5 resources staging branch is from develop, the easiest way to create a copy of the develop bucket directory:

```
gsutil -m cp -r gs://dist.gem5.org/dist/develop gsutil -m cp -r gs://dist.gem5.org/dist/{major version}
```

The develop bucket _should_ be in-sync with the changes on develop.
Though this is worth checking.
Naturally, any changes on the staging branch must be reflected in the Cloud Bucket accordingly.

**Important notes:**
* Due to legacy reason <http://dist.gem5.org/dist/current> is used to store legacy resources related to v19 of gem5.
* Special permissions are needed to push to the Google Cloud Bucket.
Please contact Bobby R. Bruce (bbruce@ucdavis.edu) for help pushing resources to the bucket.

## The docker images

Currently hosted in [`util/dockerfiles`](https://github.com/gem5/gem5/tree/stable/util/dockerfiles/) in the gem5 repository, we have a series of Dockerfiles which can be built to produce environments in which gem5 can be built and run.
These images are mostly used for testing purposes.
The [`ubuntu-20.04_all-dependencies`](https://github.com/gem5/gem5/tree/stable/util/dockerfiles/ubuntu-20.04_all-dependencies/) Dockerfile is the one most suitable for users who wish to build and execute gem5 in a supported environment.

We provide pre-built Docker images hosted at <ghcr.io> under "gem5".
All the Dockerfiles found in `util/dockerfiles` have been built and stored there.
For instance, `ubuntu-20.04_all-dependencies` can be found at <ghcr.io/gem5/ubuntu-20.04_all-dependencies> (and can thereby be obtained with `docker pull ghcr.io/gem5/ubuntu-20.04_all-dependencies`).

The Docker images are continually built from the Dockerfiles found on the develop branch.
Therefore the docker image with the `latest` tag is that in-sync with the Dockerfiles found on the gem5 repo's develop branch.
Upon a release of the latest version of gem5, when the staging branches are merged into develop, the built images hosted at <ghcr.io> will be tagged with the gem5 version number.
So, upon the release of `v23.2`, the images will be tagged with `v23-2`
The purpose of this is so users of an older versions of gem5, may obtain images compatible with their release.
I.e., a user of gem5 `v21.0` may obtain the `v21.0` version of the `ubuntu-20.04_all-dependencies` with `docker pull ghcr.io/gem5/ubuntu-20.04_all-dependencies:v21-0`.

**Important notes:**
* If changes to the Dockerfile are done on the staging branch, then these changes will need to be pushed to <ghcr.io> manually.
* Special permissions are needed to push to the <ghcr.io>.
Please contact Bobby R. Bruce (bbruce@ucdavis.edu) for help pushing images.
* It is a future goal of ours to move the Dockerfiles from `util/dockerfiles`
to the [gem5-resources repository](https://github.com/gem5/gem5-resources).

## gem5 website repository

The [gem5 website git repository](https://github.com/gem5/website/) has two branches, [stable](https://github.com/gem5/website/tree/stable) and [develop](https://github.com/gem5/website/tree/develop).
The stable branch is what is built and viewable at <http://www.gem5.org>, and is up-to-date with the current gem5 release.
E.g., if the current release of gem5, on its stable branch, is `v20.1`, the documentation on the stable branch will related to `v20.1`.
The develop branch contains the state of the website for the upcoming gem5 release.
E.g., it contains the changes needed to apply to the website when the new version of gem5 is released.

As the stable branch may be updated at any time (as long as those updates relate to the current release), stable is merged periodically into develop.
As with the gem5 resources, and the main gem5 repository, a staging branch is created from the develop branch at least two weeks prior to a gem5 release.

The staging branch needs updated so that the documentation is up-to-date with the upcoming release.
Of particular note, references to gem5 resources, hosted on the Google Cloud bucket should be updated.
For example, links to, say <http://dist.gem5.org/dist/v21-0/images/x86/ubuntu-18-04/parsec.img.gz>, would need to be updated to <http://dist.gem5.org/dist/v21-1/images/x86/ubuntu-18-04/parsec.img.gz> when transitioning from `v21-0` to `v21-1`.

Upon a new major gem5 release, the develop branch is merged into stable.
The website repo is tagged with the preceding version prior to merging the staging branch into stable.
This is identical to the gem5 resources repository.
For example, if the current release is v21.1.0.4 and the next release is v21.2.0.0, immediately prior to the release of v21.2.0.0 the stable branch will be tagged as v21.1.0.4 then the develop branch merged into stable.
This ensures that a user may revert the website back to its state as of a previous release, if needed.

## gem5 Doxygen

The [gem5 Doxygen website](http://doxygen.gem5.org) is created by the [Doxygen documentation generator](https://www.doxygen.nl/index.html).
It can be created in gem5 repo as follows:

```
cd src
doxygen
```

The html will be output to `src/doxygen/html`.

The gem5 Doxygen website is hosted as an Azure Storage static website in the
`gem5doxygen` storage account, in the `$web` container.
Azure Front Door serves it at <https://doxygen.gem5.org/>.
The directory structure is as follows:

```
doxygen.gem5.org/
    - develop/              # Contains the Doxygen for the gem5 develop branch.
        - index.html
        ...
    - release/              # An archive of the Doxygen for every gem5 release.
        - current/          # Doxygen for the current gem5 release.
            - index.html
            ...
        - v21-0-1-0/
            - index.html
            ...
        - v21-0-0-0/
            - index.html
            ...
        - v20-1-0-5/
            - index.html
            ...
        ...
    - index.html           # Redirects to release/current/index.html.
```

Therefore, the Doxygen for the latest release can be obtained at <http://doxygen.gem5.org/>, for the develop branch at <http://doxygen.gem5.org/develop>, and for past releases at <http://doxygen.gem5.org/release/{version}> (e.g., <http://doxygen.gem5.org/release/v20-1-0-5>).

Every major gem5 release requires a Doxygen publication and a website link
update. These steps are part of completing the release:

1. Check out the gem5 `stable` branch for the release and confirm that
   `PROJECT_NUMBER` in `src/Doxyfile` matches the release version.
2. Build on a case-sensitive filesystem: some generated filenames differ
   only by capitalization. Run `doxygen` from `src/` and check the generated
   `src/doxygen/html/index.html` and its linked assets.
3. Upload the contents of `src/doxygen/html/` to a new versioned prefix in
   `gem5doxygen`'s `$web` container, such as `release/v26-0-0-0/`.
   Existing versioned documentation remains unchanged.
4. Verify the versioned site's files before replacing `release/current/`
   with the same generated HTML and assets. Remove obsolete files only
   from `release/current/`, so it contains the new release's complete tree.
5. Refresh the Azure Front Door cache for the new versioned prefix and
   `release/current/`. Check both public URLs, including navigation,
   search, stylesheets, and JavaScript.
6. Add the release's Doxygen link to
   [`_data/documentation.yml`](https://github.com/gem5/website/blob/stable/_data/documentation.yml)
   and verify that it appears on the published gem5 website.

Uploads must set the correct HTTP content types, including `text/html`,
`text/css`, and `application/javascript`. Azure Front Door uses these
properties to serve and compress the documentation correctly.
Versioned release files use `Cache-Control: public, max-age=31536000, immutable`
(one year). Files under `release/current/` use
`Cache-Control: public, max-age=300000` (about 3.47 days).
Both origin and public responses should retain these headers, and repeated
public GET requests should produce cache hits after warming the cache.

Front Door compresses smaller HTML pages at the edge. For HTML files
of 8 MiB or larger, keep the original at its normal path. Alongside
each one, publish a gzip copy named `<original>.gzip.html` with
`Content-Type: text/html`, `Content-Encoding: gzip`, and the same cache
policy as the original. For example, `gzip -n -6 -c page.html >
page.html.gzip.html` creates a reproducible copy. Verify that the
downloaded copy decompresses byte-for-byte to the published original.

The Doxygen route's `DoxygenCompressedHtml` rule set matches original
paths explicitly. Add each new path only after its gzip copy has been
verified. Before replacing a mutable page in `release/current/` or
`develop/`, remove its old path from the match list and confirm the
public URL serves the original directly. Restore the match once the new
original and gzip copy agree, and purge both URLs. Keep shared rules
for other pages in place. A request advertising `gzip` should then
receive a temporary same-directory redirect. Verify the final HTML, a
direct identity response, and a byte-range response on the original URL.

The site's root `robots.txt` permits crawling under `/release/` and
excludes the generated search assets in each release. Keep it at the
site root when publishing release trees.

The `develop/` documentation is separate from the release trees and is not
refreshed by these release steps. Publishing requires access to the
`darchr-gem5` Azure subscription and the `gem5doxygen` storage account.

## Minor and Hotfix releases

The previous sections have focus on major gem5 releases.
Minor and hotfix releases of gem5 should never change any API or features in a major way.
As such, for minor and hotfix releases of gem5 we only carry out the release procedures for the [gem5 code repository](#gem5-repository) and the [gem5 Doxygen website](#gem5-doxygen).
The latter may be unnecessary depending on the change/changes, but this is a low cost endeavor.
