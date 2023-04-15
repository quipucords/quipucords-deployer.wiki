
# Deploying Discovery to a local Code-Ready-Container cluster.

These instructions will deploy Discovery using the `developer` account on CRC (api.crc.testing:6443) and into the `discovery` namespace. Prerequisite is that the Openshift-Local (CRC) and related `oc` and `podman` or `docker` are installed.

First step is to build the quipucords container image.

```
$ cd ~/projects/quipucords
$ make build-container
```

Then Login to the CRC cluster:

```
$ cd ~/projects/discovery-deployer
$ make login-crc
```

Next step is to create the discovery namespace:

```
$ make init-ocp
``` 

Next, we need to login to the Quay registry and push the quipucord image:

```
$ make login-registry
$ make push QUAY_USER=<your_quay_userid>
```

Next step, we need to create the pull secret so OpenShift can access the registry:

```
$ make create-pull-secret QUAY_USER=<your_quay_userid> QUAY_PASSWORD=<your_quay_password> QUAY_EMAIL=<your_quay_email>
```

You can also run the script directly as follows:

```
$ ./create_pull_secret.sh <your_quay_userid> <your_quay_password> <your_quay_email>
```

Finally, deploy discovery:

```
$ make deploy QUAY_USER=<your_quay_userid>
```

You can see the deployment progress via `crc console` or simply get the pods `oc get pods`


```
$ oc get pods
NAME                                       READY   STATUS    RESTARTS   AGE
discovery-celery-worker-75ff6b7996-8wml5   1/1     Running   1          6h10m
discovery-celery-worker-75ff6b7996-rpn57   1/1     Running   1          159m
discovery-celery-worker-75ff6b7996-xhnpp   1/1     Running   1          6h10m
discovery-db-7d875d8d44-df78h              1/1     Running   1          6h18m
discovery-quipucords-786448c76b-4r9kj      1/1     Running   1          177m
discovery-redis-67b55f59f6-z9qzz           1/1     Running   1          6h31m
```

Here are some of the screen shots for the deployment discovery product:

<img width="1308" alt="Screenshot 2023-04-13 at 11 08 45 PM" src="https://user-images.githubusercontent.com/5797328/232171948-9e35e41f-112e-49cb-a862-921ad1ed1b7e.png">


<img width="1307" alt="Screenshot 2023-04-13 at 11 09 11 PM" src="https://user-images.githubusercontent.com/5797328/232171961-b615a855-e984-472b-a693-22d1895c0aaf.png">


<img width="1309" alt="Screenshot 2023-04-13 at 11 09 36 PM" src="https://user-images.githubusercontent.com/5797328/232173470-8546800a-5e05-4e7d-9d06-817be3f1cb29.png">

Accessing the discovery console (open issue):

Deploying Discovery should be via the CRC route create for discovery-server:

```
$ discovery_server="`oc get routes/discovery-server -o json | jq -r '.spec.host'`"
$ echo ${discovery-server}
discovery-server.apps-crc.testing
```

Then just open the web ui console:

```
$ open "http://${discovery_server}:8000/"
```

But somehow CRC cannot access the page, so for just I just define a port forward to the discovery-quipucords pod as follows:

```
$ pod_name=`oc get pods --selector="app=discovery-quipucords" -o json | jq -r '.items[0] | .metadata.name'`
$ oc port_forward pods/${pod_name} 8000
$ open http://localhost:8000/
```



