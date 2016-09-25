In order to make any software of this nature work, the plumbing of accessing the datastore needs to be standardized and reusable. If developers have to write code through all the layers from persistence, through data access, cache, service, controller and view every time a new data object is added to the model, chaos ensues. Code becomes very un-standard and bugs appear more frequently, not to mention the inefficacy of doing so. For there to be real value behind this proposition, core layers need to be abstracted away. To achieve this here, we will be using a Data Access layer that contains only 3 methods.   Methods to select, insert and update to the datastore. The Implementation to make this work followings the methods defined in the CorePersistenceImpl interface:

````
public interface CorePersistenceImpl {
    <S extends CommonState> List<S> selectQuery
        (Class c, List<String> select, List<WhereClause> where);
    <S> void insert(Class<S> entityState, S state);
    <S> void update(Class<S> c, S state);
}
````

The Type Parameter S (standing for State) represents the Data Type that we will be working with, which is our State extending CommonState, again UserState in our example. We will look at the WhereClause class in more detail in a little while, but it is just a way to manage a database agnostic way of passing query parameters.

Here is a bit of the implementation of selectQuery written in a class called CoreMySqlQueries that manages the implementation of the CorePersistenceImpl for querying a MySQL database. Note that additional implementations can be created for connecting to other databases. This can be generally applied to all relational databases such as Oracle, Microsoft SQL, etc, and while it can also be applied to NoSQL datastores such as Cassandra or MongoDB, I will not be concentrating on that approach here.

````
/**
 * General select Query to retrieve all information for passed entity, can be used to return specified
 * data from any table. It looks to the class for datatype information and matches each table field returned
 * to the EntityState object by name. If specific select statements are made they only the corresponding object
 * members will return with data. If the select parameter is null, all memebers will be returned.
 *
 * Table to query is determined by passing in the corresponding model class. (ex. MyObjectModel.class)
 * Where clauses are passed as an List of Where objects which contain the key (or name), the value to check
 * against, and the type of Conditional (applied between clauses if there is more then one, AND is the default).
 *
 * Example sql statement that would be generated for the following class: User.class
 * and where: {[firstName, Larry], [lastName, Smith, AND]} would be:
 *     SELECT * FROM User where firstName = 'Larry' AND lastName = 'Smith';
 *
 * @param c
 * @param where
 * @param <S>
 * @return
 */
public <S extends CommonState> List<S> selectQuery
    (Class c, List<String> select, List<WhereClause> where) {
    // start the sql statement
    String sql = "select";
    if(select != null) {
        int selectCount = 0;
        for(String selectItem: select) {
            sql += " " + selectItem;
            selectCount++;
            if (selectCount < select.size()) sql += ",";
        }
    }
    else {
        sql += " *";
    }
    sql += " from " + c.getSimpleName();
    sql += parseWhere(where);
    sql += ";";
    System.out.println("select sql: " + sql);
    List<S> everything = new ArrayList<S>();
    MySqlConnection.getInstance().connect();
    PreparedStatement ps;
    ResultSet rs;
    try {
        ps = MySqlConnection.getInstance().getSession().prepareStatement(sql);
        if(ps != null) {
            rs = ps.executeQuery();
            while (rs.next ()) {
                // create a new object of type passed
                Object thisObject = c.newInstance();
                for(Field field: c.getFields()) {
                    // check the datatype of the field to apply the correct method to
                    // retrieve the data on the resultset
                    if(field.getType() == String.class) {
                        try {
                            field.setAccessible(true);
                            field.set(thisObject, rs.getString(field.getName()));
                        } catch (SQLException e) {
                            e.printStackTrace();
                        }
                    }   
                    if(field.getType() == int.class || 
                        field.getType() == Integer.class) {
                        try {
                            field.setAccessible(true);
                            field.set(thisObject, rs.getInt(field.getName()));
                        } catch (SQLException e) {
                            e.printStackTrace();
                        }
                    }
                    if(field.getType() == long.class || 
                        field.getType() == Long.class) {
                        try {
                            field.setAccessible(true);
                            field.set(thisObject, rs.getLong(field.getName()));
                        } catch (SQLException e) {
                            e.printStackTrace();
                        }
                    }
                    if(field.getType() == double.class || 
                        field.getType() == Double.class) {
                        try {
                            field.setAccessible(true);
                            field.set(thisObject, rs.getDouble(field.getName()));
                        } catch (SQLException e) {
                            e.printStackTrace();
                        }
                    }
                    if(field.getType() == int.class || 
                        field.getType() == Integer.class) {
                        try {
                            field.setAccessible(true);
                            field.set(thisObject, rs.getInt(field.getName()));
                        } catch (SQLException e) {
                            e.printStackTrace();
                        }
                    }
                    if(field.getType() == Date.class) {
                        try {
                            field.setAccessible(true);
                            field.set(thisObject, rs.getDate(field.getName()));
                        } catch (SQLException e) {
                            e.printStackTrace();
                        }
                    }
                    if(field.getType() == boolean.class) {
                        try {
                            field.setAccessible(true);
                            field.set(thisObject, rs.getBoolean(field.getName()));
                        } catch (SQLException e) {
                            e.printStackTrace();
                        }
                    }
                }
                S thisUserStateTest = (S) thisObject;
                everything.add(thisUserStateTest);
            }   
        }
    } catch (SQLException e) {
        e.printStackTrace(); 
    } catch (Exception ex) {
        ex.printStackTrace();
    }
    finally {
        rs = null;
        ps = null;
        // close the connection
        MySqlConnection.getInstance().close();
    }
    return everything;
}
````

This method takes a Class which represents the State we are working with that extends CommonState, a List for specific select statements (but will default to “select *” if none are passed) and a List of WhereClause objects that allow the programmer to define a query in the following way:

````
// create the where statement for the query
List<WhereClause> whereStatement = new ArrayList<>();
// check that deleted records are not returned
WhereClause whereDf = new WhereClause();
whereDf.name = "df";
whereDf.operator = WhereClause.Operators.NOT_EQUAL;
whereDf.value = "1";
whereDf.valueDataType = Integer.class;
whereStatement.add(whereDf);
// do the query
List<UserState> returnedStates = 
    SisPersistence.getInstance().selectQuery(UserState.class, null, whereStatement);
````

This Query simply queries all entities (ignoring ones where the deleted flag is set) and equates to the following SQL ``statement: select * from UserState where df <> 1;``

An example query adding a select statement with nothing in the where this gets the max id number recorded in the database table:

````
List<String> select = new ArrayList<>();
String maxId = "max(id) as id";
select.add(maxId);
List<S> returnedStates = SisPersistence.getInstance().selectQuery(entityState, select, null);
````
This code create the following SQL statement: select max(id) as id from UserState;

In the same fashion, the insert and update methods of the CorePersistenceImpl implementation take a state and use reflection to determine data types, table and field names and build SQL statements.

````
public <S> void insert(Class<S> c, S state) {
    // Start the sql statement
    String sql = "insert into " + c.getSimpleName() + " (";
    int fieldCounter = 0;
    for(Field field: c.getFields()) {
        fieldCounter++;
        if(!field.getName().equals("rid")) {
            sql += " " + field.getName();
            if (c.getFields().length > fieldCounter) sql += ",";
        }
    }
    sql += " ) values (";
    int fieldCounter2 = 0;
    for(Field field: c.getFields()) {
        try {
            if(field.getType() == String.class) {
                sql += " '" + field.get(state) + "'";
            }
                …        
        } catch (IllegalAccessException e) {
            e.printStackTrace();
        }
        fieldCounter2++;
        if(c.getFields().length > fieldCounter2 && !field.getName().equals("rid")) sql += ",";
    }
}
````

I know that there are a lot of implementation details missing in these examples, I am working towards creating a working example that can be shared, but the Data Access layer itself is not that unique or mature, there are plenty of other tools out there that accomplish this particular task. The important thing here is that the presence of this layer and it’s ability to carry out operations on data entities without having to know there DataType and contents explicitly to generate queries is the key. As an added benefit you have also gained the ability to abstract out the actual database you are using, requiring only that you write an implementation for each database you which to make available and instantiating the proper one at runtime.

Now we have all the pieces in place to build the common services layer that all application code whether native to the same core application, in a external module, or accessing as a remote service will utilize. And all data object types created get for free (no implementation required).