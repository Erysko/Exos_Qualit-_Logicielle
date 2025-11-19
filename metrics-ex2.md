Chosen method: withdraw(...)
Note its cyclomatic complexity value from the plugin (if shown) = 2
In the file as comments, mark where each decision point is (each if, else if, switch, loop, etc.).


    public boolean withdrawMoney(double withdrawAmount) {
        if (withdrawAmount >= 0 //Decision 1 && balance >= withdrawAmount //Decision 2 && withdrawAmount < withdrawLimit //Decision 3  && withdrawAmount + amountWithdrawn <= withdrawLimit)//Decision 4 {
            balance = balance - withdrawAmount;
            success = true;
            amountWithdrawn += withdrawAmount;
        } else {
            success = false;
        }
        return success;
    }

In 3–5 sentences, propose a refactoring that would reduce complexity, for example:
Which part would you extract into a helper method?
What name would you give this helper?

⇒ The validation of withdrawal amount could be moved to a helper named isWithdrawalValid. This method would return a boolean indicating if all withdrawal conditions are met. Extracting this logic simplifies withdrawMoney to mainly perform the withdrawal and update balances, making it easier to maintain and test.

