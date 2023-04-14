
# Deploying Discovery to a local Code-Ready-Container cluster.

These instructions will deploy Discovery using the `developer` account on CRC (api.crc.testing:6443) and into the `discovery` namespace.

First step is to build the quipucords container image.

```
$ cd ~/projects/quipucords
$ make build-container
```

