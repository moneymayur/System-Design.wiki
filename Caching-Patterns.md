#1 Cached Database Queries

Whenever you do a query to your database, store the data set in cache. Hashed version of query is the cache key.

Drawback: Expiration, If data structure changes

#2 Cached Objects

Assemble data from the database and store the object created in the cache.

Do not need to flush this data object unless anything which is part of it is changed.

user sessions (never use the database!)

fully rendered blog articles

activity streams

user<->friend relationships

http://www.lecloud.net/post/9246290032/scalability-for-dummies-part-3-cache