Create a Kubernetes cluster with 4 nodes:

``` shell
$ vcd cluster create c1 --nodes 4

property    value
----------  ------------------------------------
cluster_id  f40d14ae-83df-4920-ab8a-8ba316a5fb34
name        c1
status      running
task_id     4fcd95b1-6942-4300-aa6e-6f8277420332
```

List available clusters:

``` shell
$ vcd cluster list

IP master       name      nodes  vdc
--------------  ------  -------  -----
10.150.219.66   c1            4  vdc1
10.150.221.206  c2            2  vdc2
```

Using the cluster:

```shell
# retrieve cluster config
$ vcd cluster config c1 > ~/kubeconfig.yml

# check cluster configuration
$ export KUBECONFIG=~/kubeconfig.yml

$ kubectl get nodes

# deploy kubernetes dashboard
$ kubectl create -f https://git.io/kube-dashboard

$ kubectl proxy &

$ open http://127.0.0.1:8001/ui
```


Delete a cluster:

``` shell
$ vcd cluster delete c1
```
