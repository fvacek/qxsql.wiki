# qxsqld wiki!

## SQL API
node: `sql`
```
{METH_QUERY, MetaMethod::Flag::LargeResultHint, "[s:query,{s|i|b|t|n}:params]", "{{s:name}:fields,[[s|i|b|t|n]]:rows}", AccessLevel::Read},
{METH_EXEC, MetaMethod::Flag::None, "[s:query,{s|i|b|t|n}:params]", "{i:rows_affected,i|n:insert_id}", AccessLevel::Write},
{METH_TRANSACTION, MetaMethod::Flag::None, "[s:query,[{s|i|b|t|n}]:params]", "n", AccessLevel::Write},
{METH_LIST, MetaMethod::Flag::LargeResultHint, "{s:table,[s]|n:fields,i|n:ids_above,i|n:limit}", "[{s|i|b|t|n}]", AccessLevel::Write},
{METH_CREATE, MetaMethod::Flag::None, "{s:table,{s|i|b|t|n}:record}", "i", AccessLevel::Write},
{METH_READ, MetaMethod::Flag::None, "{s:table,i:id,{s}|n:fields}", "{s|i|b|t|n}|n", AccessLevel::Read},
{METH_UPDATE, MetaMethod::Flag::None, "{s:table,i:id,{s|i|b|t|n}:record}", "b", AccessLevel::Write},
{METH_DELETE, MetaMethod::Flag::None, "{s:table,i:id}", "b", AccessLevel::Write},
```
## Db access config
### `.app:dbAccess`
### `.app:setDbAccess`
### AccessConfig JSON
```
{
  roles: {
    "viewer" : {
      token: null
      tables: {
        "*" : ["read"],
      }
    },
    "admin" : {
      token: "237382942347uruiwehi"
      tables: {
        "*" : ["read", "create", "update", "delete"],
      }
    },
    "competitor" : {
      token: "237kjkjdkfuruiwehi"
      tables: {
        "lateentries" : ["read", "create", "update", "delete"],
        "*" : ["read"],
      }
    },
    "radio" : {
      token: "237kjkfuruiwehi"
      tables: {
        "rpunches" : ["create"],
      }
    }
  }
}
```


