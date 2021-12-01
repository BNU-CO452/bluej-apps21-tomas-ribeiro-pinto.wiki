## Java IDEs
This is the first app that has a user interface, and therefore does not need to use the BlueJ Object-Bench which is a unique feature of BlueJ.
Some students might like to switch to a professional Java IDE at this point.  The recommended IDE is IntelliJ, please read the [Java IDE wiki page](https://github.com/BNU-CO452/BlueJ-Apps/wiki/Java-IDEs) and use this [IntelliJ Template Repository](https://github.com/BNU-CO452/IJ-App214-stock/tree/master)

![IJ Image](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/IntelliJ_IDEA2.jpg)

## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the ProductList which contained a list of products that were being delivered and sold.

This application uses the **StockDemo**, **ProductList** and **Product** classes from App03 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.  The StockDemo is used to provide test data in the form of a list of 10 products.  Please use "Add class from file" in BlueJ to copy those classes from App21-03-products into the App21-04-stock folder and then restart BlueJ if you are using it.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

## Requirements
### "Running" a Java Program 
The application should be a standard Java Application with a **Program** class and a main() method which can be used without creating a Program object.
The main() method in the Program class should create a **StockApp** which can print out a simple heading with the name of the application and the author name (you) and a menu of choices for the user.  It should look something like what is shown below   
~~~java
public class Program
{
    private static StockApp app;
    
    public static void main(String[] args)
    {
        app = new StockApp();
        app.run();
    }
}
~~~
  
Most methods accessed by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the user that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.

### Basic Requirements - User Menu

The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** Product to Product List
2. **Remove** Product by ID
2. **Print** all the products 
3. **Quit** the application

### Main Requirements

Once the basic menu is working then extend the menu to offer the following additional features.  
You may want to use the **StockDemo** class to add more products to the stock to make testing easier.

1. **Remove** find a product by id and remove it from stock list.
2. **Buy** a quantity of product (between 1 and 10)
3. **Sell** a quantity of product (between 1 and 10)
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low (between 1 and 5)
8. **Quit** the application     

### Advanced Requirements
1. **Re-Stock** Re-stock all the low stock items up to a set minimum level

![Advanced Requirements](https://github.com/BNU-CO452/bluej-apps21-tomas-ribeiro-pinto/blob/master/app214-stock_app_intelliJ/advanced-requirements.png)

~~~java
public class Program
public void restock()
{
    for(Product product: stock)
    {     
        if(product.getQuantity() < 30)
        {
            product.increaseQuantity(30-product.getQuantity());
        }
    } 
}
~~~

## Program Design
### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/BNU-CO452/bluej-apps21-tomas-ribeiro-pinto/blob/master/app214-stock_app_intelliJ/usecase-diagram.jpg)

### UML: Class Diagram (10 marks)

#### Visual Paradigm
Visual Paradigm is a full CASE (Computer Aided Software Engineering) tool that can generate code from diagrams and diagrams from code.  Only the Standard Edition and above can create a class diagram from java code.  So you can use that by downloading and installing the 1 month free trial edition or use the Enterprise Edition from BucksAnywhere.   

Please watch this video [How to Create Class and Use Case Diagrams using Visual Paradigm](https://www.youtube.com/watch?v=_eiKjYQ99ZM&feature=youtu.be&ab_channel=DerekPeacock)

![UML: Class Diagram](https://github.com/BNU-CO452/bluej-apps21-tomas-ribeiro-pinto/blob/master/app214-stock_app_intelliJ/class-diagram.png)   
## Testing

### Black Box Testing (10 marks)

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Print products | "print" | 10 Products printed | Printed Successfully | |
| 02 | Quit App | "quit" | Application ends | Quit option was successfully executed | I have introduced a goodbye message to the user when quitting the application |
| 03 | Add Product | "add", new ID and name | Product added | Product was added successfully to the list | |
| 04 | Add Product | "add", existing ID | Error Message | No error message displayed | Code had to be added to avoid users overwriting existing products (See code after test files) |
| 05 | Remove Product | "remove", existing ID | Product Removed | Product removed with success | |
| 06 | Remove Product | "remove", non-existing ID | Error Message | Removing non-existing ID displayed the correct error message | |
| 07 | Buy Product | "buy", id = 102, amount = 4 | Stock increased by 4 | Stock increased successfully | |
| 08 | Sell Product | "sell", id = 102, amount = 4 | Stock decreased by 4 | Stock decreased successfully | |
| 09 | Search Products | "search", name = "sam" | Products that match "sam" | Samsung phone match was returned as expected | |
| 10 | Low stock Products | "low stock", quantity = 1 | List of low stock products | Low stock list was printed | |
| 11 | Re-stock Products | "re-stock", quantity = 1 | List of products re-stocked | There was no option to restock the products by a specific amount | This feature was also added after the testing |


[Tests 1 to 6.txt](https://github.com/BNU-CO452/bluej-apps21-tomas-ribeiro-pinto/blob/master/app214-stock_app_intelliJ/tests/test_stage1-6.txt)   
[Tests 7 to 11.txt](https://github.com/BNU-CO452/bluej-apps21-tomas-ribeiro-pinto/blob/master/app214-stock_app_intelliJ/tests/test_stage7-11.txt)   

### Added code after unsuccessful testing:

*Testing Stage 4:* Adding an already existing product ID - Code added to display error message:
~~~java
public class Program
        else if(choice.equals("add"))
        {
            int id = reader.getInt(ANSI_GREEN_BACKGROUND + "Please enter the ID for the product desired" + ANSI_RESET);
            String name = reader.getString(ANSI_GREEN_BACKGROUND + "Please enter the name for the new product" + ANSI_RESET);
            Product product = new Product(id, name);
            if (stock.findProduct(id) != null)
            {
                System.out.println(ANSI_RED_BACKGROUND + "Operation denied! There is already a product with that same id..." + ANSI_RESET);
            }
            else
            {
                stock.add(product);
                System.out.println(ANSI_YELLOW_BACKGROUND + "The product " + product.getName() + " has been added to the product list" + ANSI_RESET);
            }
        }
~~~

*Testing Stage 11:* Re-stocking products in low-stock list by 1 - Code added to perform operation in StockList class:
~~~java
    /**
     * Re-stocking all the products listed in the low stock level list by a specific quantity
     */
    public void restockby(int amount)
    {
        for(Product product: stock)
        {
            if(product.getQuantity() < 30)
            {
                product.increaseQuantity(amount);
            }
        }
    }
~~~
Code added in StockApp class:
~~~java
        else if(choice.equals("restock"))
        {
            int amount = reader.getInt(ANSI_GREEN_BACKGROUND + "Please enter the amount you want to re-stock all the products in low stock by" + ANSI_RESET);
            stock.restockby(amount);
        }
~~~

[Further tests.txt](https://github.com/BNU-CO452/bluej-apps21-tomas-ribeiro-pinto/blob/master/app214-stock_app_intelliJ/tests/test_stageAdd.txt)

## Evaluation (10  Marks)
*Imagine that Amazon were considering switching to use your java application, name the 5 most important features that you would need to add in order for it to be useable to Amazon*
1. Amazon operates with multiple currency. There is no currency or price attribute in each product.
2. There should be a financial report with a history of what product and how many units were sold during a business day.
3. Amazon operates with a customers database, which is not included in this version of the app.
4. There is a need to know to what address the product should be sent and that is also not possible to do at the moment.
5. In future versions, the menu should be simplified and have a better graphical approach for user-friendly use.