
lab-cassandra-crud

### **🛠 Project Overview**

Title: lab cassandra crud basic

Description: 
This repository provides a basic, hands-on introduction to the fundamentals of Apache Cassandra using the Cassandra Query Language Shell (cqlsh). It guides users through the essential CRUD (Create, Read, Update, and Delete) workflow, covering tasks such as managing Keyspaces, defining table schemas, and performing data queries using CQL.

<br>

### **🛠 Prerequisites**

Before you begin, ensure you have the following installed:

1. A Cassandra Instance.

2. Cassandra Query Language Shell (cqlsh): The command-line interface used to interact with your Cassandra nodes.

3. Python 3.x: Most versions of cqlsh require Python to be installed on your local machine to run properly.


To keep your database safe, never hardcode your password in your scripts. Use environment variables instead.

1. Clone the repository
  
2. Set your Connection String
If you are using a cloud provider like Astra DB, you will typically use a Secure Connect Bundle (ZIP file) and a Client ID/Secret. If you are using a standard remote instance, store your host and credentials as environment variables:

    For Windows:
    ```powershell
    $env:CASSANDRA_HOST="127.0.0.1"
    $env:CASSANDRA_USER="your_username"
    $env:CASSANDRA_PASS="your_password"
   ```
   
    For Mac/Linux:
    ```Bash
    export CASSANDRA_HOST="127.0.0.1"
    export CASSANDRA_USER="your_username"
    export CASSANDRA_PASS="your_password"
    ```

<br>

### 🛠 **How to Practice**

### System & Metadata Queries


Shows the specific versions of the Cassandra binary, the CQL spec, and the native protocol being used
```sql
show version
```


Lists all available keyspaces (containers for tables) in the current cluster.
```sql
describe keyspaces
```


Creates a new data container with a "SimpleStrategy" (for single data centers) and sets a replication factor of 3 (copies data to 3 nodes).
```sql
CREATE KEYSPACE training  
WITH replication = {'class':'SimpleStrategy', 'replication_factor' : 3};
```

Outputs the full CREATE statement and settings for the specific "training" keyspace.
```sql
describe training
```

Updates the keyspace settings, in this case changing the strategy to "NetworkTopologyStrategy" for multi-data center support.
```sql
ALTER KEYSPACE training
WITH replication = {'class': 'NetworkTopologyStrategy'};
```

Lists all tables existing within the currently active keyspace.
```sql
describe tables
```


Sets the active context to the "training" keyspace so you don't have to type the prefix for every command.
```sql
use training;
```

Defines a new table structure with a required PRIMARY KEY (movie_id) to uniquely identify and distribute data.
```sql
CREATE TABLE movies(
movie_id int PRIMARY KEY,
movie_name text,
year_of_release int
);
```

Modifies the existing table structure by adding a new column named "genre."
```sql
ALTER TABLE movies
ADD genre text;
```

Adds a new row of data to the table for a specific movie.
```sql
INSERT into movies(movie_id, movie_name, year_of_release)
VALUES (1,'Toy Story',1995);
```

Retrieves and displays every row and column currently stored in the table.
```sql
select * from movies;
```

Adds a new row of data to the table for a specific movie.
```sql
INSERT into movies(movie_id, movie_name, year_of_release)
VALUES (2,'Jumanji',1995);

INSERT into movies(movie_id, movie_name, year_of_release)
VALUES (3,'Heat',1995);

INSERT into movies(movie_id, movie_name, year_of_release)
VALUES (4,'Scream',1995);

INSERT into movies(movie_id, movie_name, year_of_release)
VALUES (5,'Fargo',1996);
```

Performs a filtered search; in Cassandra, you must usually filter by the Primary Key for efficiency.
```sql
select movie_name from movies where movie_id = 1;
```

Modifies a specific column value for a single record identified by its ID.
```sql
UPDATE movies
SET year_of_release = 1996
WHERE movie_id = 4;
```

Removes a specific row from the table based on the Primary Key.
```sql
DELETE from movies
WHERE movie_id = 5;
```

Completely removes the table schema and its data from the keyspace.
```sql
drop table movies;
```

Permanently deletes the keyspace and all tables/data contained within it.
```sql
drop keyspace training;
```





Displays the current cqlsh server version:
```sql
drop table movies;
```
