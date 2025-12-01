## Indexes are special lookup tables that the database search engine can use to speed up data retrieval. These indexes can be single column or composite index (Multi column).
## In Oracle Database, there are several types of indexes that serve different purposes and can be used to optimize various types of queries. The main types of indexes in Oracle Database are:

# [[[ B-Tree, Bitmap, Joined, Partitioned, Clustered and Non-Clustered  ]]] 

1. B-Tree Indexes:(Balanced Tree)These are the most common type of index in Oracle. B-Tree indexes are suitable for equality and range queries and are efficient for columns with high cardinality (many distinct values, such as primary keys). (By default, Oracle Database creates B-tree indexes.)

2. Bitmap Indexes: Bitmap indexes are used for columns with low cardinality (few distinct values) and are particularly useful for decision support systems. They work by creating a bitmap for each distinct value, and each bit in the bitmap corresponds to a row in the table. The bits are set to 1 if the corresponding row contains the associated value and 0 otherwise.

3. Function-Based Indexes: These indexes are created on the result of applying a function or expression to one or more columns. They are useful for speeding up queries involving computed or transformed data.

4. Reverse Key Indexes: Reverse key indexes reverse the bytes of the index key, which can help distribute insertions evenly across leaf nodes. They are primarily used in high-concurrency OLTP environments to reduce contention.

5. Clustered Indexes (Index-Organized Tables): In Oracle, a table can be organized as an index, where the data rows themselves are stored in the index structure. This is known as an Index-Organized Table (IOT), and it effectively acts as a clustered index.

6. Domain Indexes: Domain indexes are used for complex data types, such as text or spatial data. They allow you to create custom indexing methods tailored to specific data types.

7. Bitmap Join Indexes: These indexes are used to improve the performance of joins in data warehousing scenarios. They use bitmaps to precompute the results of joins between fact and dimension tables.

8. Global and Local Indexes: Indexes can be classified as global or local based on their scope. Global indexes cover all partitions of a table, while local indexes are specific to a single partition.

9. Partitioned Indexes: Partitioned tables can have partitioned indexes, where each partition of the index corresponds to a partition of the table. This can improve query performance on partitioned tables.

10. Bitmap Domain Indexes: These are specialized indexes used for domain indexes on columns with low cardinality, particularly in text data.
Each type of index in Oracle is designed to address specific use cases and optimize different types of queries. The choice of which index to use depends on factors like the nature of the data, the types of queries being run, and the overall database design.


Example with syntax :- 

1. **B-Tree Index:**
   - B-Tree indexes are the most common type.
   - Example: Creating a B-Tree index on the "employee_id" column of an "employees" table:

   ```sql
   CREATE INDEX emp_id_index ON employees(employee_id);
   ```

2. **Bitmap Index:**
   - Bitmap indexes are useful for low cardinality columns.
   - Example: Creating a bitmap index on the "gender" column of a "customers" table:

   ```sql
   CREATE BITMAP INDEX gender_index ON customers(gender);
   ```

3. **Function-Based Index:**
   - Function-based indexes allow indexing on expressions.
   - Example: Creating a function-based index on the lowercase "email" column of a "users" table:

   ```sql
   CREATE INDEX email_lowercase_index ON users(LOWER(email));
   ```

4. **Reverse Key Index:**
   - Reverse key indexes can be helpful in high-concurrency environments.
   - Example: Creating a reverse key index on the "order_number" column of an "orders" table:

   ```sql
   CREATE INDEX order_number_rev_index ON orders(order_number) REVERSE;
   ```

5. ** Index-Organized Table - IOT (Clustered Index):**
   - In Oracle, a table can be organized as an index.
   - Example: Creating an IOT for an "employee" table:

   ```sql
   CREATE TABLE employee_iot (
       employee_id NUMBER PRIMARY KEY,
       employee_name VARCHAR2(50)
   ) ORGANIZATION INDEX;
   ```

6. **Domain Index:**
   - Domain indexes are used for complex data types.
   - Example: Creating a domain index for a text column with a custom text indexing method:

   ```sql
   CREATE INDEX text_index ON text_table(text_column)
   INDEXTYPE IS CTXSYS.CONTEXT
   PARAMETERS ('SYNC (ON COMMIT)');
   ```

7. **Bitmap Join Index:**
   - Bitmap join indexes optimize joins in data warehousing.
   - Example: Creating a bitmap join index on a "sales_fact" table joining with "time_dim" and "product_dim" tables:

   ```sql
   CREATE BITMAP JOIN INDEX sales_fact_bj_index
   ON sales_fact(time_dim_id, product_dim_id)
   FROM time_dim, product_dim;
   ```

8. **Global and Local Index:**
   - Global indexes cover all partitions, while local indexes are specific to a single partition.
   - Example: Creating a global and local index on a partitioned table:

   ```sql
   CREATE INDEX global_idx ON partitioned_table(column);
   CREATE INDEX local_idx ON partitioned_table(column) LOCAL;
   ```

9. **Partitioned Index:**
   - Partitioned tables can have partitioned indexes.
   - Example: Creating a partitioned index on a partitioned table:

   ```sql
   CREATE INDEX partitioned_idx ON partitioned_table(column)
   LOCAL (PARTITION partition_1, PARTITION partition_2);
   ```

10. **Bitmap Domain Index:**
    - Bitmap domain indexes are specialized for low cardinality columns.
    - Example: Creating a bitmap domain index on a "status" column with custom domain values:

    ```sql
    CREATE BITMAP DOMAIN INDEX status_bitmap_idx
    ON orders(status) DOMAIN ('Shipped', 'Pending', 'Cancelled');
    ```
===========================================================================


# Difference between Clustered and Non Clustered index:-

• Clustered Index → the table itself (data stored in sorted order of the key).
• Clustered Index → The actual table rows are physically stored (sorted) in the order of the index key.

• Non-Clustered Index → separate structure pointing to table rows.
• Non-Clustered Index → The table rows remain unsorted, and the index is a separate structure that just stores sorted keys with pointers to the actual rows.
===========================================================================

