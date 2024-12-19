# Database schema
![databaseSchema](https://github.com/twilltheslainshepard/InkedIn/blob/main/docs/src/dataBaseSchemaRev.png)
### Collections and Documents

* The regular user's collection has two parts which is business and regular user. Each part is distinguished by the account type field. Apart from that, the collections have uniform fields which are: address, birthday, created time, display name, email, photo url, and uid. The regular user's collection is stand alone, it does not tie with other collections. 

* The user collection that is set to a  collection has two other collections that tie to it. Starting with the flash post collection which involves the user's uid since each artist can create a post which directly relates back to their uid. The same premise is applied with the artist's portfolio post collection. 

### JSON Schema
* Regular account JSON schema: [Regular Schema](https://github.com/twilltheslainshepard/InkedIn/blob/main/docs/src/JSON/userSchema.rtf)
* Business account JSON schema: [Business account Schema](https://github.com/twilltheslainshepard/InkedIn/blob/main/docs/src/JSON/businessSchema.rtf)