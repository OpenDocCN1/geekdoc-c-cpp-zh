| agent specialty ID | agent ID | specialty ID |
|---|---|---|
| 1 | 1 | 2 |
| 2 | 1 | 3 |
| 3 | 2 | 1 |
| 4 | 2 | 6 |
| 5 | 3 | 2 |
| 6 | 4 | 4 |
| 7 | 4 | 5 |

# Interpreting the agent_specialty Table with a Query

Of course, the agent_specialty table is not directly useful to the user, because it contains nothing but foreign key references. You can translate the data to something more meaningful with an SQL statement:

```
SELECT
agent.name as 'Agent',
specialty.name as 'Specialty'
FROM
agent, specialty, agent_specialty
WHERE agent.agentID = agent_specialty.agentID
AND specialty.specialtyID = agent_specialty.specialtyID;
```

It requires two comparisons to join the three tables. It is necessary to forge the relationship between agent and agent_specialty by comparing agentID values. It's also necessary to secure the bond between specialty and agent_specialty by comparing the specialtyID fields. The results of such a query show that the correct relationships have indeed been joined, as you can see in Table 11.20.

The link table provides the linkage between tables that have many-to-many relationships. Each time you want a new relationship between an agent and a specialty, you add a new record to the agent_specialty table.