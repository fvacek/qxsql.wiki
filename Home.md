# qxsqld wiki!

App server bude bud rust nebo QE
Rust app server bude broker + app peer
Pokud bude app server QE, bude se montovat jako device do brokeru

qxsqld server namontuje adresarovou strukturu:
- qe
  - api
    - event
      - id
        - 1
          - sql
        - 2

SQL node bude mit 
  - metody
    - query
    - exec
    - transaction - list of exec calls in one transaction
  - signal
    - recchng RecordChanged s parametry:
      - schema
      - table
      - id
      - issuer - aby se dalo odfiltrovat to, co jsem poslal sam   

* Whole tree will be readable for everyone
* Write access require `api_token (42)` parameter in request

