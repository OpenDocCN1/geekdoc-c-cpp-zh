```
using System;
using System.Data;
using System.Data.OleDb;
using System.Collections.Generic;
using System.Linq;
using System.Text;
namespace DataSetCrossTableLINQ
{
    class Program
    {
        static void Main(string[] args)
        {
            string strFaculty = "SELECT faculty_id, faculty_name FROM Faculty";
            string strCourse = "SELECT course_id, fid FROM Course";
            OleDbConnection accConnection = new OleDbConnection();
            OleDbDataAdapter facultyAdapter = new OleDbDataAdapter();
            OleDbDataAdapter courseAdapter = new OleDbDataAdapter();
            OleDbCommand accCommand = new OleDbCommand();
            OleDbCommand facultyCommand = new OleDbCommand();
            OleDbCommand courseCommand = new OleDbCommand();
            DataSet ds = new DataSet();
            string conString = @"Provider=Microsoft.ACE.OLEDB.12.0; *
                   "Data Source=C:\\Database\\Access\\CSE_DEPT.accdb";
            accConnection = new OleDbConnection(conString);
            accConnection.Open();
            facultyCommand.Connection = accConnection;
            facultyCommand.CommandType = CommandType.Text;
            facultyCommand.CommandText = strFaculty;
            facultyAdapter.SelectCommand = facultyCommand;
            facultyAdapter.Fill(ds, "Faculty");
            courseCommand.Connection = accConnection;
            courseCommand.CommandType = CommandType.Text;
            courseCommand.CommandText = strCourse;
            courseAdapter.SelectCommand = courseCommand;
            courseAdapter.Fill(ds, "Course");
            DataTable faculty = ds.Tables["Faculty"];
            DataTable course = ds.Tables["Course"];
            var courseInfo =
                join fi in faculty.AsEnumerable()
                on ci.Field<int>("faculty_id") equals fi.Field<string>("faculty_id")
                where fi.Field<string>("Faculty_name") == "Fang Bai"
                select new
                {
                    course_id = ci.Field<string>("course_id")
                };
            foreach (var cid in courseInfo)
            {
                Console.WriteLine(cid.course_id);
            }
            accConnection.Close();
            facultyCommand.Dispose();
            courseCommand.Dispose();
            facultyAdapter.Dispose();
            courseAdapter.Dispose();
        }
    }
}
```