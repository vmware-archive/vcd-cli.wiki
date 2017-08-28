The general syntax of the `login` command is:

```shell
$ vcd login [OPTIONS] host organization user
```

Login as a tenant in a organization:

```shell
$ vcd login vcd.vmware.com org1 usr1 --password 'pa$$w0rd'
```

Login as the vCloud system administrator:

```shell
$ vcd login vcd.vmware.com System administrator --password 'pa$$w0rd'
```

Environment variables:

- `VCD_PASSWORD` login password

---

Commands:
```
vcd
  ├─ catalog
  │    ├─ create
  │    ├─ delete
  │    ├─ delete-item
  │    ├─ download
  │    ├─ info
  │    ├─ list
  │    ├─ list-items
  │    └─ upload
  ├─ cluster
  │    ├─ create
  │    ├─ delete
  │    └─ list
  ├─ help
  ├─ info
  ├─ login
  ├─ logout
  ├─ org
  │    ├─ info
  │    ├─ list
  │    └─ use
  ├─ profile
  ├─ search
  ├─ system
  │    ├─ amqp
  │    │    ├─ info
  │    │    ├─ set
  │    │    ├─ test
  │    ├─ extension
  │    │    ├─ info
  │    │    ├─ list
  │    │    ├─ register
  │    │    └─ unregister
  │    └─ info
  ├─ task
  │    ├─ info
  │    ├─ list
  │    ├─ update
  │    └─ wait
  ├─ vapp
  │    ├─ create
  │    ├─ delete
  │    ├─ info
  │    └─ list
  ├─ vdc
  │    ├─ info
  │    ├─ list
  │    └─ use
  ├─ vm
  │    ├─ list
  │    ├─ run
  │    └─ upload
  └ version
```
