A 4DFLib ready model class extends [CommonState](../blob/master/src/main/java/com/fdflib/model/state/CommonState.java). 

Lets break up the name, because there are 2 functions served by CommonState:

## Common:
There are 9 properties that children of CommonState will inherit:
![CommonState Properties](https://github.com/briangormanly/4dflib/blob/master/src/main/resources/documentation/images/CommonState-properties.png)

```
    public long rid;    // rowId, every state will have unique one, primary key for all entities
    public long id;     // entity / record id, each entity will have a unique id, which may have multiple rowIds
    public boolean cf;  // current flag, 1 = current state / 0 = history
    public boolean df;  // deleted flag, 1 = deleted state / 0 = not deleted
    public Date arsd;   // active record start date
    public Date ared;   // active record end date
    public long euid;   // edit user id
    public long esid;   // edit system id
    public long tid;    // tenant id
```
Here is a bit more detail on each:

<strong>rid: Row ID</strong> -> This is the classic auto-incrementing primary key for the row, it is actually not necessary, as the combination of id and other fields above is still a unique composite key. But I think for the sake of discussion here it is worth using the rid.

<strong>id: ID</strong> -> This is the actual numerical identifier for the entity, this is what will be used as a foreign key to represent the entity and will be the same in every row related to the same entity (the rid will be unique). Having rid and id fields in every table will likely prove to a be a huge advantage when you are migrating data from one system to another and want to maintain original id/key values for your data.

<strong>cf: Current Flag</strong> -> a Boolean value that makes separating historical and current data easier in queries. A value of 1 is current, 0 or null is not. It is not actually necessary, the same information could be gathered by looking to see if the ared is null for current or has a valid date for historical, but I believe there is real value in having it, especially when you consider the ease of querying the data.

<strong>df: Deleted Flag</strong> -> this is how you can remove mistakes and bad data from showing up in future queries.

<strong>arsd: Active Record Start Date</strong> -> Timestamp representing the time in milliseconds that the record was inserted into the table, this marks the start of the “active lifespan” or window of time in which this row is considered the current row for the entity.

<strong>ared: Active Record End Date</strong> -> Timestamp representing the time in milliseconds that the record was superseded by another row and entered “historical” status. If this value is null the row is still the current row for the entity.

<strong>euid: Edit User ID</strong> -> Foreign key to the user that inserted this row

<strong>esid: Edit System ID</strong> -> Foreign key to the system (there is a lookup table with more information on the system) that the edit user was using when they made the insert of the row. This value might represent a primary application interface for the datastore, or maybe a data-load or batch-load process.

<strong>tid: Tenant ID</strong> -> Allows 4DFLib to support multi-tenancy natively.  If your system does not have a multi-tenancy requirement, you can simply ignore this field and the overloaded methods we will discuss later in the Services to support saving and querying data by tenant.  

### User table example:
Here is a simple example of how these properties are persisted in a normal database table.
![User Exapmle extending CommonState](https://github.com/briangormanly/4dflib/blob/master/src/main/resources/documentation/images/CommonState-example-data.png)

Note


## State:

