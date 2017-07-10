Overview
========

This topic provides information on the developer CLI operations and their syntax. You must setup and login with the CLI before you can perform these operations.

Common Operations
=================

The developer CLI allows interaction with the various objects that are managed by AusNimbus. Many common `oc` operations are invoked using the following syntax:

    $ oc <action> <object_type> <object_name>

This specifies:

-   An `<action>` to perform, such as `get` or `describe`.

-   The `<object_type>` to perform the action on, such as `service` or the abbreviated `svc`.

-   The `<object_name>` of the specified `<object_type>`.

For example, the `oc get` operation returns a complete list of services that are currently defined:

    $ oc get svc
    NAME              LABELS                                    SELECTOR                  IP              PORT(S)
    sample-app        sample-app=default                        sample-app=default        172.30.78.158   5000/TCP

The `oc describe` operation can then be used to return detailed information about a specific object:

    $ oc describe svc sample-app
    Name:           sample-app
    Labels:         sample-app=default
    Selector:       sample-app=default
    IP:             172.30.78.158
    Port:           <unnamed> 5000/TCP
    Endpoints:      10.128.0.2:5000
    Session Affinity:   None
    No events.


Object Types
============

The CLI supports the following object types, some of which have abbreviated syntax:

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<thead>
<tr class="header">
<th>Object Type</th>
<th>Abbreviated Version</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><code>build</code></p></td>
<td></td>
</tr>
<tr class="even">
<td><p><code>buildConfig</code></p></td>
<td><p><code>bc</code></p></td>
</tr>
<tr class="odd">
<td><p><code>deploymentConfig</code></p></td>
<td><p><code>dc</code></p></td>
</tr>
<tr class="even">
<td><p><code>deployments</code> (Technology Preview)</p></td>
<td><p><code>deploy</code></p></td>
</tr>
<tr class="odd">
<td><p><code>event</code></p></td>
<td><p><code>ev</code></p></td>
</tr>
<tr class="even">
<td><p><code>imageStream</code></p></td>
<td><p><code>is</code></p></td>
</tr>
<tr class="odd">
<td><p><code>imageStreamTag</code></p></td>
<td><p><code>istag</code></p></td>
</tr>
<tr class="even">
<td><p><code>imageStreamImage</code></p></td>
<td><p><code>isimage</code></p></td>
</tr>
<tr class="odd">
<td><p><code>job</code></p></td>
<td></td>
</tr>
<tr class="even">
<td><p><code>LimitRange</code></p></td>
<td><p><code>limits</code></p></td>
</tr>
<tr class="odd">
<td><p><code>node</code></p></td>
<td></td>
</tr>
<tr class="even">
<td><p><code>pod</code></p></td>
<td><p><code>po</code></p></td>
</tr>
<tr class="odd">
<td><p><code>ResourceQuota</code></p></td>
<td><p><code>quota</code></p></td>
</tr>
<tr class="even">
<td><p><code>replicationController</code></p></td>
<td><p><code>rc</code></p></td>
</tr>
<tr class="odd">
<td><p><code>replicaSet</code> (Technology Preview)</p></td>
<td><p><code>rs</code></p></td>
</tr>
<tr class="even">
<td><p><code>secrets</code></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><code>service</code></p></td>
<td><p><code>svc</code></p></td>
</tr>
<tr class="even">
<td><p><code>ServiceAccount</code></p></td>
<td><p><code>sa</code></p></td>
</tr>
<tr class="odd">
<td><p><code>persistentVolume</code></p></td>
<td><p><code>pv</code></p></td>
</tr>
<tr class="even">
<td><p><code>persistentVolumeClaim</code></p></td>
<td><p><code>pvc</code></p></td>
</tr>
</tbody>
</table>

Basic CLI Operations
====================

The following table describes basic `oc` operations and their general syntax:

types
-----

Display an introduction to some core AusNimbus concepts:

    $ oc types

login
-----

Log in to the AusNimbus server:

    $ oc login

logout
------

End the current session:

    $ oc logout

new-project
-----------

Create a new project:

    $ oc new-project <project_name>

new-app
-------

Creates a new application based on the source code in the current directory:

    $ oc new-app .

status
------

Show an overview of the current project:

    $ oc status

project
-------

Switch to another project. Run without options to display the current project. To view all projects you have access to run `oc projects`. Run without options to display the current project. To view all projects you have access to run `oc
projects`.

    $ oc project <project_name>

Application Modification CLI Operations
=======================================

get
---

Return a list of objects for the specified object type. If the optional `<object_name>` is included in the request, then the list of results is filtered by that value.

    $ oc get <object_type> [<object_name>]

describe
--------

Returns information about the specific object returned by the query. A specific `<object_name>` must be provided. The actual information that is available varies as described in object type.

    $ oc describe <object_type> <object_name>

edit
----

Edit the desired object type:

    $ oc edit <object_type>/<object_name>

Edit the desired object type with a specified text editor:

    $ OC_EDITOR="<text_editor>" oc edit <object_type>/<object_name>

Edit the desired object in a specified format (eg: JSON):

    $ oc edit <object_type>/<object_name> \
        --output-version=<object_type_version> \
        -o <object_type_format>

volume
------

Modify a volume:

    $ oc volume <object_type>/<object_name> [--option]

label
-----

Update the labels on a object:

    $ oc label <object_type> <object_name> <label>

expose
------

Look up a service and expose it as a route. There is also the ability to expose a deployment configuration, replication controller, service, or pod as a new service on a specified port. If no labels are specified, the new object will re-use the labels from the object it exposes.

If you are exposing a service, the default generator is `--generator=route/v1`. For all other cases the default is `--generator=service/v2`, which leaves the port unnamed. Generally, there is no need to set a generator with the `oc expose` command. A third generator, `--generator=service/v1`, is available with the port name default.

    $ oc expose <object_type> <object_name>

delete
------

Delete the specified object. An object configuration can also be passed in through STDIN. The `oc delete all -l <label>` operation deletes all objects matching the specified `<label>`, including the replication controller so that pods are not re-created.

    $ oc delete -f <file_path>

    $ oc delete <object_type> <object_name>

    $ oc delete <object_type> -l <label>

    $ oc delete all -l <label>

set
---

Modify a specific property of the specified object.

### set env

Sets an environment variable on a deployment configuration or a build configuration:

    $ oc set env dc/mydc VAR1=value1

### set build-secret

Sets the name of a secret on a build configuration. The secret may be an image pull or push secret or a source repository secret:

    $ oc set build-secret --source bc/mybc mysecret

Build and Deployment CLI Operations
===================================

One of the fundamental capabilities of AusNimbus is the ability to build applications into a container from source.

AusNimbus provides CLI access to inspect and manipulate deployment configurations using standard `oc` resource operations, such as `get`, `create`, and `describe`.

start-build
-----------

Manually start the build process with the specified build configuration file:

    $ oc start-build <buildconfig_name>

Manually start the build process by specifying the name of a previous build as a starting point:

    $ oc start-build --from-build=<build_name>

Manually start the build process by specifying either a configuration file or the name of a previous build and retrieve its build logs:

    $ oc start-build --from-build=<build_name> --follow

    $ oc start-build <buildconfig_name> --follow

Wait for a build to complete and exit with a non-zero return code if the build fails:

    $ oc start-build --from-build=<build_name> --wait

Set or override environment variables for the current build without changing the build configuration. Alternatively, use `-e`.

    $ oc start-build --env <var_name>=<value>

Set or override the default build log level output during the build:

    $ oc start-build --build-loglevel [0-5]

Specify the source code commit identifier the build should use; requires a build based on a Git repository:

    $ oc start-build --commit=<hash>

Re-run build with name `<build_name>`:

    $ oc start-build --from-build=<build_name>

Archive `<dir_name>` and build with it as the binary input:

    $ oc start-build --from-dir=<dir_name>

Use existing archive as the binary input; unlike `--from-file` the archive will be extracted by the builder prior to the build process:

    $ oc start-build --from-archive=<archive_name>

Use `<file_name>` as the binary input for the build. This file must be the only one in the build source. For example, ***pom.xml*** or ***Dockerfile***.

    $ oc start-build --from-file=<file_name>

Download the binary input using HTTP or HTTPS instead of reading it from the file system:

    $ oc start-build --from-file=<file_URL>

Download an archive and use its contents as the build source:

    $ oc start-build --from-archive=<archive_URL>

The path to a local source code repository to use as the binary input for a build:

    $ oc start-build --from-repo=<path_to_repo>

Specify a webhook URL for an existing build configuration to trigger:

    $ oc start-build --from-webhook=<webhook_URL>

The contents of the post-receive hook to trigger a build:

    $ oc start-build --git-post-receive=<contents>

The path to the Git repository for post-receive; defaults to the current directory:

    $ oc start-build --git-repository=<path_to_repo>

List the webhooks for the specified build configuration or build; accepts `all`, `generic`, or `github`:

    $ oc start-build --list-webhooks

deploy
------

View a deployment, or manually start, cancel, or retry a deployment:

    $ oc deploy <deploymentconfig>

rollback
--------

Perform a rollback:

    $ oc rollback <deployment_name>

new-build
---------

Create a build configuration based on the source code in the current Git repository (with a public remote) and a container image:

    $ oc new-build .

cancel-build
------------

Stop a build that is in progress:

    $ oc cancel-build <build_name>

Cancel multiple builds at the same time:

    $ oc cancel-build <build1_name> <build2_name> <build3_name>

Cancel all builds created from the build configuration:

    $ oc cancel-build bc/<buildconfig_name>

Specify the builds to be canceled:

    $ oc cancel-build bc/<buildconfig_name> --state=<state>

Example values for `state` are **new** or **pending**.

import-image
------------

Import tag and image information from an external image repository:

    $ oc import-image <image_stream>

scale
-----

Set the number of desired replicas for a replication controller or a deployment configuration to the number of specified replicas:

    $ oc scale <object_type> <object_name> --replicas=<#_of_replicas>

tag
---

Take an existing tag or image from an image stream, or a container image "pull spec", and set it as the most recent image for a tag in one or more other image streams:

    $ oc tag <current_image> <image_stream>

Advanced Commands
=================

create
------

Parse a configuration file and create one or more AusNimbus objects based on the file contents. The `-f` flag can be passed multiple times with different file or directory paths. When the flag is passed multiple times, `oc create` iterates through each one, creating the objects described in all of the indicated files. Any existing resources are ignored.

    $ oc create -f <file_or_dir_path>

replace
-------

Attempt to modify an existing object based on the contents of the specified configuration file. The `-f` flag can be passed multiple times with different file or directory paths. When the flag is passed multiple times, `oc replace` iterates through each one, updating the objects described in all of the indicated files.

    $ oc replace -f <file_or_dir_path>

process
-------

Transform a project [template](../dev_guide/templates.xml#dev-guide-templates) into a project configuration file:

    $ oc process -f <template_file_path>

run
---

Create and run a particular image, possibly replicated. By default, create a deployment configuration to manage the created container(s). You can choose to create a different resource using the `--generator` flag:

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<thead>
<tr class="header">
<th>API Resource</th>
<th><code>--generator</code> Option</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Deployment configuration</p></td>
<td><p><code>deploymentconfig/v1</code> (default)</p></td>
</tr>
<tr class="even">
<td><p>Pod</p></td>
<td><p><code>run-pod/v1</code></p></td>
</tr>
<tr class="odd">
<td><p>Replication controller</p></td>
<td><p><code>run/v1</code></p></td>
</tr>
<tr class="even">
<td><p>Deployment using <code>extensions/v1beta1</code> endpoint</p></td>
<td><p><code>deployment/v1beta1</code></p></td>
</tr>
<tr class="odd">
<td><p>Deployment using <code>apps/v1beta1</code> endpoint</p></td>
<td><p><code>deployment/apps.v1beta1</code></p></td>
</tr>
<tr class="even">
<td><p>Job</p></td>
<td><p><code>job/v1</code></p></td>
</tr>
<tr class="odd">
<td><p>Cron job</p></td>
<td><p><code>cronjob/v2alpha1</code></p></td>
</tr>
</tbody>
</table>

You can choose to run in the foreground for an interactive container execution.

    $ oc run NAME --image=<image> \
        [--generator=<resource>] \
        [--port=<port>] \
        [--replicas=<replicas>] \
        [--dry-run=<bool>] \
        [--overrides=<inline_json>] \
        [options]

patch
-----

Updates one or more fields of an object using strategic merge patch:

    $ oc patch <object_type> <object_name> -p <changes>

The &lt;changes&gt; is a JSON or YAML expression containing the new fields and the values. For example, to update the `spec.unschedulable` field of the node `node1` to the value `true`, the json expression is:

    $ oc patch node node1 -p '{"spec":{"unschedulable":true}}'

export
------

Export resources to be used elsewhere:

    $ oc export <object_type> [--options]

policy
------

Manage authorization policies:

    $ oc policy [--options]

secrets
-------

Configure secrets:

    $ oc secrets [--options] path/to/ssh_key

autoscale
---------

Setup an autoscaler for your application.

    $ oc autoscale dc/<dc_name> [--options]

Troubleshooting and Debugging CLI Operations
============================================

logs
----

Retrieve the log output for a specific build, deployment, or pod. This command works for builds, build configurations, deployment configurations, and pods.

    $ oc logs -f <pod>

exec
----

Execute a command in an already-running container. You can optionally specify a container ID, otherwise it defaults to the first container.

    $ oc exec <pod> [-c <container>] <command>

rsh
---

Open a remote shell session to a container:

    $ oc rsh <pod>

rsync
-----

Copy the contents to or from a directory in an already-running pod container. If you do not specify a container, it defaults to the first container in the pod.

To copy contents from a local directory to a directory in a pod:

    $ oc rsync <local_dir> <pod>:<pod_dir> -c <container>

To copy contents from a directory in a pod to a local directory:

    $ oc rsync <pod>:<pod_dir> <local_dir> -c <container>

port-forward
------------

Forward one or more local ports to a pod:

    $ oc port-forward <pod> <local_port>:<remote_port>

proxy
-----

Run a proxy to the Kubernetes API server:

    $ oc proxy --port=<port> --www=<static_directory>
