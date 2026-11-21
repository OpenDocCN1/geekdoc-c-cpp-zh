```
unique_ptr < double[] > TR = make_unique < double[] > (numTeams);
double *teamResults = TR.get ();
#pragma omp target data map(tofrom: teamResults[0:numTeams])
#pragma omp target teams num_teams(numTeams)
{
int teamID = omp_get_team_num ();
#pragma omp distribute parallel for reduction(+:teamResults[teamID])
for (int i = 1; i <= div; i++)
{
double x = st + i * step;
teamResults[teamID] += testf (x);
}
}
// consolidate partial results
for (int i = 0; i < numTeams; i++)
localRes += teamResults[i];
}
localRes += (testf (st) + testf (en)) / 2;
localRes *= step;
return localRes;
}
...
```

The key points of the above program are:

+   • The intrateam reduction results are saved in an array created before entering the target section, using a smart pointer on line 9. The make_unique function template initializes all the array elements to zero.
+   • The TR array is moved to the device before the computation and retrieved after the device computation is complete with the “target data” directive on line 11. This directive is explained in the next section.
+   • To signal to OpenMP that TR points to an array, it is cast to a regular pointer on line 10.
+   • The initial thread of each team identifies the team it belongs to on line 14. Subsequently all threads in that team reduce the results of the for loop execution in the teamResults[teamID] element, as instructed by the reduction clause of line 15.
+   • The number of teams is explicitly controlled by the num_teams clause on line 12. One could settle for the number of teams created by default by the OpenMP runtime; however, it must be ensured that enough space is allocated in the TR array.
+   • The intrateam results are accumulated by the host at lines 23–24.
+   • One minor difference with Listing 8.3 that is not easily distinguished above is that the function to be integrated is hardcoded on line 19 instead of passed as a parameter. Otherwise a runtime error is produced as the host does not have a reference to the device-side testf function.