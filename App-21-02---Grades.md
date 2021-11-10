## Description
This application is modelled on the real situation of completing a BSc (Hons) Degree at Bucks New University, if 
you are unfamiliar with that please read [The BSc Awards wiki page](https://github.com/BNU-CO452/BlueJ-Apps/wiki/BSc-Awards).

The applications is used to calculate the final mark and grade for a student who has completed four modules as part of their course.  To complete a module the students must be awarded a mark of 40% or more.

In this first version of the App you can assume that there will only ever be four modules in a course, and no final grade can calculated unless the student has completed four modules (passed with a mark of 40% or more).  

You can use an ArrayList to store 4 modules, or you can simply have four attributes in a Course, one for each of the modules.

## Basic Requirements
The application must have the following features
1. It can create a Student object.
2. It can create a Course object.
3. A student can be enrolled on a course.
4. It can create a Module with a title, a module code and credit.
5. Module details can be printed.
5. A course must consist of four modules.
7. Four modules can be added to a course.
8. The student's course and four modules can be printed

## Main Requirements

1. A percentage mark (0-100) can be awarded to a student for each module
2. The course and its four modules and the marks can be printed.
3. A grade can be calculated and printed for each mark
4. An average grade can be calculated for a student having completed 4 modules in a course.
5. Print a student transcript of the course grade and the marks/grades for the four modules.

Marks are always whole numbers and they can be converted into grades using the following conversion table:-

* Mark  0        = NS (Not submitted)
* Marks 1 - 39   = F
* Marks 40 - 49  = D
* Marks 50 - 59  = C
* Marks 60 - 69  = B
* Marks 70 - 100 = A

## Advanced Requirements
1. Add a list of students to the course class.
2. Print out an enrolment list for a course.

[Link to the Terminal Window Tests Stage: Advanced Requirements](https://github.com/BNU-CO452/bluej-apps21-tomas-ribeiro-pinto/blob/master/app212-grades/tests/Test_Stage_Advanced.txt)     

## Design

![Class Diagram](https://github.com/BNU-CO452/bluej-apps21-tomas-ribeiro-pinto/blob/master/app212-grades/tests/class_diagram.png)

## Testing Stage 1

The following tests should be carried out first without any coding:-

1. Create and print a student with your name
2. Create a course with your course details
3. Enrol the student on the course
4. Print the student's course
4. Create a module (co452 Programming Concepts)
5. Add the module to the course.
6. Create a ModuleMark
7. Set a value for the ModuleMark
8. Add a ModuleMark to a student
9. Print out the Transcript.

## Testing Stage 2
You will see that the Student class cannot print out grades, module details or marks.  

Code needs to be added to:-

1. Add four modules to a course.
2. Print out the course with four modules
3. Award test marks for all four modules in the Student class
4. Print out the Student Transcript with four module marks
5. Convert a mark into a grade (in the course class)
6. Print out the Student Transcript with four grades.
7. Calculate an average mark and grade for the Student's course.
8. Print out the average mark and grade in the Student transcript.

The tests can be completed using the BlueJ object-bench and some test code.  The results recorded in the terminal window and saved as a text file.
The text file should be stored in the repository, and a link to that file added here.

[Link to the Terminal Window Tests Stage 1](https://github.com/BNU-CO452/bluej-apps21-tomas-ribeiro-pinto/blob/master/app212-grades/tests/Test_Stage_1.txt)     
[Link to the Terminal Window Tests Stage 2](https://github.com/BNU-CO452/bluej-apps21-tomas-ribeiro-pinto/blob/master/app212-grades/tests/Test_Stage_2.txt)

## Real Marking System
![BNU-CMS](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/bnu-cms.jpg)

## Evaluation
A list of 5 possible limitations of its functionality or improvements that could be made to this application to make it more useful

<em>Features, improvements and/or limitations</em>

1. There is not a user graphical interface
2. The mark system is not adequate for larger number of students
3. The average grade is set to only four modules and calculates the correct grade only with four modules assigned.
4. Enrolling the student in the list of students inside the course desired should be automatic, instead of being manually assigned.
5. There is only one mark per module, which means each module can only have one assignment.