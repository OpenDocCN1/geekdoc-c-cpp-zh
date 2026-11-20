# COMPLETE PROGRAM LISTING

```
/********************************************************************
// Author: D.S. Malik
//
// Program: Comparison of Class Averages
// This program computes and compares the class averages of
// two groups of students.
// ********************************************************************/

#include <iostream>
#include <iomanip>
#include <fstream>
#include <string>

using namespace std;

//Function prototypes
void calculateAverage(ifstream& inp, double& courseAvg);
void printResult(ofstream& outp, string courseid,
                 int groupNo, double avg);

int main()
{
   //Step 1
   string courseid1;       //course ID for group 1
   string courseid2;       //course ID for group 2
   int numberOfCourses;
   double avg1;            //average for a course in group 1
   double avg2;            //average for a course in group 2
   double avgGroup1;       //average group 1
   double avgGroup2;       //average group 2
   ifstream group1;        //input stream variable for group 1
   ifstream group2;        //input stream variable for group 2
   ofstream outfile;       //output stream variable

   group1.open("group1.txt");   //Step 2
   group2.open("group2.txt");   //Step 2

   if (!group1 || !group2)      //Step 3
   {
      cout << "Unable to open files." << endl;
      cout << "Program terminates." << endl;
      return 1;
   }

   outfile.open("student.out"); //Step 4
   outfile << fixed << showpoint; //Step 5
   outfile << setprecision(2);    //Step 5

   avgGroup1 = 0.0;             //Step 6
   avgGroup2 = 0.0;             //Step 7
```