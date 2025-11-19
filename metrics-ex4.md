Issue 1 : 
Rule name : Null pointers should not be dereferenced (java:S2259)

File and line : BankAccount.java L161

Explanation : 
The method tries to call a variable that hasn't been properly initialized yet and is just pointing to nothing. When that happens, it crashes that part of the program.

Issue 2 :
Rule name : Unused method parameters should be removed (java:S1172)

File and line : Bank.java L191

Explanation : 
Our registerAccount method is asking for account numbers and other details, but the code inside don't actually use any of those values. This can be confusing for anyone using the method.

Issue 3 : 
Rule name : Private fields only used as local variables in methods should become local variables (java:S1450)

File and line : BankAccount.java L22

Explanation : 
When the value of a private field is always assigned to in a class' methods before being read, then it is not being used to store class information. Therefore, it should become a local variable in the relevant methods to prevent any misunderstanding.

------

Fixes suggested : 
Issue 1 : Following the suggested fixes of SonarQube
public int loadFromText(String text) {
        int accountsLoaded = 0;
        Bank accManager = new Bank();
        FileInputStream fis = null;
        Scanner fileScanner = null;
        try {
            fis = new FileInputStream(text);
            fileScanner = new Scanner(fis);
            while (fileScanner.hasNextLine()) {
                fileScanner = new Scanner(fis);
                BankAccount tmpAccount = new BankAccount();

Issu 2 : Simply remove the parameters from the method definition