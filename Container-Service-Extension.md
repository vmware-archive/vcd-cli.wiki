Create a Kubernetes cluster of 4 nodes:

``` shell
$ vcd cluster create --name dev --nodes 4
property    value
----------  ------------------------------------
cluster_id  f40d14ae-83df-4920-ab8a-8ba316a5fb34
name        dev
progress
status      running
task_id     4fcd95b1-6942-4300-aa6e-6f8277420332
```

List available clusters:

``` shell
$ vcd cluster list

cluster_id                            leader_endpoint      leaders  name      nodes  status
------------------------------------  -----------------  ---------  ------  -------  --------
f40d14ae-83df-4920-ab8a-8ba316a5fb34  10.150.223.234             1     dev        4  active
```


Delete a cluster with the cluster id:

``` shell
$ vcd cluster delete --id f40d14ae-83df-4920-ab8a-8ba316a5fb34
```
