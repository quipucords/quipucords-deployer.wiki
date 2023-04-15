# Un-deploying Discovery from the local Code-Ready-Container cluster.


While one can go ahead and delete all the individual resources created for us during a deployment, the following
convenient target is provided via the makefile:

```
$ make undeploy
```

Once completed, running `oc get pods` should return nothing. After which, another deployment can be made.

Note, the makefile target painfully goes through each object type, we may simplify this by deleting objects via a selector
on objects based on app=discovery* of some some sort.
