# Introduction
##### Pagipy is an easy-to-use pagination tool that requires no backend experience at all! It's completely coded in PHP and can be easily modified.


# Parameters
##### Paigpy takes in 5 parameters, two of them are required and the other three are optional.

### Query (Required)
##### The query parameter takes in an SQL query so it can determine the number of results in the table and thus the number of pages needed.
##### Example:

```
$query = 'SELECT * FROM users';
```


### Con (Required)
##### The con parameter takes in an SQL connection so that it can connect to the database and run the SQL query.
##### Example:

```
$dbhost = "localhost";
$dbuser = "root";
$dbpass = "1234";
$dbname = "pagipy";

$con = mysqli_connect($dbhost, $dbuser, $dbpass, $dbname);
```


### Alias (Optional)
##### The alias parameter is the name of the parameter used in the GET request. If this is not set then the default alias will be chosen which is `page` So for an example request we have the URL, `https://example.com?id=52`
##### Example:

```
$alias = 'id';
```

### Base Page (Optional)
##### The Base Page parameter is the name of the page that the paginator buttons should link to, so if you're currently in `https://example.com` and you want the button to direct to `https://example.com/test`, the Base Page would be `test`. The default Base Page is at the root of where the function is called.
##### Example:

```
$basePage = 'test';
```

### Rows (Optional)
##### The Rows parameter is the number of Rows that you will be displaying on your table per page. The default number of Rows is 15.
##### Example:

```
$rows = 15;
```

# Examples

### Default Settings
```
// database information
$dbhost = "localhost";
$dbuser = "root";
$dbpass = "1234";
$dbname = "pagipy";

// initiate database connection
$con = mysqli_connect($dbhost, $dbuser, $dbpass, $dbname);

// SQL query
$query = 'SELECT * FROM users';

// Print out pagination
echo pagination($query = "SELECT * FROM log", $con = $con);
```

### Custom Alias
```
// database information
$dbhost = "localhost";
$dbuser = "root";
$dbpass = "1234";
$dbname = "pagipy";

// initiate database connection
$con = mysqli_connect($dbhost, $dbuser, $dbpass, $dbname);

// SQL query
$query = 'SELECT * FROM users';

// Print out pagination
echo pagination($query = "SELECT * FROM log", $con = $con, $alias = 'id');
```

### Custom Base Page
```
// database information
$dbhost = "localhost";
$dbuser = "root";
$dbpass = "1234";
$dbname = "pagipy";

// initiate database connection
$con = mysqli_connect($dbhost, $dbuser, $dbpass, $dbname);

// SQL query
$query = 'SELECT * FROM users';

// Print out pagination
echo pagination($query = "SELECT * FROM log", $con = $con, $basePage = 'test');
```

### Custom Rows
```
// database information
$dbhost = "localhost";
$dbuser = "root";
$dbpass = "1234";
$dbname = "pagipy";

// initiate database connection
$con = mysqli_connect($dbhost, $dbuser, $dbpass, $dbname);

// SQL query
$query = 'SELECT * FROM users';

// Print out pagination
echo pagination($query = "SELECT * FROM log", $con = $con, $rows = 20);
```

# Support
##### If you need help with Pagipy please feel free to message on Twitter [@alnusif2003](https://twitter.com/alnusif2003).