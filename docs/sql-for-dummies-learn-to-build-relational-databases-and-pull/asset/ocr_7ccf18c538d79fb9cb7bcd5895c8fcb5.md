| ProjectName | EmpID |
|---|---|
| X-63 Structure | 1 |
| X-64 Structure | 1 |
| X-63 Guidance | 2 |
| X-64 Guidance | 2 |
| X-63 Telemetry | 3 |
| X-64 Telemetry | 3 |

| Skill | EmpID |
|---|---|
| Mechanical Design | 1 |
| Aerodynamic Loading | 1 |
| Analog Design | 2 |
| Gyroscope Design | 2 |
| Digital Design | 3 |
| R/F Design | 3 |

From the tables, you can see that Ferguson has worked on X-63 and X-64 structure design and has expertise in mechanical design and aerodynamic loading.

Now suppose that, as a manager, you want to see all the information about all the employees. You decide to apply an equi-join to the EMPLOYEE, PROJECTS, and SKILLS tables:

```
SELECT *
FROM EMPLOYEE E, PROJECTS P, SKILLS S
WHERE E.EmpID = P.EmpID
AND E.EmpID = S.EmpID ;
```

You can express this same operation as an inner join by using the following syntax:

```
SELECT *
FROM EMPLOYEE E INNER JOIN PROJECTS P
ON (E.EmpID = P.EmpID)
INNER JOIN SKILLS S
ON (E.EmpID = S.EmpID) ;
```