Welcome to the java-banking-system wiki!

## Main method
* An instance of the BankAccount object is created with the parameters.
* showMenu() method is called for the created instance.

## Variables
* balance (double) : amount remaining in the account.
* previousTransaction (double) : the last trasaction of the account.
* customerName (string) : name parsed into the constructor method.
* customerId (string) : ID parsed into the constructor method.

## Methods
* A constructor method parses the parameters taken from the instance.
* Non-static void methods are created.
* Created methods are as follows :

### deposit()
* A double value named amount is entered as the parameter.
* Despositted amount is added to the balance.
* previousTransaction is set as a positive value since it is an addition to the balance of the account.

### withdraw()
* A double value named amount is entered as the parameter.
* A condition is specified so that money can't be withdrawn if the Balance is 0.
* Amount withdrawn is deducted from the balance.
* previousTransaction is set as a negative value since it is a subtraction from the balance of the account.

### getPreviousTransaction()
* This method checks whether the previousTransaction variable is greater or less than zero and displays the previousTransaction as required.
* If the previousTransaction is less than zero, withdrawn amount is shown.
* If the previousTransaction is greater than zero, depositted amount is shown.
* If neither is available, it diplays that no transaction has occured.
* Math.abs() method is used to show the absolute value instead of the negative value.

### showMenu()
* Displays all the options available to operate the banking system.
* Switch cases for each operation done by the user is also coded in this method.