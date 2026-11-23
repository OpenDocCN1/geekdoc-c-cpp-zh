```
return String.Format("{0} {1}", FirstName, LastName);
}
}
}
```

Adding student information to the database is done in the method `AddStudent` of the class `StudentData`. Here, an ADO.NET connection is created to connect to the SQL Server database, the `SqlCommand` object defines the SQL statement, and the command is executed by invoking `ExecuteNonQueryAsync` (code file DataLib/StudentData.cs):

```
using StudentData.SqlClient;
using System.Threading.Tasks;
using System.Transactions;

namespace Wrox.ProCSharp.Transactions
{
    public class StudentData
    {
        public async Task AddStudentAsync(Student student)
        {
            var connection = new SqlConnection(
                Properties.Settings.Default.CourseManagementConnectionString);
            await connection.OpenAsync();
            try
            {
                SqlCommand command = connection.CreateCommand();
                command.CommandText = "INSERT INTO Students " +
                    "(FirstName, LastName, Company) VALUES " +
                    "(@FirstName, @LastName, @Company)";
                command.Parameters.AddWithValue("@FirstName", student.FirstName);
                command.Parameters.AddWithValue("@LastName", student.LastName);
                command.Parameters.AddWithValue("@Company", student.Company);
                await command.ExecuteNonQueryAsync();
            }
            finally
            {
                connection.Close();
            }
        }
    }
}
```

> NOTE ADO.NET is covered in detail in Chapter 32, “Core ADO.NET.”

# TRADITIONAL TRANSACTIONS

Before `System.Transactions` was released, you could create transactions directly with ADO.NET, or you could do transactions with the help of components, attributes, and the COM+ runtime, which is covered in the namespace `System.EnterpriseServices`. Because COM+ usually is no longer used in new applications, it is not part of this book.