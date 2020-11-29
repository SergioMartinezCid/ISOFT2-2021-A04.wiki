****

Section that will contain information related to the iteration 2.

****

It has been established that the approximate duration of the iteration 2 would be of **one week**, with a cost of **480€** and taking place in the **Construction phase**. This iteration in the project planning will be represented as follows:

<p align="left">
  <img width="130" height="100" src="https://user-images.githubusercontent.com/72973315/100540326-fe408580-323c-11eb-8704-92d8b338d8fe.png">
</p>

<p align="center">
  <img width="700" height="300" src="https://user-images.githubusercontent.com/72973315/100540216-40b59280-323c-11eb-87e1-328da0e9cd36.png">
</p>


---

## Fifth week Week [16/11/2020].

During the fifth week it has been established that iteration 2 will begin, so after making a review of the work that has already been done, we decided that because the iteration has changed, to talk more in detailed  about the objectives of this phase, so in order to do a better work it has been decided to go deeper in the diagrams that we already have and correct some details.

### Tasks that were done.

The work structure that had already been implemented in the previous iteration is still maintained, and it is decided that the work to be done for this week is the following:

- **Work team 1:** In charge of correcting the design diagram of the Use Case 2. 
- **Work team 2:** In charge of correcting the design diagram of the Use Case 1.
- **Work team 3:** In charge of making the design diagram of the Use Case 3.

In order to work in a parallel and efficient way, we return to the method that each member of the team works in an independent branch emerging from **develop**, and once the work is done, a commit is made followed by its corresponding **pull request**.
Each task will have an associated **issue**. 

### Correction of the design diagrams.

During the previous week although the design diagrams of the use case 1 and 2 were made, it was overlooked that a common design diagram was needed to design all at once without problems, therefore a common design diagram was made, this took place in the last itetion and the adaptation of the design diagrams 1 and 2 to the new general diagram created was left for iteration 2.

**Correcting the design diagram of the Use Case 1.**

Adaptation of design diagram 1 to the general design diagram.

**Correcting the design diagram of the Use Case 2.**

Adaptation of design diagram 2 to the general design diagram.

##3 Design diagram of the Use Case 3.

During this week the design diagram of Use Case 3 has been created, the different classes have been grouped into three different packages:

- **Presentation:** we will have the classes that mediate the interaction between the system and the environment. **(2)**
  - JPanelIngredients.
  - Update.

- **Domain:** here we will find the classes that encapsulate the behavior of the use case specification. **(8)**
  - Order.
  - Update.
  - Cooker.
  - Barman.
  - FoodImplementation.
  - IngredientImplementation.
  - Food.
  - Ingredient.

- Persistence: in this package will be the classes that are used to model the persistence of the information. **(4)**
  - Broker.
  - OrderDAO.
  - WarehouseDAO.
  - IngredientDAO.

