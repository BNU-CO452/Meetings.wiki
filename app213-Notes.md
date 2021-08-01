# Notes on new app231-grades
## Proposed new design
The following design is I believe a better model for the real problem domain of BNU courses and modules.  
It has the following advantages:-
### Advantages
1. Many students can enrol on a course (as in app231-enrolments)
2. 4 Modules can be added to a course.
3. Each student can access four module marks and grades for their enrolled course.
4. Each student can print out a transcript similar to the one produced by BNU Registry.
5. Each student can print out a mean mark and grade for their enrolled course.
6. It demonstrates single responsibility.

### Disadvantages
1. It requires one extra class (ModuleMark)
2. The Student class should not really be responsible for calculating a final mark and grade

![Proposed Design](https://github.com/BNU-CO452-Derek/BlueJ-Apps21/blob/main/app213-grades/tests/app213-01.jpg)