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
## Db config
### `.app:dbConfig`
### `.app:setDbConfig`
### DbConfig JSON
```
{
  tableAccess: {
    "api-token" : {
      "*" : {rights: ["read", "create", "update", "delete"]},
    },
    "secret-token1" : {
      "lateentries" : {rights: ["read", "create", "update", "delete"]},
      "*" : {rights: ["read"]},
    },
    "secret-token2" : {
      "rpunches" : {rights: ["create"]},
      "*" : {rights: ["read"]},
    }
  }
}
```


