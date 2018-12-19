SQL is good for ***complex queries***
 
Non-SQL is fast for ***simple queries***
 
SQL is good for ***multirow transactions*** (update multiple row in one attempt)
 
SQL is better choice to ensure ***data integrity*** (Define the type in advance)
 
Non-SQL good for ***changes*** (Add new column is easier)
 
Non-SQL storing data in bulk requires ***extra processing effort*** and ***more storage*** than highly organized SQL data
 
Non-SQL stores ***large volumes of data*** that often have ***little or no structure***
 
Non-SQL is ***cheaper to scale*** for real time application with millions of users
 
**Is NoSQL Faster Than SQL:**
Cameron Purdy, a former Oracle executive and a Java evangelist explains what made NoSQL type database fast compared to relational SQL based databases. According to Purdy, for ad hoc queries, joins, updates, relational databases tend to be faster than “NoSQL type databases” for most use cases.
 
“The reason that NoSQL is useful is that many applications can be built avoiding those particular use cases, and can instead focus on using a very small set of database functionality; for example, applications can perform all data access and modification using primary key-based operations in order to optimize for a NoSQL K/V store,” he noted in a post.
 
**Are NoSQL databases scalable vis -a-vis relational SQL based databases?** According to Purdy, most of the operations that one can perform on a relational (SQL) database are either impossible or impossibly-slow using a NoSQL database, and tend to get worse as the NoSQL database is scaled out. As in the above example, applications can be optimized to avoid these particular use cases and instead focus on a very small set of functionalities that does scale extremely well, by relying on features that enable partitioning, replication, and routing, he stated.
 
If releases of your application are frequent and you must deploy to multiple customers or locations, each with its own database instance, you will end up needing to execute remote database updates every time you update your database schema. Of course, this approach does push the responsibility of checking for valid data higher up the chain of responsibility in an application.
 
**Really good documentation on scalability of Non-SQL when integrity does not matter:**
https://softwareengineering.stackexchange.com/questions/194340/why-are-nosql-databases-more-scalable-than-sql
 
**References**:
https://www.newgenapps.com/blog/sql-vs-nosql-finding-the-right-dbms-for-your-project
https://www.upwork.com/hiring/data/sql-vs-nosql-databases-whats-the-difference/
https://www.analyticsindiamag.com/nosql-vs-sql-database-type-better-big-data-applications/
https://medium.com/xplenty-blog/the-sql-vs-nosql-difference-mysql-vs-mongodb-32c9980e67b2
 