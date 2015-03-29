This project was born out of a frustration with the importability of the very good accounting project GnuCash. GnuCash is great software, but can only be run on one computer.  No web interface, nothing.  Also, it's written in C, which is not the most manageable language for a business application.  The goal of this project is to make an easy to use open source web API that can be used to make interfaces that can be used anywhere.

API
The API exposes a full double entry accounting system.  
The service is exposed using a REST API.

/ledgers  
Interacts with ledgers, both general ledgers and subsidiary ledgers.   
/accounts  
Interacts with accounts of all ledgers  
/journals  
Interacts with journals.  A journal can post to any accounts of its associated ledger and any other specified accounts.  Accounting entries must be made in a journal.  
/entries  
Where the rubber meets the road.  Post and view accounting entries.   
