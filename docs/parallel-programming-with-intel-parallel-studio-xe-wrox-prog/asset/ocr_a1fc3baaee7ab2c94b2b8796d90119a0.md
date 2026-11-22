> No: set state = Not a problem
>
> Yes: set state = Confirmed
>
> When you fix a Confirmed issue, set state = Fixed
>
> If the tool sees a New issue again, state = Not fixed
>
> This means it's still uninvestigated, just not new.
>
> If the tool sees a Fixed issue again, state = Regression
>
> This means your fix didn't work.
>
> Each problem is either Investigated or Not investigated.
>
> You will never come to a point where no problems exist. For example, there will always be false positives that you mark as Not a problem.
>
> The goal is to have all problems Investigated.
>
> When viewing the results in Inspector XE, it is good practice to filter the results so that only the Not investigated problems are displayed.

![](bbox=[0.15, 0.45, 0.8, 0.68])

FIGURE 5-7: Tracking the investigation status

Table 5-2 describes each state.

# TABLE 5-2: Problem States

| STATE | DESCRIPTION | CLASSIFICATION |
|---|---|---|
| New | A new problem. This state is set by the analysis tool and not the user. | Not investigated |
| Not fixed | A problem from a previous analysis, either New or Not fixed. This state is set by the analysis tool, not the user. | Not investigated |