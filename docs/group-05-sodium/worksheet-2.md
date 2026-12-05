# WORKSHEET 2
## Identify Objects, Classes, and Relationships

**Instructions:** Use the process and proposed system from Worksheet 1 to complete this worksheet.

---

## Part 1. Identify the Objects

Identify the important people, things, records, transactions, or concepts that your proposed system needs to represent.

**Guide Question:**

If you were going to create a program for this process, what things would the program need to represent?

| No. | Object | Description |
|:---:|---|---|
| 1 |Customer |The person who orders food. | 
| 2 |Order |The order of the customer. | 
| 3 |Menu |The order of the customer. | 
| 4 |Canteen Staff |The staff who will prepare the food.  | 
| 5 |Item |The food or drink that can be ordered. | 
| 6 | | |
| 7 | | |
| 8 | | |
| 9 | | |
| 10 | | |

### Object Evaluation

For each identified object, ask:

- Does it play an important role in the process?
- Does it contain information?
- Does it perform an action?
- Does it interact with another object?
- Does the proposed system need to keep track of it?

**Reminder:** Remove objects that are not necessary for your proposed system.

---

## Part 2. Analyze Object Interactions

Determine how your identified objects interact with one another.

**Example:** `Student → submits → Request`

| No. | Object 1 | Interacts | Object 2 |
|:---:|---|---|---|
| 1 |customer |creates |order |
| 2 |canteen staff |uploads |menu |
| 3 |item |is added to |order |
| 4 |canteen staff|views |order | 
| 5 | | | |
| 6 | | | |
| 7 | | | |
| 8 | | | |

---

## Part 3. Identify Possible Classes

Determine which objects can become classes in your proposed system.

Not every object needs to become a class. Choose only the objects that are important to your proposed system.

| No. | Class | What does it represent? |
|:---:|---|---|
| 1 | Customer | The student ordering an item |
| 2 | Order | The order of the student |
| 3 | Item | The food item that can be ordered and served |
| 4 | | |
| 5 | | |

---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** Customer

**Purpose:**  
To order food from the menu

#### Attributes

| Attribute | Description |
|---|---|
|Name : str |Name of customer |
|Order : class |Order of customer (Has-a relationship)|
|Customer_ID: str |The ID of the customer, matches with the Order_ID|


#### Methods

| Method Name | What does it do? |
|---|---|
|order_food(): |Creates the order of the customer |
|get_customer_id(): |Returns the customer ID |

---

### Class No. 2

**Class Name:** Order

**Purpose:**  
To store the items the customer has ordered

#### Attributes

| Attribute | Description |
|---|---|
|Items : list|The items the customer has ordered|
|Order_ID : str |The ID of the order, helps in queuing the orders |
|Total_price : float|The total price of all the items in the order|

#### Methods

| Method Name | What does it do? |
|---|---|
|add_item(item):|Adds items to the items list |
|remove_item(item):|Removes items from the items list|
|finish_order():|Removes the order from the queue|
|get_order_id():|Returns the order ID|
|get_total_price():|Returns the total price|

---

### Class No. 3

**Class Name:** Item

**Purpose:**  
The item that will be ordered (ex: chicken, milktea)

#### Attributes

| Attribute | Description |
|---|---|
|Name : str |Name of the item |
|Price : float |The price of the item |
|Inventory :int |How many of the item is available; if zero, item is unavailable to order |

#### Methods

| Method Name | What does it do? |
|---|---|
|get_name(): |Returns the item name |
|get_price(): |Returns the item price |
|check_stock(): |Returns the availability of the item (True or False) |

---

**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1   |Customer |  Composition |  Order   | The order is dependent on the customer, and is defined by the customer.|
| 2   |Order    |  Aggregation |  Items   | The order contains items, often multiple. |

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.
