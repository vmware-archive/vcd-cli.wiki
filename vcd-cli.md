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
