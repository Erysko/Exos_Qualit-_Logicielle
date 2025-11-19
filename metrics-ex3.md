Class: Bank
LOC: 203
WMC: 45
CBO: 12
LCOM: 412
Quick notes:
Very large class, high coupling, high LCOM : very low cohesion

Class: BankAccount
LOC: 223
WMC: 45
CBO: 18
LCOM: 469
Quick notes:
Very high complexity, very high LCOM : very low cohesion 

Class: Person
LOC: 273
WMC: 40
CBO: 21
LCOM: 324
Quick notes:
High coupling, high LCOM : low cohesion

1) Which class has the highest WMC?
    ⇒ BankAccount (WMC = 45)
2) Which class has the highest CBO?
    ⇒ Person (CBO = 21)	

3) Looking at WMC + CBO + LCOM together, which one class would you worry about most for future maintenance, and why?
    ⇒ BankAccount is the riskiest class. It has the highest combination of complexity, high coupling, and extremely poor cohesion.
