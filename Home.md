# RsORM

RsORM is the PHP library. Simple and fast DB utils with no magic methods. It could be used in high load projects even with partitioning and sharding. It contains 3 basic namespaces:

* [[Driver|RsORM\Driver]] - responsible for executing queries, which was formed by ORM.
* [[Query|RsORM\Query]] - responsible for creating queries from ORM data to specified DB engine.
* [[State|RsORM\State]] - ORM package, responsible for object state management. Returns the data that prepared for usage in DB queries.