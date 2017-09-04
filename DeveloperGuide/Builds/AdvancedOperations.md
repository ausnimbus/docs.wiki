Advanced Build Operations
=======================

By default, builds are completed by pods using unbound resources, such as memory and CPU. These resources can be limited by specifying resource limits in a project’s default container limits.

You can also limit resource use by specifying resource limits as part of the build configuration. In the following example, each of the `resources`, `cpu`, and `memory` parameters are optional:

``` yaml
apiVersion: "v1"
kind: "BuildConfig"
metadata:
  name: "sample-build"
spec:
  resources:
    limits:
      cpu: "100m"
      memory: "256Mi"
```

-   `cpu` is in CPU units: `100m` represents 0.1 CPU units (100 \* 1e-3).

-   `memory` is in bytes: `256Mi` represents 268435456 bytes (256 \* 2 ^ 20).

Setting Maximum Duration
========================

When defining a `BuildConfig`, you can define its maximum duration by setting the `completionDeadlineSeconds` field. It is specified in seconds and is not set by default. When not set, there is no maximum duration enforced.

The maximum duration is counted from the time when a build pod gets scheduled in the system, and defines how long it can be active, including the time needed to pull the builder image. After reaching the specified timeout, the build is terminated by AusNimbus.

The following example shows the part of a `BuildConfig` specifying `completionDeadlineSeconds` field for 30 minutes:

    spec:
      completionDeadlineSeconds: 1800

Chaining Builds
===============

For compiled languages (Go, C, C++, Java, etc.), including the dependencies necessary for compilation in the application image might increase the size of the image or introduce vulnerabilities that can be exploited.

To avoid these problems, two builds can be chained together: one that produces the compiled artifact, and a second build that places that artifact in a separate image that runs the artifact.
