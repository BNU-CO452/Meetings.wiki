# Notes on new app231-grades
## Proposed new design
The following design is I believe a better model for the real problem domain of BNU courses and modules.
It is based on the BNU systems, an example of which is shown below
![BNU Systems](https://github.com/BNU-CO452-Derek/BlueJ-Apps21/blob/main/app213-grades/tests/app213-02.jpg)  
It has the following advantages compared to last years app03:-
### Advantages
1. Many students can enrol on a course (as in app231-enrolments)
2. 4 Modules can be added to a course.
3. Each student can access four module marks and grades for their enrolled course.
4. Each student can print out a transcript similar to the one produced by BNU Registry.
5. Each student can print out a mean mark and grade for their enrolled course.
6. It demonstrates single responsibility.

### Disadvantages
1. It requires one extra class (ModuleMark)

![Proposed Design](https://github.com/BNU-CO452-Derek/BlueJ-Apps21/blob/main/app213-grades/tests/app213-01.jpg)

## Student Coding
I found that by adding two constructors, one which has no parameters made it much easier to repeatedly tests the application.  
The template for the app can be prepared so that all the coding that is needed is

1. Add the convertToGrade(int mark) method
2. Add the calculateGrade(MarksList) method
3. Change the default student name
4. Change the default course
5. Change the default modules

Without the default values in the code then students would need to:-

1. Create a new course
2. Create four new modules
3. Add four modules to the course
4. Add four marks for the modules

Every time the code is changed and needs re-testing.
