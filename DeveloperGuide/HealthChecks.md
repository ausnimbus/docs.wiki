Health Checks
========

In software systems, components can become unhealthy due to transient issues (such as temporary connectivity loss), configuration errors, or problems with external dependencies. AusNimbus applications have a number of options to detect and handle unhealthy containers.

Container Health Checks Using Probes
====================================

A probe is a Kubernetes action that periodically performs diagnostics on a running container. Currently, two types of probes exist, each serving a different purpose:

<table>
<colgroup>
<col width="20%" />
<col width="80%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p>Liveness Probe</p></td>
<td><p>A liveness probe checks if the container in which it is configured is still running. If the liveness probe fails, the kubelet kills the container, which will be subjected to its restart policy. Set a liveness check by configuring the <code>template.spec.containers.livenessprobe</code> stanza of a pod configuration.</p></td>
</tr>
<tr class="even">
<td><p>Readiness Probe</p></td>
<td><p>A readiness probe determines if a container is ready to service requests. If the readiness probe fails a container, the endpoints controller ensures the container has its IP address removed from the endpoints of all services. A readiness probe can be used to signal to the endpoints controller that even though a container is running, it should not receive any traffic from a proxy. Set a readiness check by configuring the <code>template.spec.containers.readinessprobe</code> stanza of a pod configuration.</p></td>
</tr>
</tbody>
</table>

The exact timing of a probe is controlled by two fields, both expressed in units of seconds:

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<thead>
<tr class="header">
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><code>initialDelaySeconds</code></p></td>
<td><p>How long to wait after the container starts to begin the probe.</p></td>
</tr>
<tr class="even">
<td><p><code>timeoutSeconds</code></p></td>
<td><p>How long to wait for the probe to finish (default: <code>1</code>). If this time is exceeded, AusNimbus considers the probe to have failed.</p></td>
</tr>
</tbody>
</table>

Both probes can be configured in three ways:

**HTTP Checks**

The kubelet uses a web hook to determine the healthiness of the container. The check is deemed successful if the HTTP response code is between 200 and 399. The following is an example of a readiness check using the HTTP checks method:

    ...
    readinessProbe:
      httpGet:
        path: /healthz
        port: 8080
      initialDelaySeconds: 15
      timeoutSeconds: 1
    ...

A HTTP check is ideal for applications that return HTTP status codes when completely initialized.

**Container Execution Checks**

The kubelet executes a command inside the container. Exiting the check with status 0 is considered a success. The following is an example of a liveness check using the container execution method:

    ...
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/health
      initialDelaySeconds: 15
      timeoutSeconds: 1
    ...

**TCP Socket Checks**

The kubelet attempts to open a socket to the container. The container is only considered healthy if the check can establish a connection. The following is an example of a liveness check using the TCP socket check method:

    ...
    livenessProbe:
      tcpSocket:
        port: 8080
      initialDelaySeconds: 15
      timeoutSeconds: 1
    ...

A TCP socket check is ideal for applications that do not start listening until initialization is complete.

For more information on health checks, see the [Kubernetes documentation](http://kubernetes.io/docs/user-guide/walkthrough/k8s201/#health-checking).
