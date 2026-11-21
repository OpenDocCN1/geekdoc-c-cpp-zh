Now you have the opposite problem — being too specific. Now only local doctors have access. You want ER doctors to have access, too. You need a way to define exactly who has access to the record.

# Compartment security

Ideally, you want to use Boolean logic as shown in Listing 12-3.

This use of AND logic on roles is typically managed through named compartments. In Listing 12-3, you have a job role compartment and a department compartment.

# Listing 12-3: Doctor AND EmergencyRoom: read

```
Patient: Name: Leo Powler, Address: 12 Swansea, DoB: 06/March/2014
Permissions: EmergencyRoom AND Doctor: read
BirminghamSurgery AND Doctor: read+write

External Directory System
Role EmergencyRoom: Dr Kerse, Dr Shelby, Dr Death
Role Doctor: Dr Dye, Dr A Trainee, Dr Kerse, Dr Shelby, Dr Death
Role BrimingtonSurgery: Dr Dye, Dr A Trainee
```

Forcing all role assignments to use AND logic is very restrictive, so systems instead use this logic: If any assigned roles are within a compartment, then ensure that the user has ALL compartmental roles; otherwise, ensure that the user has ANY of the non-compartmentalized assigned roles.

Table 12-1 shows the roles needed in this scenario when using compartment security. Here Jane the Junior Doctor who works in the Children's Ward is trying to access (read) documents.

| Record | General Roles | Department Compartment | Job Role Compartment | Result |
| :--- | :--- | :--- | :--- | :--- |
| HR Policy | Employee | - | - | Read allowed |
| Charlie Child's Ward Notes | Employee | - | Doctor | Read allowed |
| Children's Ward Procedures | Employee | Children's Ward | - | Read allowed |
| John Doe's SCR | Employee | Emergency Room | Doctor | Read denied |