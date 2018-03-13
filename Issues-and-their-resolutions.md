Issue: Account variable type, Should it be there?
Resolution: 
Justification:
--------------------
Issue: Account relationships don't make sense
Resolution: Account changed to abstract potentially implementing an interface class
Justification: Token needs to have an account however everything goes via anonymous or normal accounts thus Account doesnt actually exist.
--------------------
Issue:Normal account doesn't have a password
Resolution: Password added to normal account and accountPassword renamed to accountPin for clarity
Justification: Normal account should have a password allowing the users to log on remotely via a website/app which should have a separate username and password to the smart cards id & pin
--------------------
Issue: (UI) Main menu has cancel and logout button?
Resolution:Removed cancel button
Justification: Its redundant the buttons both do the same thing.
--------------------
Issue:(UI) Top-up only allows fixed amount increments for top-up
Resolution: Allowed user to enter custom amount.
Justification: Fixed amounts seems silly for top-up using a card.
--------------------
Issue: Type is a string
Resolution: Changed type to enum
Justification: No longer need to type cast randomly throughout the program just get back and enum
--------------------
Issue:
Resolution:
Justification:
--------------------
Issue:
Resolution:
Justification:
--------------------
Issue:
Resolution:
Justification:
--------------------