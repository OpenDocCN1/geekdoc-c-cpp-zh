```
// for each grade frequency, print bar in chart
for (int count = 0; count < frequency.length; count++) {
	// output bar label ("00-09: ", ..., "90-99: ", "100: ")
	if (count == 10) {
		System.out.printf("%5d: ", 100);
	}
	else {
		System.out.printf("%02d-%02d: ", count * 10, count * 10 + 9);
	}
	// print bar of asterisks
	for (int stars = 0; stars < frequency[count]; stars++) {
		System.out.print("*");
	}
	System.out.println();
}
}
}
}
// output the contents of the grades array
public void outputGrades() {
	System.out.printf("The grades are:%n%n");
	// output each student's grade
	for (int student = 0; student < grades.length; student++) {
		System.out.printf("Student %2d: %3d%n",
			student + 1, grades[student]);
	}
}
}
}
}
```

Fig. 7.14 | GradeBook class using an array to store test grades. (Part 3 of 3.)

Method processGrades (lines 25–38) contains a series of method calls that output a report summarizing the grades. Line 27 calls method outputGrades to print the contents of the array grades. Lines 119–122 in method outputGrades output the students’ grades. A counter-controlled statement must be used in this case, because lines 120–121 use counter variable student’s value to output each grade to a particular student number (see output in Fig. 7.15). Although array indices start at 0, a professor might typically number students starting at 1. Thus, lines 120–121 output student + 1 as the student number to produce grade labels “Student 1:”, “Student 2:”, and so on.

Method processGrades next calls method getAverage (lines 30) to obtain the average of the grades in the array. Method getAverage (lines 71–81) uses an enhanced for statement to total the values in array grades before calculating the average. The parameter in the enhanced for’s header (e.g., int grade) indicates that for each iteration, the int variable grade takes on a value in the array grades. The averaging calculation in line 80 uses grades.length to determine the number of grades being averaged.

Lines 33–34 in method processGrades call methods getMinimum and getMaximum to determine the lowest and highest grades of any student on the exam, respectively. Each of these methods uses an enhanced for statement to loop through array grades. Lines 45–50 in method getMinimum loop through the array. Lines 47–49 compare each grade to