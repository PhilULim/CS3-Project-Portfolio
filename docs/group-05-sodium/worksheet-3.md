# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

<img width="1323" height="337" alt="image" src="https://github.com/user-attachments/assets/3cf5de6b-1ce8-4506-bb5d-bba417d017cc" />

---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
|Customer  |The customer ordering food off the canteen menu.  |It tracks who exactly is placing the order using their name and ID, and connects them directly to their order.  |
|Order  |The order placed by the customer.  |It keeps track of all the items the customer has ordered, calculates the total price of the items, and uses the order ID to help keep the orders in line.  |
|Item  |The item that can be ordered and served.  |It stores the item’s name, price, and availability or stock count so the system knows how much each item costs and whether it can still be ordered or is available.  |

#### B. Explain Your Relationships

| Relationship |                Explanation                |
|      ---     |                    ---                    |
|  Aggregation | The order class contains items of item class, often multiple. |
|  Composition | The order class is dependent on the customers class, and is defined by the customer.

#### C. Overall Design Explanation

Explain briefly how your classes work together in your proposed system.
The Customer class handles the customer and their information, while the order class keeps track
of what they ordered and how much they will pay. The item class stores details about the food like its name, price and availability so all the three class work together to make ordering food in the canteen easier and more organized.

So, The customer class inputs their name, id, position in line, and order to the kiosk. The item class shows the items available, the amount of stock left, and their price. The workers are also able to check the availability of the item. The order class stores what the customer orders in a list, puts an id on the order, and calculates the total price. The customer is also able to remove orders from the list just in case they change their mind. Once the order has been made, the order identification will be called out and once the food has been taken, they are able to use the finish_order(): method to remove the order from the queue.
