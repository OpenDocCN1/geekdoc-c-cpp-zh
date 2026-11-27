It should then display the total number of correctly answered questions, the total number of incorrectly answered questions, and a list showing the question numbers of the incorrectly answered questions.

Input Validation: Only accept the letters A, B, C, or D as answers.

# 12. Exam Grader

One of your professors has asked you to write a program to grade her final exams, which consist of only 20 multiple-choice questions. Each question has one of four possible answers: A, B, C, or D. The file correctAnswers.txt, which is on the Student CD, contains the correct answers for all of the questions, each answer written on a separate line. The first line contains the answer to the first question, the second line contains the answer to the second question, and so forth.

Write a program that reads the contents of the correctAnswers.txt file into a one-dimensional char array, and then reads the contents of another file, containing a student’s answers, into a second char array. The Student CD has a file named StudentAnswers.txt that you can use for testing purposes. The program should determine the number of questions that the student missed, and then display the following:

+   - A list of the questions missed by the student, showing the correct answer and the incorrect answer provided by the student for each missed question
+   - The total number of questions missed
+   - The percentage of questions answered correctly. This can be calculated as
+   
+     Correctly Answered Questions ÷ Total Number of Questions
+   - If the percentage of correctly answered questions is 70% or greater, the program should indicate that the student passed the exam. Otherwise, it should indicate that the student failed the exam.

# 13. Grade Book

A teacher has five students who have taken four tests. The teacher uses the following grading scale to assign a letter grade to a student, based on the average of his or her four test scores.

| Test Score | Letter Grade |
|------------|--------------|
| 90–100     | A            |
| 80–89      | B            |
| 70–79      | C            |
| 60–69      | D            |
| 0–59       | F            |

Write a program that uses a two-dimensional array of characters to hold the five student names, a single-dimensional array of five characters to hold the five students’ letter grades, and five single-dimensional arrays of four doubles to hold each student’s set of test scores.