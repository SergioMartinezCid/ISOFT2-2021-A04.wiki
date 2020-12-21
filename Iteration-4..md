****

Section that will contain information related to the iteration 4.

****

It has been established that the approximate duration of iteration 4 would be **one week**, with a cost of **480€** and is in the **Construction phase**, as is iteration **2** and **3**.
This iteration in the project planning would be located in the calendar in the following days:

<p align="center">
  <img width="700" height="530" src="https://user-images.githubusercontent.com/72973315/102774032-7b69a100-438a-11eb-9be8-9c6add5129e7.png">
</p>
<p align="center">
  <img width="700" height="290" src="https://user-images.githubusercontent.com/72973315/102774100-9dfbba00-438a-11eb-95bc-c88031f5d29b.png">
</p>

---

## Seventh Week [30/11/2020].

We reviewed the work previously done and tried to resolve the main doubts. Some things were notified that were wrong, for example there were some errors with the implementations of the DAOs of the **Use Case One**, so a **change request** was made to be able to fix it.

The **second theoretical work** of the course is reviewed, and the decision is made that in order to advance more quickly, the **Testing** part would be done with the purpose of doing also the theoretical work.

After some reorganization of the project, it was decided to establish the objectives of this iteration and to distribute the workload.


## Tasks that were done.

The way to organize the workload remains the same, the team continue to use GitHub to work in parallel with the same pairs, this week the tasks that were assigned were:

- **Work Team 1:** Testing of the Use Case 1 and Implementation of Use Cases 4 and 5. 
- **Work Team 2:** Data Base diagram and documentations (+ .sql file).
- **Work Team 3:** Testing of the Use Case 2.

We are in a point of the project where the use of **JUnit** is necessary.


### Testing of the Use Case 1 and Implementation of Use Cases 4 and 5.



### Data Base diagram and documentations (+ .sql file).



### Testing of the Use Case 2.

Because we realize that some changes have to be made with the implementation of Use Case 2 it is decided that the testing of this part cannot be done yet. 

Therefore, the implementation of the persistence part of use case 1 is again reviewed, now that the tables for the database are being made, important improvements can be made.


### Design of the Use Case 5.

During this week the design diagram of Use Case 5 has been created, the different classes have been grouped into two different packages:

- **Presentation:** we will have the classes that mediate the interaction between the system and the environment. **(1)**
  - JPanelStatistics.

- **Domain:** here we will find the classes that encapsulate the behavior of the use case specification. **(2)**
  - StatisticsControl.
  - GenerateStatistics.

In addition, these packages and these classes named above, are found inside the package called **UC5**. 