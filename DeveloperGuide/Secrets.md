Using Secrets
=============

This topic discusses important properties of secrets and provides an overview on how developers can use them.

The `Secret` object type provides a mechanism to hold sensitive information such as passwords, AusNimbus client configuration files, private source repository credentials, and so on. Secrets decouple sensitive content from the pods. You can mount secrets into containers using a volume plug-in or the system can use secrets to perform actions on behalf of a pod.

``` yaml
apiVersion: v1
kind: Secret
metadata:
  name: test-secret
  namespace: my-namespace
data:
  username: dmFsdWUtMQ0K
  password: dmFsdWUtMg0KDQo=
stringData:
  hostname: myapp.mydomain.com
```

-   The allowable format for the keys in the `data` field must meet the guidelines in the **DNS\_SUBDOMAIN** value in [the Kubernetes identifiers glossary](https://github.com/GoogleCloudPlatform/kubernetes/blob/v1.0.0/docs/design/identifiers.md).

-   The value associated with keys in the the `data` map must be base64 encoded.

-   Entries in the `stringData` map will have their values converted to base64 and the entry will then be moved to the `data` map automatically. This field is write-only; the value will only be returned via the `data` field.

-   The value associated with keys in the the `stringData` map is made up of plain text strings.

Properties of Secrets
---------------------

Key properties include:

-   Secret data can be referenced independently from its definition.

-   Secret data volumes are backed by temporary file-storage facilities (tmpfs) and never come to rest on a node.

-   Secret data can be shared within a namespace.

Creating Secrets
----------------

You must create a secret before creating the pods that depend on that secret.

When creating secrets:

-   Create a secret object with secret data.

-   Update the pod’s service account to allow the reference to the secret.

-   Create a pod, which consumes the secret as an environment variable or as a file (using a `secret` volume).

You can use the create command to create a secret object from a JSON or YAML file:

    $ oc create -f <filename>

Updating Secrets
----------------

When you modify the value of a secret, the value (used by an already running pod) will not dynamically change. To change a secret, you must delete the original pod and create a new pod (perhaps with an identical PodSpec).

Updating a secret follows the same workflow as deploying a new container image. You can use the `kubectl rolling-update` command.

The `resourceVersion` value in a secret is not specified when it is referenced. Therefore, if a secret is updated at the same time as pods are starting, then the version of the secret will be used for the pod will not be defined.

> **Note**
>
> Currently, it is not possible to check the resource version of a secret object that was used when a pod was created. It is planned that pods will report this information, so that a controller could restart ones using a old `resourceVersion`. In the interim, do not update the data of existing secrets, but create new ones with distinct names.

Secret Data Keys
----------------

Secret keys must be in a DNS subdomain.

Examples
========

``` yaml
apiVersion: v1
kind: Secret
metadata:
  name: test-secret
data:
  username: dmFsdWUtMQ0K     
  password: dmFsdWUtMQ0KDQo=
stringData:
  hostname: myapp.mydomain.com
  secret.properties: |-     
    property1=valueA
    property2=valueB
```

-   File contains decoded values.

-   File contains decoded values.

-   File contains the provided string.

-   File contains the provided data.

``` yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-example-pod
spec:
  containers:
    - name: secret-test-container
      image: busybox
      command: [ "/bin/sh", "-c", "cat /etc/secret-volume/*" ]
      volumeMounts:
          # name must match the volume name below
          - name: secret-volume
            mountPath: /etc/secret-volume
            readOnly: true
  volumes:
    - name: secret-volume
      secret:
        secretName: test-secret
  restartPolicy: Never
```

``` yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-example-pod
spec:
  containers:
    - name: secret-test-container
      image: busybox
      command: [ "/bin/sh", "-c", "export" ]
      env:
        - name: TEST_SECRET_USERNAME_ENV_VAR
          valueFrom:
            secretKeyRef:
              name: test-secret
              key: username
  restartPolicy: Never
```
