### Default Users

With the default configuration, the role creates the following users on clickhouse:

```
clickhouse_users_default:
  - { name: "default", 
      password: "", 
      networks: "{{ clickhouse_networks_default }}", 
      profile: "default", quota: "default", 
      comment: "Default user for login if user not defined" }
  - { name: "readonly", 
      password: "", 
      networks: "{{ clickhouse_networks_default }}", 
      profile: "readonly", 
      quota: "default", 
      comment: "Example of user with readonly access" }
```

With the following networks:

```
clickhouse_networks_default:
  - "::1"
  - "127.0.0.1"
```

And just allowing internal connection to the clickhouse database:

```
clickhouse_listen_host_default:
  - "::1"
  - "127.0.0.1"
```

**You don't need to add this variables to the ones used by the playbook, this are the default used by the role**

## Allow External Connections

If you wanna allow external connections to the clickhouse database, you need to add the following ansible variables:

```
clickhouse_listen_host_default:
  - ::
```

## Custom Users and Databases

If you wanna use a custom username and password to add more security to clickhouse (totally recommended), please add the following variables to your .env file:

```
export CLICKHOUSE_USER=""
export CLICKHOUSE_PASS=""
export CLICKHOUSE_RO_PASS=""
```

Now that we have set those environment variables, we are able to use them inside the clickhouse role, using variables following the names that the creator of the role specified on the documentation

### Modify Default Users

We are going to add a password to the read-only user, and also make it accessible from outside the machine:

```
clickhouse_users_default:
  - { name: "default", 
      password: "", 
      networks: "{{ clickhouse_networks_default }}", 
      profile: "default", 
      quota: "default", 
      comment: "Default user for login if user not defined" }
  - { name: "readonly", 
      password: "{{ lookup('env', 'CLICKHOUSE_RO_PASS') }}",
      networks: ["::/0"], 
      profile: "readonly", 
      quota: "default", 
      comment: "Example of user with readonly access" }
```

*Working on progress: delete the default user for security reasons*

### Add Custom Users

We will also wanna add a custom user to the database, so we are able to use them in our etl pipelines

```
clickhouse_users_custom:
  - { name: "{{ lookup('env', 'CLICKHOUSE_USER') }}", 
      password: "{{ lookup('env', 'CLICKHOUSE_PASS') }}", 
      networks: "{{ clickhouse_networks_default }}", 
      profile: "default", 
      quota: "default", 
      comment: "Deploy User" }
```

*This user is only accessible from inside the machine network, if you wanna use it from outside, edit the network entry as it follows*

```
networks: ["::/0"],
```

### Add Custom Databases

There's an ansible variable where you can set up all the different databases required in the project, with they own specific configuration:

```
clickhouse_dbs_custom:
  - { name: test_db_1 }
  - { name: test_db_2, state: present }
  - { name: test_db_3, state: present, cluster: test_cluster }
  - { name: test_db_4, state: present, cluster: test_cluster, engine: Lazy(3600) }
```

*For more in depth explanation and available options for every variable in the role, please check the official documentation [alexeysetevoi.ansible-clickhouse](https://github.com/AlexeySetevoi/ansible-clickhouse)*