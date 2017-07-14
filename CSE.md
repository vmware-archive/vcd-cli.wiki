Container Service Extension
=

Create a Kubernetes cluster of 4 nodes:

``` shell
$ vcd cluster create --name dev --nodes 4
```

List available clusters:

``` shell
$ vcd cluster list

| Name   | Id                                   | Masters   | Nodes   | VMs                            | VDC   |
|--------+--------------------------------------+-----------+---------+--------------------------------+-------|
| dev    | 14709fc5-8237-49b6-a7d5-5678c90009e2 | 1         | 4       | dev-n1, dev-n2, dev-n3, dev-n4 | vdc1  |
```


Delete a cluster with the cluster id:

``` shell
$ vcd cluster delete --id 14709fc5-8237-49b6-a7d5-5678c90009e2
```
