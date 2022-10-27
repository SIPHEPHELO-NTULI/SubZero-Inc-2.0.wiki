The attachments below contain the diagrams for the following views:

# Logical View
The logical view is concerned with the functionality provided to users and focuses on the decomposition of the system into a set of key abstractions, namely objects and classes. GiveALittle allows users to be able to create a profile (registration), in which they can use to login, create an item to upload as well as browse through available items posted by others. 
The logical view consists of the login and registration screens, create an item to upload screen, screen to browse through available items.

(Logical View is represented in UML using class diagrams and state diagrams)

### State Diagram
* Represent the condition of the system or part of the system at finite instances of time
* Behavioural diagram and it represents the behaviour using finite state transitions
* Use it to state the events responsible for the change in state (we do not show what processes cause those events) and to model the dynamic behaviour of the system. 
*Help us to understand the reaction of objects/classes to internal or external stimuli.


**Login**

![image](https://user-images.githubusercontent.com/101630176/188803028-da32d1cc-518c-4b18-b256-9bd98c8166fd.png)

**sign up**

![image](https://user-images.githubusercontent.com/101630176/188805284-dfde37bd-a878-4c54-b4ca-a386a9990b2f.png)

**Create Listing**

![Create listing](https://user-images.githubusercontent.com/101630176/192108270-f2ac64a1-cc7e-431d-9f9b-65f32ecdb6ca.png)

**View Purchase History**

![View History State drawio (1)](https://user-images.githubusercontent.com/101630176/192254555-87eaf451-0b2c-4754-a321-e4ab548a90a7.png)


**View Item Details**

![View Item Details drawio (1)](https://user-images.githubusercontent.com/101630176/192254521-caa0f0a2-5992-40da-82cf-af421c3d3d13.png)

**Comment on purchased item**

![Comment State drawio](https://user-images.githubusercontent.com/101630176/195552078-fd1044be-742b-4561-baad-e2fc2de820e4.png)


**View Profile**

![View profile State drawio](https://user-images.githubusercontent.com/101630176/198255119-03b19311-8f4a-498e-9108-7e4a7a5d9553.png)


**Add address for delivery**

![Add Address drawio](https://user-images.githubusercontent.com/101630176/198255106-bd5cbdb9-1986-4d31-b289-8e526c458cb0.png)



### Class Diagram

* Structural Diagrams under the umbrella of UML Design Diagrams.
* A type of static structure diagram that describes the structure of a system by showing the system's classes, their attributes, operations (or methods), and the relationships among objects.
* Purpose: to show the static structure of classifiers in a system. 
* Provides a basic notation for other structure diagrams prescribed by UML. 
     

![image](https://user-images.githubusercontent.com/101630176/188808717-e505c483-e248-4707-9553-4b5c3492c90c.png)




# Development View

The development view is concerned with software administration from the 
point of view of the programmer. The View focuses on components: modules of classes that represent independent systems or subsystems with the ability to interface with the rest of the system. 
GiveALittle's components allow for the user to do functionalities included in application such as create a profile (registration), login, create an item to upload as well as browse through available items posted by other users. Components such as Items, the Users (Accounts), the database (in which account details includes user's information and all their items/listings) etc. all combined make up for how the system works together in GiveALittle. 

(Represented in UML using component diagrams)

### Component Diagram

* Describes the organization and wiring of the physical components in a system.
* Drawn to help model implementation details and double-check that every aspect of the system's required functions is covered by planned development. 
    

![Component Diagram drawio (2)](https://user-images.githubusercontent.com/101630176/198260459-eba9e0b2-83a0-4669-be44-07fd232cf993.png)



# Process View
The process view is concerned with the dynamic aspects of the system, explaining the system processes and how they communicate. The View focuses on the runtime behaviour of the system. In the GiveALittle website, the system should:
* allow users to be able to login and create a profile through registration
* allow users to create and upload a listing/item
* allow users to browse through and view listings/item

This is all done in communication with the Firebase database, in which the system updates, retrieves and authenticates information from the database.

(Represented in UML using activity diagrams and sequence diagram)


### Activity Diagram

* Illustrate the flow of control in a system and refer to the steps involved in the execution of a use case. 
* Model sequential and concurrent activities using activity diagrams. Essentially, the diagrams depict workflows visually using an activity diagram. 
* Focuses on the condition of flow and the sequence in which it happens. As designers, we describe or depict what causes a particular event using an activity diagram. 
* Portrays the control flow from a start point to a finish point showing the various decision paths that exist while the activity is being executed. 


![Activity Diagram drawio](https://user-images.githubusercontent.com/85756239/169786566-512f0bbd-eb0c-4b83-8c8d-17c1eaba047e.png)





### Sequence Diagram

* Type of interaction diagram because it describes how—and in what order—a group of objects works together. 
* Used by software developers and business professionals to understand requirements for a new system or to document an existing process.
* Shows, as parallel vertical lines (lifelines), different processes or objects that live simultaneously, and, as horizontal arrows, the messages exchanged between them, in the order in which they occur. 
*Allows the specification of simple runtime scenarios in a graphical manner. 
* One of the primary uses of sequence diagrams is in the transition from requirements expressed as use cases to the next and more formal level of refinement. 
* Use cases are often refined into one or more sequence diagrams.

**Login**

![WhatsApp Image 2022-05-22 at 2 01 22 PM](https://user-images.githubusercontent.com/85756239/169717187-9958d365-18a5-436a-9988-a1bbf3abc1af.jpeg)

**Registration**
![image](https://user-images.githubusercontent.com/101630176/188814028-47181ecd-3398-4525-a33f-c83b35a18e8a.png)

**Create listing**

![Create Listing drawio (1)](https://user-images.githubusercontent.com/101630176/192110131-d408d8fe-7f73-4397-95be-14512bf7164c.png)


**Rate Item**

![Rate Item drawio](https://user-images.githubusercontent.com/101630176/192252005-042a1357-5da2-480f-acb0-bdabfdf6f1f2.png)


**Add Item to Cart**

![Add Item to Cart drawio](https://user-images.githubusercontent.com/101630176/192250890-8f9d85ed-0eeb-4e9e-adbd-2f0a70a2db1d.png)


**View Item Details**

![View Item Details drawio](https://user-images.githubusercontent.com/101630176/192250957-318d4b64-b569-45b3-9bde-cdd98739d178.png)

**Load Credit**

![Load Credit drawio](https://user-images.githubusercontent.com/101630176/195552304-6cade794-0a86-4297-ba92-9eb9b1327ace.png)


**Purchase with Credit**

![Purchase with Credit drawio (1)](https://user-images.githubusercontent.com/101630176/195552290-1592235e-97bf-4bec-86e4-17c07e83a1e8.png)


**Add to wishlist**

![Add to wishlist seq drawio](https://user-images.githubusercontent.com/101630176/198254670-f117703f-046d-48c0-bf7f-cf3698a62bec.png)


**Remove from wishlist**

![Remove from Wishlist drawio](https://user-images.githubusercontent.com/101630176/198254740-6c13d1b3-67c0-4031-b4a5-cf26871996fb.png)

**Create address for address book**

![Add address to address book drawio](https://user-images.githubusercontent.com/101630176/198254844-58033d81-69ec-481d-b023-6d8e3e4cf275.png)


**Edit Profile**

![Edit Profile drawio](https://user-images.githubusercontent.com/101630176/198258223-83148a8a-f0a2-4a41-a18b-4b8b83b71960.png)




# Physical View

The physical view is concerned with the physical distribution of the system, as well as the physical connections between distributed parts. It depicts the system from a system engineer’s point of view. 
GiveALittle's physical connections allow for the user to do functionalities included in application such as create a profile (registration), login, create an item to upload as well as browse through available items posted by others.. The physical connections include the GiveALittle website itself and the database used to store all relevant information and perform various calculations.


(Represented in UML using deployment diagrams)


### Deployment Diagram

* Used to visualize the topology of the physical components of a system, where the software components are deployed. 
* Used to describe the static deployment view of a system. They consist of nodes and their relationships. 
* Important for visualizing, specifying, and documenting embedded, client/server, and distributed systems and also for managing executable systems through forward and reverse engineering. 
* Is a special kind of class diagram, which focuses on a system's nodes. 

Graphically, a deployment diagram is a collection of vertices and arcs. Deployment diagrams commonly contain Nodes and other Notations such as dependency, association relationships as well as notes and constraints.


![Untitled Diagram drawio(2)](https://user-images.githubusercontent.com/85756239/169698701-5cb8399d-7ce9-46a0-8c31-bf324e4d7398.png)

# Scenarios (Use Case View)
Scenarios, sometimes known as the use case view, describe the system’s 
architecture through use cases – the list of steps defining interactions 
between a role and a system to achieve some goal. 
In GiveALittle, users are able to create a profile (registration), in which they can use to login, create an item to upload as well as browse through available items posted by others.


(Represented in UML using use case diagrams)


### Use Case Diagram

* A graphical depiction of a user's possible interactions with a system. 
* Shows various use cases and different types of users the system has and will often be accompanied by other types of diagrams as well. 
* Purpose: to demonstrate the different ways that a user might interact with a system; to capture the dynamic aspect of a system. 
* Used to gather the requirements of a system including internal and external influences. These requirements are mostly design requirements. Hence, when a system is analyzed to gather its functionalities, use cases are prepared and actors are identified.


![Use Case Sprint 1 drawio (2)](https://user-images.githubusercontent.com/101630176/198254450-378db9d1-7760-4189-a07b-fe08a713139f.png)



