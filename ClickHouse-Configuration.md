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

## Custom Users and Databases

If you wanna use a custom username and password to add more security to clickhouse (totally recommended), please add the following variables to your .env file:

```
export CLICKHOUSE_USER=""
export CLICKHOUSE_PASS=""
export CLICKHOUSE_RO_PASS=""
```

Now that we have those available, we are able to use them in variables inside the clickhouse role, following the names that the creator of the role specified on the documentation

### Custom Default Users

We are going to delete the default user and add a password to the read-only user, and also make it accessible from outside the machine:

```
clickhouse_readonly_networks:
  - ::/0
clickhouse_users_default:
  - { name: "readonly", 
      password: "{{ lookup('env', 'CLICKHOUSE_RO_PASS') }}",
      networks: "{{ clickhouse_readonly_networks }}", 
      profile: "readonly", 
      quota: "default", 
      comment: "Example of user with readonly access" }
```

### Add Custom Users

```
clickhouse_users_custom:
  - { name: "{{ lookup('env', 'CLICKHOUSE_USER') }}", 
      password: "{{ lookup('env', 'CLICKHOUSE_PASS') }}", 
      networks: "{{ clickhouse_networks_default }}", 
      profile: "default", 
      quota: "default", 
      comment: "Deploy User" }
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