# Listing 4-1 (continued)

```
{
    Movie m = getMovie(movies);
    String msg = Integer.toString(m.year);
    msg += "\n" + m.title;
    msg += " (" + m.format + " " + m.price + ")";
    System.out.println(msg);
}
catch (SQLException e)
{
    System.out.println(e.getMessage());
}
}
```

```
private static ResultSet getMovies()
{
    Connection con = getConnection();
    try
    {
        Statement s = con.createStatement();
        String select = "Select title, year, price "
            + "From movie order by year";
        ResultSet rows = s.executeQuery(select);
        return rows;
    }
    catch (SQLException e)
    {
        System.out.println(e.getMessage());
    }
    return null;
}
```

```
private static Connection getConnection()
{
    Connection con = null;
    try
    {
        Class.forName("com.mysql.jdbc.Driver");
        String url = "jdbc:mysql://localhost/Movies";
        String user = "root";
        String pw = "PassWord";
        con = DriverManager.getConnection(url, user, pw);
    }
    catch (ClassNotFoundException e)
    {
        System.out.println(e.getMessage());
        System.exit(0);
    }
    catch (SQLException e)
    {
        System.out.println(e.getMessage());
        System.exit(0);
    }
}
```