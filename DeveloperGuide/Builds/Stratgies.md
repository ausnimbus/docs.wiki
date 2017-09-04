Source-to-Image Strategy Options
================================

Force Pull
----------

By default, if the builder image specified in the build configuration is available locally on the node, that image will be used. However, to override the local image and refresh it from the registry to which the image stream points, create a `BuildConfig` with the `forcePull` flag set to **true**:

``` yaml
strategy:
  sourceStrategy:
    from:
      kind: "ImageStreamTag"
      name: "builder-image:latest"
    forcePull: true
```

-   The builder image being used, where the local version on the node may not be up to date with the version in the registry to which the image stream points.

-   This flag causes the local builder image to be ignored and a fresh version to be pulled from the registry to which the image stream points. Setting `forcePull` to **false** results in the default behavior of honoring the image stored locally.

Incremental Builds
------------------

S2I can perform incremental builds, which means it reuses artifacts from previously-built images. To create an incremental build, create a `BuildConfig` with the following modification to the strategy definition:

``` yaml
strategy:
  sourceStrategy:
    from:
      kind: "ImageStreamTag"
      name: "incremental-image:latest"
    incremental: true
```

-   Specify an image that supports incremental builds. Consult the documentation of the builder image to determine if it supports this behavior.

-   This flag controls whether an incremental build is attempted. If the builder image does not support incremental builds, the build will still succeed, but you will get a log message stating the incremental build was not successful because of a missing ***save-artifacts*** script.

> **Note**
>
> Incremental builds is currently a beta feature. Not all AusNimbus images currently support incremental builds.

Extended Builds
---------------

> **Note**
>
> This feature is in technology preview. This means the API may change without notice or the feature may be removed entirely. For a supported mechanism to produce application images with runtime-only content, consider using the Image Source feature and defining two builds, one which produces an image containing the runtime artifacts and a second build which consumes the runtime artifacts from that image and adds them to a runtime-only image.

For compiled languages (Go, C, C++, Java, etc.) the dependencies necessary for compilation might increase the size of the image or introduce vulnerabilities that can be exploited.

To avoid these problems, S2I (Source-to-Image) introduces a two-image build process that allows an application to be built via the normal flow in a builder image, but then injects the resulting application artifacts into a runtime-only image for execution.

To offer flexibility in this process, S2I executes an `assemble-runtime` script inside the runtime image that allows further customization of the resulting runtime image.

More information about this can be found in the official [S2I extended builds documents](https://github.com/openshift/source-to-image/blob/master/docs/runtime_image.md).

This feature is available only for the source strategy.

``` yaml
strategy:
  type: "Source"
  sourceStrategy:
    from:
      kind: "ImageStreamTag"
      name: "builder-image:latest"
    runtimeImage:
      kind: "ImageStreamTag"
      name: "runtime-image:latest"
    runtimeArtifacts:
      - sourcePath: "/path/to/source"
        destinationDir: "path/to/destination"
```

-   The runtime image that the artifacts should be copied to. This is the final image that the application will run on. This image should contain the minimum application dependencies to run the injected content from the builder image.

-   The runtime artifacts are a mapping of artifacts produced in the builder image that should be injected into the runtime image. `sourcePath` can be the full path to a file or directory inside the builder image. `destinationDir` must be a directory inside the runtime image where the artifacts will be copied. This directory is relative to the specified **WORKDIR** inside that image.

> **Note**
>
> In the current implementation, you cannot have incremental extended builds thus, the **incremental** option is not valid with `runtimeImage`.

### Testing your Application

Extended builds offer two ways of running tests against your application.

The first option is to install all test dependencies and run the tests inside your *builder image* since that image, in the context of extended builds, will not be pushed to a registry. This can be done as a part of the `assemble` script for the builder image.

The second option is to specify a script via the postcommit hook. This is executed in an ephemeral container based on the runtime image, thus it is not committed to the image.

Overriding Builder Image Scripts
--------------------------------

You can override the ***assemble***, ***run***, and ***save-artifacts*** S2I scripts provided by the builder image in one of two ways. Either:

1.  Provide an ***assemble***, ***run***, and/or ***save-artifacts*** script in the ***.s2i/bin*** directory of your application source repository, or

2.  Provide a URL of a directory containing the scripts as part of the strategy definition. For example:

``` yaml
strategy:
  sourceStrategy:
    from:
      kind: "ImageStreamTag"
      name: "builder-image:latest"
    scripts: "http://somehost.com/scripts_directory"
```

-   This path will have ***run***, ***assemble***, and ***save-artifacts*** appended to it. If any or all scripts are found they will be used in place of the same named script(s) provided in the image.

> **Note**
>
> Files located at the `scripts` URL take precedence over files located in ***.s2i/bin*** of the source repository.

Environment Variables
---------------------

There are two ways to make environment variables available to the source build process and resulting image: environment files and **BuildConfig** environment values.

### Environment Files

Source build enables you to set environment values (one per line) inside your application, by specifying them in a ***.s2i/environment*** file in the source repository. The environment variables specified in this file are present during the build process and in the final container image.

If you provide a ***.s2i/environment*** file in your source repository, S2I reads this file during the build. This allows customization of the build behavior as the ***assemble*** script may use these variables.

For example, if you want to disable assets compilation for your Rails application, you can add `DISABLE_ASSET_COMPILATION=true` in the ***.s2i/environment*** file to cause assets compilation to be skipped during the build.

In addition to builds, the specified environment variables are also available in the running application itself. For example, you can add `RAILS_ENV=development` to the ***.s2i/environment*** file to cause the Rails application to start in `development` mode instead of `production`.

### BuildConfig Environment

You can add environment variables to the `sourceStrategy` definition of the `BuildConfig`. The environment variables defined there are visible during the ***assemble*** script execution and will be defined in the output image, making them also available to the ***run*** script and application code.

For example disabling assets compilation for your Rails application:

``` yaml
sourceStrategy:
...
  env:
    - name: "DISABLE_ASSET_COMPILATION"
      value: "true"
```

You can also manage environment variables defined in the `BuildConfig` with the `oc set env` command.

Pipeline Strategy Options
=========================

Providing the Jenkinsfile
-------------------------

You can provide the Jenkinsfile in one of two ways:

1.  Embed the Jenkinsfile in the build configuration.

2.  Include in the build configuration a reference to the Git repository that contains the Jenkinsfile.

**Embedded Definition.**

``` yaml
kind: "BuildConfig"
apiVersion: "v1"
metadata:
  name: "sample-pipeline"
spec:
  strategy:
    jenkinsPipelineStrategy:
      jenkinsfile: "node('agent') {\nstage 'build'\nopenshiftBuild(buildConfig: 'ruby-sample-build', showBuildLogs: 'true')\nstage 'deploy'\nopenshiftDeploy(deploymentConfig: 'frontend')\n}"
```

**Reference to Git Repository.**

``` yaml
kind: "BuildConfig"
apiVersion: "v1"
metadata:
  name: "sample-pipeline"
spec:
  source:
    git:
      uri: "https://github.com/openshift/ruby-ex"
  strategy:
    jenkinsPipelineStrategy:
      jenkinsfilePath: some/repo/dir/filename
```

-   The optional `jenkinsfilePath` field specifies the name of the file to use, relative to the source `contextDir`. If `contextDir` is omitted, it defaults to the root of the repository. If `jenkinsfilePath` is omitted, it defaults to ***Jenkinsfile***.
