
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



## Third Week [02/11/2020].

After reviewing what has been done in the previous weeks, we begin to define the tasks to be done for this new iteration.

The functional requirements  and the use case diagrams were created. Both diagrams will be in the Visual Paradigm file of the project, being the **version 1.0.0**.


### Requirements diagram.

In order to model the system part of the functional requirements, Visual Paradigm has been used to make the requirements diagram.

<p align="center">
  <img width="900" height="800" src="https://user-images.githubusercontent.com/72973315/99257033-a2c2d080-2816-11eb-9b07-34970353737b.png">
</p>

The total functional requirements of the project are **11**.

### Use case diagram.

Although it could be considered that there are more use cases, for the realization of the project and the diagram, the following cases of use have been considered:

- Table booking.
- Making orders.
- Kitchen, Warehouse and Control of ingredients.
- Payment and release of the table.
- Statistics production.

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

### Tasks that were done that week.

During this week the work has been divided between small working groups of two people, so that:

- **Work team 1:** Documentation of the use case Table booking.
- **Work team 2:** Documentation of the use case Making Orders.
- **Work team 3:** State diagram.


A develop branch has been created where team work will create another branch with their corresponding work part, and will make a pull request to the develop branch.

### Use case: Table booking.

The following have been added in the details of the use case

- Notes with information about the use case **Table booking** (1)
- **One** main event flow (2)
- **Four** exceptional event flows (3)
- The functional requirements associated with **Table Booking** (4)
  - Assignment of the table (REQ001).
  - Booking of the table (REQ002).
  - Assign a waiter to the table (REQ003).


### Use case: Making Orders.

The following have been added in the details of the use case

- Notes with information about the use case **Making Orders**(1)
- **One** main event flow (2)
- **Three** exceptional event flows (3)
- The functional requirements associated with Making Orders (4)
  - The waiter gets the order (REQ004).
  - Notify the waiters (REQ005).


### State diagram.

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