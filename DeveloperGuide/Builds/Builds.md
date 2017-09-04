Builds
================

A build in AusNimbus is the process of transforming input parameters into a resulting object. Most often, builds are used to transform source code into a runnable container image.

A *build configuration*, or `BuildConfig`, is characterized by a *build strategy* and one or more sources. The strategy determines the aforementioned process, while the sources provide its input.

The build strategies are:

-   Source-to-Image (S2I)

-   Pipeline

What Is a BuildConfig?
======================

A build configuration describes a single build definition and a set of triggers for when a new build should be created. Build configurations are defined by a `BuildConfig`, which is a REST object that can be used in a POST to the API server to create a new instance.

Depending on how you choose to create your application using AusNimbus, a `BuildConfig` is typically generated automatically for you if you use the web console or CLI, and it can be edited at any time. Understanding the parts that make up a `BuildConfig` and their available options can help if you choose to manually tweak your configuration later.

The following example `BuildConfig` results in a new build every time a container image tag or the source code changes:

**BuildConfig Object Definition.**

``` yaml
kind: "BuildConfig"
apiVersion: "v1"
metadata:
  name: "ruby-sample-build"
spec:
  runPolicy: "Serial"
  triggers:
    -
      type: "GitHub"
      github:
        secret: "secret101"
    - type: "Generic"
      generic:
        secret: "secret101"
    -
      type: "ImageChange"
  source:
    git:
      uri: "https://github.com/ausnimbus/ruby-ex"
  strategy:
    sourceStrategy:
      from:
        kind: "ImageStreamTag"
        name: "s2i-ruby:latest"
  output:
    to:
      kind: "ImageStreamTag"
      name: "ruby-ex:latest"
  postCommit:
      script: "bundle exec rake test"
```

-   This specification will create a new `BuildConfig` named **ruby-sample-build**.

-   The `runPolicy` field controls whether builds created from this build configuration can be run simultaneously. The default value is `Serial`, which means new builds will run sequentially, not simultaneously.

-   You can specify a list of triggers, which cause a new build to be created.

-   The `source` section defines the source of the build. The source type determines the primary source of input, and can be either `Git`, to point to a code repository location, or `Binary`, to accept binary payloads. It is possible to have multiple sources at once, refer to the documentation for each source type for details.

-   The `strategy` section describes the build strategy used to execute the build. This above example uses the `s2i-ruby` container image that Source-To-Image will use for the application build.

-   After the container image is successfully built, it will be pushed into the repository described in the `output` section.

-   The `postCommit` section defines an optional build hook.
