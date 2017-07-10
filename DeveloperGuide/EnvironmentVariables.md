Setting and Unsetting Environment Variables
===========================================

AusNimbus provides the `oc set env` command to set or unset environment variables for objects that have a pod template, such as replication controllers or deployment configurations. It can also list environment variables in pods or any object that has a pod template. This command can also be used on `BuildConfig` objects.

List Environment Variables
==========================

To list environment variables in pods or pod templates:

    $ oc set env <object-selection> --list [<common-options>]

This example lists all environment variables for pod `p1`:

    $ oc set env pod/p1 --list

Set Environment Variables
=========================

To set environment variables in the pod templates:

    $ oc set env <object-selection> KEY_1=VAL_1 ... KEY_N=VAL_N [<set-env-options>] [<common-options>]

Set environment options:

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<thead>
<tr class="header">
<th>Option</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><code>-e, --env=&lt;KEY&gt;=&lt;VAL&gt;</code></p></td>
<td><p>Set given key value pairs of environment variables.</p></td>
</tr>
<tr class="even">
<td><p><code>--overwrite</code></p></td>
<td><p>Confirm updating existing environment variables.</p></td>
</tr>
</tbody>
</table>

In the following example, both commands modify environment variable `STORAGE` in the deployment config `registry`. The first adds, with value `/data`. The second updates, with value `/opt`.

    $ oc set env dc/registry STORAGE=/data
    $ oc set env dc/registry --overwrite STORAGE=/opt

The following example finds environment variables in the current shell whose names begin with `RAILS_` and adds them to the replication controller `r1` on the server:

    $ env | grep RAILS_ | oc set env rc/r1 -e -

The following example does not modify the replication controller defined in file `rc.json`. Instead, it writes a YAML object with updated environment `STORAGE=/local` to new file `rc.yaml`.

    $ oc set env -f rc.json STORAGE=/opt -o yaml > rc.yaml

Automatically Added Environment Variables
-----------------------------------------

<table>
<caption>Automatically Added Environment Variables</caption>
<colgroup>
<col width="100%" />
</colgroup>
<thead>
<tr class="header">
<th>Variable Name</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><code>&lt;SVCNAME&gt;_SERVICE_HOST</code></p></td>
</tr>
<tr class="even">
<td><p><code>&lt;SVCNAME&gt;_SERVICE_PORT</code></p></td>
</tr>
</tbody>
</table>

**Example Usage**

The service **DEMO** which exposes TCP port 8080 and has been allocated cluster IP address 10.0.0.11 produces the following environment variables:

    DEMO_SERVICE_PORT=8080
    MYSQL_DATABASE=root
    DEMO_PORT_8080_TCP=tcp://10.0.0.11:8080
    DEMO_SERVICE_HOST=10.0.0.11

> **Note**
>
> Use the `oc rsh` command to SSH into your container and run `oc set env` to list all available variables.

Unset Environment Variables
===========================

To unset environment variables in the pod templates:

    $ oc set env <object-selection> KEY_1- ... KEY_N- [<common-options>]

> **Important**
>
> The trailing hyphen (`-`, U+2D) is required.

This example removes environment variables `ENV1` and `ENV2` from deployment config `d1`:

    $ oc set env dc/d1 ENV1- ENV2-

This removes environment variable `ENV` from all replication controllers:

    $ oc set env rc --all ENV-

This removes environment variable `ENV` from container `c1` for replication controller `r1`:

    $ oc set env rc r1 --containers='c1' ENV-
