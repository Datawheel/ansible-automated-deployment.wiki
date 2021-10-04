### Default Credentials

### Enable Read Only

## Custom Users and Databases

If you wanna use a custom username and password to add more security to ClickHouse (totally recommended), please add the following variables to your .env file

```
export CLICKHOUSE_USER=""
export CLICKHOUSE_PASS=""
```

Now that we add those, we are abble to use them in the variables inside clickhouse, following the names that the creator of the role specified on the documentation

### Enable Specific User

```
clickhouse_users_custom:
  - {name: "{{lookup('env', 'CLICKHOUSE_USER')}}", password: "{{lookup('env', 'CLICKHOUSE_PASS')}}", networks: "{{ clickhouse_networks_default }}", profile: "default", quota: "default", comment: "Deploy User"}
```

*If you want, you can add more users just adding new entries to the array, and also, change the default networks for that user*

### Add Custom Databases

There's an ansible variable where you can set up all the different databases required in the project, with they own specific configuration

```
clickhouse_dbs_custom:
  - { name: test_db_1 }
  - { name: test_db_2, state: present }
  - { name: test_db_3, state: present, cluster: test_cluster }
  - { name: test_db_4, state: present, cluster: test_cluster, engine: Lazy(3600) }
```

*For more in depth explanation and available options for every variable in the role, please check the official documentation [alexeysetevoi.ansible-clickhouse](https://github.com/AlexeySetevoi/ansible-clickhouse)*