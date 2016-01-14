
grant ACL access right to the target dispatchers
-------------------------------------------------

* call dbms_network_acl_admin [11.2][dbms_network_acl_admin 11.2] [12.1][dbms_network_acl_admin 12.1] in trigger of server_control_t to implement it
* check [DBA_NETWORK_ACLS 11.2][] and [DBA_NETWORK_ACL_PRIVILEGES 11.2][] to ensure you have the right to connect to noradle-dispatcher

### check network ACLs

```sql
select a.res.getclobval() from resource_view a where equals_path(res, '/sys/acls/noradle.xml') > 0; -- in 11g, not 12c
select * from dba_network_acls;
select * from dba_network_acl_privileges;
```

```text
HOST          LOWER_PORT             UPPER_PORT        ACL  ACLID  ACL_OWNER
*             /sys/acls/noradle.xml  000000008000273A  SYS
60.29.143.50  /sys/acls/noradle.xml  000000008000273A  SYS
127.0.0.1     /sys/acls/noradle.xml  000000008000273A  SYS

ACL                    ACLID             PRINCIPAL  PRIVILEGE  IS_GRANT  INVERT  START_DATE  END_DATE  ACL_OWNER
/sys/acls/noradle.xml  000000008000273A  PSP1       connect    true      false   SYS
```

grant network ACL right
------------------------

By default, install noradle-oracle-server sql install script will set PSP db user access right to any address,
but if it's too open for security, you can grant PSP db user access right to just the listening addresses of the noradle-dispatchers the db want to connect to, as configured in table [server_control_t][].
I just consider that noradle-oracle-server will do it automatically, as the following 2 methods

* as DML of [server_control_t][], a trigger will grant/revoke access right to the target address of the record
* as a server process started, [framework.listen][] will grant access right when ACL error is captured

  [dbms_network_acl_admin 11.2]: https://docs.oracle.com/cd/E11882_01/appdev.112/e40758/d_networkacl_adm.htm#ARPLS148
  [dbms_network_acl_admin 12.1]: https://docs.oracle.com/database/121/ARPLS/d_networkacl_adm.htm#ARPLS148
  [DBA_NETWORK_ACLS 11.2]: https://docs.oracle.com/cd/E11882_01/server.112/e40402/statviews_4153.htm#REFRN23711
  [DBA_NETWORK_ACL_PRIVILEGES 11.2]: https://docs.oracle.com/cd/E11882_01/server.112/e40402/statviews_4152.htm#REFRN23712
  [server_control_t]: /noradle/noradle-oracle-server/blob/master/psp/server_control_t.tab