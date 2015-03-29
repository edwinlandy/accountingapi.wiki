API
The API exposes a full double entry accounting system.


The service is exposed using a REST API, signed with a secret key.

/ledgers
Interacts with ledgers, both general ledgers and subsidiary ledgers. 
/accounts
Interacts with accounts of all ledgers
/journals
Interacts with journals.  A journal can post to any accounts of the associated ledger and any other accounts listed in its properties
/entries
Accounting double entry APIs