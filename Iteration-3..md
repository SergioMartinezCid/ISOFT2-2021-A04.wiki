****

Section that will contain information related to the iteration 3.

****

It has been established that the approximate duration of the iteration 3 would be of **one week**, with a cost of **480€** and taking place, also as the previos iteration, in the **Construction phase**. This iteration in the project planning will be represented as follows:

<p align="left">
  <img width="135" height="100" src="https://user-images.githubusercontent.com/72973315/100541744-2d0f2980-3246-11eb-86fd-3e0d59ab0ce6.png">
</p>

<p align="center">
  <img width="700" height="430" src="https://user-images.githubusercontent.com/72973315/100541752-38625500-3246-11eb-9e1e-7951eb8fdae1.png">
</p>

---

## Sixth Week [23/11/2020].

During this week the planning of the project is raised again, saying that in order to get everything in a more organized way it is convenient that we make a **Gantt Diagram** before going any further with the iterations.

Some adjustments were made, like the correction of the **Design Diagram 3** and the removal of some errors in the **Design Diagram 1** that did not allow a proper code generation with Visual Paradigm.
Also, some doubts are clarified with the work done the previous weeks before delivering it. 


## Tasks that were done.

The way to organize the workload remains the same, except that this week it is decided that two of the work groups will be merged creating a group of **4 people**. Therefore the tasks to be done are the following:

- **Work Team 1:** In charge of the Design of Use Case 4 and part of the Use Case 2 implementation. 
- **Work Team 2:** In charge of part of the Use Case 1 implementation.
- **Work Team 3:** In charge of Gantt Diagram and part of the Use Case 1 implementation.

We are in a point of the project where the use of **Maven** is necessary.

The way of structuring the project also remains the same, therefore independent branches are created from **develop** where everyone will do their part. Even in the case of UC1 implementation a branch is created from this one with the objective of working better. 

### Gantt Diagram.

The Gantt Diagram is made in such a way that the dates of all the work that has been done up to this point are reflected according to reality without changing anything, and the future dates are organized as follows:

![](https://user-images.githubusercontent.com/72973315/100547588-e500fe80-3267-11eb-80ed-6f6f5e22f7fd.png)


### Analysis and Design class diagrams for Use Case 4.

For the **Analysis Diagram** we will have three classes, which type will be:

- PaymentInterface: **Interface Class << boundary >>**.
- PaymentController: **Control Class << control >>**.
- Order: **Entity Class << entity >>**.

<p align="center">
  <img width="900" height="300" src="https://user-images.githubusercontent.com/72973315/100543606-56818280-3251-11eb-8369-29ab3e6a7613.png">
</p>


During this week the design diagram of Use Case 4 has been created, the different classes have been grouped into three different packages:

- **Presentation:** we will have the classes that mediate the interaction between the system and the environment. **(1)**
  - JPanelPayment.

- **Domain:** here we will find the classes that encapsulate the behavior of the use case specification. **(2)**
  - PaymentControl.
  - Order.


### Implementation of Use Case 1 (Persistence).

By means of the code generator of **Visual Paradigm**, the code of the classes **BookingDAO**, **TableDAO** and **WaiterDAO** that belong to the package **Persistence** is created.

From the branch develop a branch called **implementationUC1** is created and it is imported into Eclipse.

To do this part, we are only interested in the module created with Maven from Use Case 1, so in that module we create a package structure called **com.uclm.esi.isoft2.a04** and within this structure, we will create three packages with the name:

- **com.uclm.esi.isoft2.a04.Presentation**.
- **com.uclm.esi.isoft2.a04.Domain**.
- **com.uclm.esi.isoft2.a04.Persistence**.

In each of these packages will be the corresponding code, in this case the classes corresponding to the persistence will be created.

### Implementation of Use Case 1 (Presentation and Domain).

By means of the code generator of **Visual Paradigm**, the code of the classes **Booking**, **TableBooking**, **TableImplementation** and **WaiterImplementation** that belong to the package of **Domain**, and the class **IU_Booking** that belongs to the package **Presentation** are created.

From the branch develop a branch called **implementationUC1** is created and from that branch another one called **moduleImplementationUC1** is created. This will allow the two teams working on the implementation of Use Case 1 to work independently.

The code of this part will be found:
- **com.uclm.esi.isoft2.a04.Presentation**.
- **com.uclm.esi.isoft2.a04.Domain**.

### Implementation of Use Case 2.

By means of the code generator of Visual Paradigm, the code of the classes of their respective packages are created:

- **Presentation**
  - JPanelFood.
  - JPanelOrder.

- **Domain**

  - Beverage.
  - Dish.
  - FoodImplementation.
  - IngredientImplementation.
  - OrderControl.
  - OrderImplementation.

- **Persistance**

  - FoodDAO.
  - IngredientDAO.
  - OrderDAO.

From the branch develop a branch called **implementationUC2** is created.

We are only interested in the module created with Maven from Use Case 2, so in that module we create a package structure called es.uclm.esi.isoft2.a04 and within this structure, we will create three packages with the name:

- **es.uclm.esi.isoft2.a04.Presentation**.
- **es.uclm.esi.isoft2.a04.Domain**.
- **es.uclm.esi.isoft2.a04.Persistence**.

In each of these packages will be the corresponding code for the classes, However, this use case is very large and the implementation has not been fully completed.

### Other corrections.

For the **Analysis Diagram** of the Use Case 3 we will have three classes, which types will be:

- IngredientInterface: **Interface Class << boundary >>**.
- IngredientController: **Control Class << control >>**.
- Ingredient: **Entity Class << entity >>**.

<p align="center">
  <img width="900" height="300" src="https://user-images.githubusercontent.com/72973315/100543671-b546fc00-3251-11eb-9a00-da9fdbbbb051.png">
</p>

As mentioned above other corrections have been made. The design diagram of Use Case 3 incorporates the following changes to fit better in the overall **Design Model Diagram**.

- **Presentation:** we will have the classes that mediate the interaction between the system and the environment. **(2)**
  - JPanelIngredients.
  - Observer.

- **Domain:** here we will find the classes that encapsulate the behavior of the use case specification. **(1)**
  - IngredientControl.
