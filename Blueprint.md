vCloud Air Blueprint Management with vca-cli
--------------------------------------------

*This is currently under development*

This section describes the blueprint service operations available through **vca-cli**

###Manage Blueprints

    $ vca blueprint --help
    
    Usage: vca blueprint [OPTIONS] [list | info | upload | delete]
    
    Operations with Blueprints
    
    Options:
    -b, --blueprint <blueprint_id>  Name of the blueprint to create
    -f, --file <blueprint_file>     Local file name of the blueprint (TOSCA
                                  YAML)
    -h, --help                      Show this message and exit.

####List

Command for listing all uploaded blueprints:

    $ vca blueprint list
    
    no blueprints found

#### Upload

A blueprint can be uploaded by specifying the location of the blueprint. 

    $ vca blueprint upload --blueprint hellow --file ~/vca/tosca-blueprints/helloworld/blueprint.yaml
    
    successfully uploaded blueprint '95e04439-7dcc-42e3-90ec-36ef2e4b0757_hellow'

#### Delete

A blueprint can be deleted as follow:

    $ vca blueprint delete --blueprint hellow
    
    successfully deleted blueprint 'hellow'

### Manage Deployments

    $ vca deployment --help
    
    Usage: vca deployment [OPTIONS] [list | info | create | delete | execute | cancel]
    Operations with Deployments
    
    Options:
      -w, --workflow <workflow_id>    Workflow Id
      -d, --deployment <deployment_id>
                                  Deployment Id
      -b, --blueprint <blueprint_id>  Blueprint Id
      -f, --file <input_file>         Local file with the input values for the
                                  deployment (YAML)
      -s, --show-events               Show events
      -h, --help                      Show this message and exit.

#### Create Deployment

To create a deployment for a blueprint, use the command shown in the example:

    $ vca deployment create --blueprint hellow --deployment hellowdep --file ~/vca/tosca-blueprints/helloworld/my-input-values.yaml
    
    successfully created deployment 'hellowdep'

To list all the deployments, use `list` command

    $ vca deployment list
    
    deployments:
    | Blueprint Id   | Deployment Id   | Created             |
    |----------------+-----------------+---------------------|
    | hellowdep      | hellowdep       | 2015-06-15 18:21:11 |

The `info` subcommand can be used to display detailed information:

    $ vca deployment info --deployment hellowdep
    
    Deployment information:
    | Blueprint Id   | Deployment Id   | Created             | Workflows                                          |
    |----------------+-----------------+---------------------+----------------------------------------------------|
    | hellowdep      | hellowdep       | 2015-06-15 18:21:11 | execute_operation, scale, heal, install, uninstall |
    Workflow executions for deployment 'hellowdep'
    | Workflow                      | Created             | Status     | Id                                   |
    |-------------------------------+---------------------+------------+--------------------------------------|
    | create_deployment_environment | 2015-06-15 18:21:11 | started | cbf5a25c-0fd8-45ac-aa0a-53e3a1ac0f56 |

Install the workflow, as per the example shown below:

    $ vca deployment execute --deployment hellowdep --workflow install --show-events
    
    Workflow execution 'f4265ee5-2988-4ee7-91d9-42129c84995a' for deployment '95e04439-7dcc-42e3-90ec-36ef2e4b0757_hellowdep'
    | Workflow   | Created             | Status   | Message   |
    |------------+---------------------+----------+-----------|
    | install    | 2015-06-15 18:40:22 | pending  |           |

    $ vca deployment info --deployment hellowdep
    
    Deployment information:
    | Blueprint Id   | Deployment Id   | Created             | Workflows                                          |
    |----------------+-----------------+---------------------+----------------------------------------------------|
    | hellowdep      | hellowdep       | 2015-06-15 18:21:11 | execute_operation, scale, heal, install, uninstall |
    Workflow executions for deployment 'hellowdep'
    | Workflow                      | Created             | Status     | Id                                   |
    |-------------------------------+---------------------+------------+--------------------------------------|
    | create_deployment_environment | 2015-06-15 18:21:11 | terminated | cbf5a25c-0fd8-45ac-aa0a-53e3a1ac0f56 |
    | install                       | 2015-06-15 20:18:23 | started    | ad4a19e4-d517-4dcd-8472-75606e557098 |

    $ vca vm &&  vca nat
    
    Available VMs in 'Anshima VDC' for 'default' profile:
    | VM     | vApp   | Status     | IPs           | Networks               |   vCPUs |   Memory (GB) | CD/DVD   | OS                    | Owner               |
    |--------+--------+------------+---------------+------------------------+---------+---------------+----------+-----------------------+---------------------|
    | hellow | hellow | Powered on | 192.168.109.2 | default-routed-network |       3 |             2 | []       | Ubuntu Linux (64-bit) | anshimag@vmware.com |
    NAT rules
    |   Rule Id | Enabled   | Type   | Original IP      | Original Port   | Translated IP   | Translated Port   | Protocol   | Applied On             |
    |-----------+-----------+--------+------------------+-----------------+-----------------+-------------------+------------+------------------------|
    |     65537 | True      | SNAT   | 192.168.109.0/24 | any             | 92.246.242.37   | any               | any        | d11p16v3-ext           |
    |     65538 | True      | DNAT   | 92.246.242.37    | 22              | 192.168.109.2   | 22                | tcp        | d11p16v3-ext           |
    |     65539 | True      | SNAT   | 192.168.109.1    | any             | 92.246.242.37   | any               | any        | default-routed-network |

#### Uninstall Workflow

To tear down the application, execute the `uninstall` workflow of the deployment:

    $ vca deployment execute --deployment hellowdep --workflow uninstall --show-events
    
    | Workflow   | Created             | Status   | Message   |
    |------------+---------------------+----------+-----------|
    | uninstall  | 2015-06-15 20:26:35 | pending  |           |

#### Cleaning Up

The deployment can be deleted with the `delete` subcommand:

    $ vca deployment delete --deployment hellowdep
    
    successfully deleted deployment 'hellowdep'

### Manage Events

It is possible to display the events generated during the execution of a deployment workflow. The `events` command provides that functionality:

    $ vca events --help
    
    Usage: vca events [OPTIONS] EXECUTION
    
    Operations with Events
    
    Options:
      -f, --from <from_event>  From event
      -s, --size <batch_size>  Size batch of events
      -l, --show-logs          Show logs for event
      -h, --help               Show this message and exit.

Select the workflow execution id and use the `events` command to display events for any execution:

    $ vca events 9eff5d46-2ae9-4203-879f-cbd3aa563c0d --from 10 --size 2 --show-logs
    
    Status:
    | event_type     | timestamp                    | @timestamp               |   message_code |   @version |   context                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | message                                                                         | type           |
    |----------------+------------------------------+--------------------------+----------------+------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------------+----------------|
    | workflow_stage | 2015-06-17 16:15:18.504+0000 | 2015-06-17T16:15:18.505Z |                |          1 | {u'deployment_id': u'95e04439-7dcc-42e3-90ec-36ef2e4b0757_hellow1', u'workflow_id': u'create_deployment_environment', u'execution_id': u'9eff5d46-2ae9-4203-879f-cbd3aa563c0d', u'blueprint_id': u'95e04439-7dcc-42e3-90ec-36ef2e4b0757_hellow'}                                                                                                                                                                                                                                                                    | {u'text': u'Installing deployment operations plugins', u'arguments': None}      | cloudify_event |
    | sending_task   | 2015-06-17 16:15:18.592+0000 | 2015-06-17T16:15:18.594Z |                |          1 | {u'deployment_id': u'95e04439-7dcc-42e3-90ec-36ef2e4b0757_hellow1', u'operation': None, u'task_id': u'6cca2ddb-5361-453e-815b-ddeaa3f2c8f8', u'plugin': None, u'blueprint_id': u'95e04439-7dcc-42e3-90ec-36ef2e4b0757_hellow', u'task_target': u'95e04439-7dcc-42e3-90ec-36ef2e4b0757_hellow1', u'workflow_id': u'create_deployment_environment', u'task_name': u'plugin_installer.tasks.install', u'task_current_retries': 0, u'task_total_retries': -1, u'execution_id': u'9eff5d46-2ae9-4203-879f-cbd3aa563c0d'} | {u'text': u"Sending task 'plugin_installer.tasks.install'", u'arguments': None} | cloudify_event |
    Total events: 31