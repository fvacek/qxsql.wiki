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

### recchng

```
#[derive(Debug, Serialize, Deserialize, PartialEq)]
pub enum RecOp {
    Insert,
    Update,
    Delete,
}

#[derive(Debug, Serialize, Deserialize, PartialEq)]
pub struct RecChng {
    pub table: String,
    pub id: i64,
    pub record: Option<Record>,
    pub op: RecOp,
    pub issuer: Option<String>,
}
```

## Db access config
### `.app:dbAccess`
### `.app:setDbAccess`
### AccessConfig JSON
```
{
  tokens: {
      "": ["viewer"]
      "237382942347uruiwehi": ["admin"]
      "23738294ruiwehi": ["competitor", "viewer"]
      "2dfujiki": ["radio"]
  }
  roles: {
    "viewer" : {
      tables: {
        "*" : ["read"],
      }
    },
    "admin" : {
      tables: {
        "*" : ["read", "create", "update", "delete"],
      }
    },
    "competitor" : {
      tables: {
        "lateentries" : ["read", "create", "update", "delete"],
        "*" : ["read"],
      }
    },
    "radio" : {
      tables: {
        "rpunches" : ["create"],
      }
    }
  }
}
```


