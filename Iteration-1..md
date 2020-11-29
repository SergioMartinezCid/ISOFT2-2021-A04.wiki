
****

Section that will contain information related to the iteration 1.

****

It has been established that the approximate duration of the iteration 1 would be of **two weeks**, with a cost of **960€** and taking place in the **Elaboration phase**. This iteration in the project planning will be represented as follows:

<p align="left">
  <img width="130" height="100" src="https://user-images.githubusercontent.com/72973315/99256603-eec14580-2815-11eb-9c36-f65ab17a9339.png">
</p>

<p align="center">
  <img width="700" height="300" src="https://user-images.githubusercontent.com/72973315/99256668-08628d00-2816-11eb-8763-82378294583f.png">
</p>

During this interaction important diagrams have been defined for the development of the project, being the following:

## Diagrams Index.
* [Functional Requirement Diagram.](#item1)
* [Use Case Diagram.](#item2)
* [State diagram.](#item3)
* [Analysis and design class diagrams for Use Case 1.](#item4)
* [Analysis and design class diagrams for Use Case 2.](#item5)
* [General Design Model.](#item6)
 
---

## Third Week [02/11/2020].

After reviewing what has been done in the previous weeks, we begin to define the tasks to be done for this new iteration.

The functional requirements  and the use case diagrams were created. Both diagrams will be in the Visual Paradigm file of the project, being the **version 1.0.0**.

<a name="item1"></a>
### Requirements diagram.

In order to model the system part of the functional requirements, Visual Paradigm has been used to make the requirements diagram.

<p align="center">
  <img width="900" height="800" src="https://user-images.githubusercontent.com/72973315/99257033-a2c2d080-2816-11eb-9b07-34970353737b.png">
</p>

The total functional requirements of the project are **11**.

<a name="item2"></a>
### Use case diagram.

Although it could be considered that there are more use cases, for the realization of the project and the diagram, the following cases of use have been considered:

- Table booking.
- Making orders.
- Kitchen, Warehouse and Control of ingredients.
- Payment and release of the table.
- Statistics production.

From the total of functional requirements that were extracted from the practice statement, five were selected in such a way that one **Use Case** will be matched to one **Functional Requirement**, this can be seen in better detail in the project [planning](https://pruebasaluuclm.sharepoint.com/:w:/r/sites/IngieneriadelSoftware/Documentos%20compartidos/General/Planification.docx?d=w8d748f12ac764acd8c1d1e82ec188f2a&csf=1&web=1&e=pv5lTm), anyway we would have as a result the following table:

| **Number**  | **Goal**                                       | 
|:-----------:|------------------------------------------------|
|    FR. 1    | Table booking                                  |      
|    FR. 2    | Making Orders                                  |     
|    FR. 3    | Kitchen, Warehouse and Control of ingredients  |          
|    FR. 4    | Payment and release of the table               |            
|    FR. 5    | Statistics production                          |          


We have considered as actors that interact with the system:

- **Room Head:** person in charge of interacting with the system to make the reservation requested by the client.
- **Barman:** person who interacts with the system when the client requests an order, especially with respect to the drinks.
- **Cook:** person who interacts with the system to update the ingredients of the dishes.
- **Waiter:** similar to the functionalities of the bartender, but also interacts with the system when customers ask for the bill.
- **Owner:** person who interacts with the system to generate the main statistics.

The general diagram of the use cases would look like this:

<p align="center">
  <img width="900" height="800" src="https://user-images.githubusercontent.com/72973315/99257229-fdf4c300-2816-11eb-9394-3144c1fe9626.png">
</p>

### Tasks that were done.

During this week the work has been divided between small working groups of two people, so that:

- **Work team 1:** Documentation of the Use Case 2: Making Orders. 
- **Work team 2:** Documentation of the Use Case 1: Table booking.
- **Work team 3:** State diagram.


A develop branch has been created where team work will create another branch with their corresponding work part, and will make a pull request to the develop branch.

#### Use case: Table booking.

The following have been added in the details of the use case

- Notes with information about the use case **Table booking**.
- **One** main event flow.
- **Four** exceptional event flows.
- The functional requirements associated with **Table Booking**:
  - Assignment of the table (REQ001).
  - Booking of the table (REQ002).
  - Assign a waiter to the table (REQ003).


#### Use case: Making Orders.

The following have been added in the details of the use case

- Notes with information about the use case **Making Orders**.
- **One** main flow.
- **Three** exceptional flows.
- The functional requirements associated with **Making Orders**:
  - The waiter gets the order (REQ004).
  - Notify the waiters (REQ005).

<a name="item3"></a>
#### State diagram.

To model the state in which each table is in each moment, a state diagram has been made with Visual Paradigm.
For the realization of this diagram has had to take into account the possible state in which is each table, being:
- Free
- Reserved
- Busy
- Asking
- Waiting for the food
- Served
- Waiting for the bill
- Paying
- Preparation

The following considerations have been taken into account
- When a reservation is not made the table is free, this would be the initial state.
- If a reservation is made and the customer does not appear within a certain time limit, the table returns to the initial state.
- Although there are two waiting states that were originally intended to be joined, they have been put in the diagram separately.
- In the end, the table returns to the initial state

<p align="left">
  <img width="3050" height="800" src="https://user-images.githubusercontent.com/72973315/99257687-b4f13e80-2817-11eb-9898-f783aa3ddec1.png">
</p>

## Fourth Week [09/11/2020].

During this week we define the classes that will be used in the system:

- Waiter.
- Table. 
- Food. 
- Dish.
- Drink.
- Ingredient.
- Restaurant.
- Client.


### Tasks that were done.

After a review of the work done the previous days, the tasks for this week are distributed. We have decided that it would be convenient to work again in pairs, that at the moment they remain the same, and that each team works in:

- **Work team 1:** In charge of the analysis and design class diagrams for Use Case 2. 
- **Work team 2:** In charge of the analysis and design class diagrams for Use Case 1. 
- **Work team 3:** In charge of specifying the Use Cases 3, 4 and 5. 

We return to work following the structure of the previous week, three issues are created and each team has a certain deadline, in this case will be 13/11/2020, where each team will have to make a pull request to the develop branch.

### Analysis and design class diagrams.

The realization of the use case diagram allows us to understand what behavior of the system is desired, but does not describe how to implement it.
That is why it has been considered necessary to make a diagram of classes of analysis and design, specifically the week of [09/11/2020] it has been decided that this diagrams will be made for the Use Case 1 and 2.

<a name="item4"></a>
#### Analysis and design class diagrams for Use Case 1.

For the case of use 1 we will have three classes and the type of this classes will be:

- Booking: **Entity Class << entity >>**.
- Table: **Entity Class << entity >>**.
- Waiter: **Entity Class << entity >>**.

<p align="center">
  <img width="650" height="375" src="https://user-images.githubusercontent.com/72973315/100538922-01cf0f00-3233-11eb-82dd-8ec1abea7df7.png">
</p>

For the design diagram, the different classes have been grouped into three different packages:
- **Presentation:** we will have the classes that mediate the interaction between the system and the environment. **(1)**
  - IU_Booking.

- **Domain:** here we will find the classes that encapsulate the behavior of the use case specification. **(6)**
  - Table.
  - TableBooking.
  - Waiter.
  - Booking.
  - TableImplementation.
  - WaiterImplementation.

- Persistence: in this package will be the classes that are used to model the persistence of the information. **(4)**
  - Broker.
  - TableDAO.
  - BookingDAO.
  - WaiterDAO.

<a name="item5"></a>
#### Analysis and design class diagrams for Use Case 2.

Similar to the Use Case 1 in the Use Case 2 we will have four classes, which type will be:

- Table2: **Entity Class << entity >>**.
- Order: **Entity Class << entity >>**.
- Dish: **Entity Class << entity >>**.
- Ingredients: **Entity Class << entity >>**.

<p align="center">
  <img width="650" height="375" src="https://user-images.githubusercontent.com/72973315/100539653-3c877600-3238-11eb-86b4-627a02ba9640.png">
</p>

Also, for the design diagram, the different classes have been grouped into three different packages:
- **Presentation:** we will have the classes that mediate the interaction between the system and the environment. **(3)**
  - JPanelOrder.
  - Observer.
  - JPanelFood.

- **Domain:** here we will find the classes that encapsulate the behavior of the use case specification. **(12)**
  - Order.
  - Subject.
  - OrderList.
  - Beverage.
  - OrderImplementation.
  - FoodImplementation.
  - IngredientImplementation.
  - Waiter.
  - Table.
  - Dish.
  - Food.
  - Ingredient.

- Persistence: in this package will be the classes that are used to model the persistence of the information. **(4)**
  - Broker.
  - OrderDAO.
  - FoodDAO.
  - IngredientDAO.

#### Specifying the Use Cases 3, 4 and 5. 

**Use case: Kitchen, Warehouse and Control of ingredients.**

The following have been added in the details of the use case:

- Notes with information about the use case Use case **Kitchen, Warehouse and Control of ingredients**.
- **One** main event flow.
- **One** exceptional event flows.
- The functional requirements associated with **Kitchen, Warehouse and Control of ingredients**.
  - Update warehouse data (REQ006).
  - Add ingredients to the warehouse (REQ007).

**Use case: Payment and release of the table.**

The following have been added in the details of the use case:

- Notes with information about the use case Use case **Payment and release of the table**.
- **One** main event flow.
- **One** exceptional event flows.
- The functional requirements associated with **Payment and release of the table**:
  - Ask for the bill (REQ008).
  - Paying the bill (REQ009).
  - Free the table (REQ010).

**Use case: Statisctics production.**

The following have been added in the details of the use case:

- Notes with information about the use case Use case **Statisctics production**.
- **One** main event flow.
- **One** exceptional event flows.
- The functional requirements associated with **Statisctics production**:
  - Generate statistics (REQ011).

<a name="item6"></a>
## General Design Model Diagram.

During this week's meeting a possible general use case diagram of the system was established.
Its structure consists of two packages:
- **Application**
  - The Application package will have a sub-package, **presentation**, that will include the classes:

    - JApplication.
    - JApplicationWindow.

- **General**
  - The General package will have two sub-packages, **domain** and **persistance**, that will include the classes:
   - Domain
     - Subject.
     - Observer.
     - Table.
     - Order.
     - Waiter.
     - Food.
     - Ingredient.
   - Persistence
     - A singleton class.