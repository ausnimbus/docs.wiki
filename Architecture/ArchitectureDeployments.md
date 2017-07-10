Replication Controllers
=======================

A [replication controller](https://github.com/GoogleCloudPlatform/kubernetes/blob/master/docs/user-guide/replication-controller.md) ensures that a specified number of replicas of a pod are running at all times. If pods exit or are deleted, the replication controller acts to instantiate more up to the defined number. Likewise, if there are more running than desired, it deletes as many as necessary to match the defined amount.

A replication controller configuration consists of:

1.  The number of replicas desired (which can be adjusted at runtime).

2.  A pod definition to use when creating a replicated pod.

3.  A selector for identifying managed pods.

A selector is a set of labels assigned to the pods that are managed by the replication controller. These labels are included in the pod definition that the replication controller instantiates. The replication controller uses the selector to determine how many instances of the pod are already running in order to adjust as needed.

The replication controller does not perform auto-scaling based on load or traffic, as it does not track either. Rather, this would require its replica count to be adjusted by an external auto-scaler.

A replication controller is a core Kubernetes object called `ReplicationController`.

The following is an example `ReplicationController` definition:

``` yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: frontend-1
spec:
  replicas: 1  
  selector:    
    name: frontend
  template:    
    metadata:
      labels:  
        name: frontend
    spec:
      containers:
      - image: busybox
        name: helloworld
        ports:
        - containerPort: 8080
          protocol: TCP
      restartPolicy: Always
```

Jobs
====

A job is similar to a replication controller, in that its purpose is to create pods for specified reasons. The difference is that replication controllers are designed for pods that will be continuously running, whereas jobs are for one-time pods. A job tracks any successful completions and when the specified amount of completions have been reached, the job itself is completed.

The following example computes π to 2000 places, prints it out, then completes:

```yaml
    apiVersion: extensions/v1
    kind: Job
    metadata:
      name: pi
    spec:
      selector:
        matchLabels:
          app: pi
      template:
        metadata:
          name: pi
          labels:
            app: pi
        spec:
          containers:
          - name: pi
            image: perl
            command: ["perl",  "-Mbignum=bpi", "-wle", "print bpi(2000)"]
          restartPolicy: Never
```

Deployments and Deployment Configurations
=========================================

Building on replication controllers, AusNimbus adds expanded support for the software development and deployment lifecycle with the concept of deployments. In the simplest case, a deployment just creates a new replication controller and lets it start up pods. However, AusNimbus deployments also provide the ability to transition from an existing deployment of an image to a new one and also define hooks to be run before or after creating the replication controller.

The AusNimbus `DeploymentConfiguration` object defines the following details of a deployment:

1.  The elements of a `ReplicationController` definition.

2.  Triggers for creating a new deployment automatically.

3.  The strategy for transitioning between deployments.

4.  Life cycle hooks.

Each time a deployment is triggered, whether manually or automatically, a deployer pod manages the deployment (including scaling down the old replication controller, scaling up the new one, and running hooks). The deployment pod remains for an indefinite amount of time after it completes the deployment in order to retain its logs of the deployment. When a deployment is superseded by another, the previous replication controller is retained to enable easy rollback if needed.

Here is an example `DeploymentConfiguration` definition with some omissions and callouts:

``` yaml
apiVersion: v1
kind: DeploymentConfig
metadata:
  name: frontend
spec:
  replicas: 5
  selector:
    name: frontend
  template: { ... }
  triggers:
  - type: ConfigChange
  - imageChangeParams:
      automatic: true
      containerNames:
      - helloworld
      from:
        kind: ImageStreamTag
        name: busybox:latest
    type: ImageChange  
  strategy:
    type: Rolling      
```

1.  A `ConfigChange` trigger causes a new deployment to be created any time the replication controller template changes.

2.  An `ImageChange` trigger causes a new deployment to be created each time a new version of the backing image is available in the named image stream.

3.  The default `Rolling` strategy makes a downtime-free transition between deployments.
