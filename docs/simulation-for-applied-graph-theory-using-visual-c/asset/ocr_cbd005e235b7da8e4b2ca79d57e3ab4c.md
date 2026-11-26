```
case 13:
    i=1; j=4; break;
case 14:
    i=2; j=4; break;
case 15:
    i=3; j=4; break;
case 16:
    i=4; j=4; break;
}
if (k<=nBusyPE+nNewBusyPE)
    dc.SelectObject(spRed);
else
    dc.SelectObject(spBlue);
dc.Rectangle(amp[i][j].rect);
dc.SetTextColor(RGB(0,0,0));
s.Format(L"%d", BusyPE[k]);
dc.TextOut(mpe[i][j].home.x+10, mpe[i][j].home.y+4, s);
q=pe[i].lastJob;
dc.SetTextColor(RGB(0,0,220));
s.Format(L"%d", q);
dc.TextOut(mpe[i][j].home.x+10, mpe[i][j].home.y+20, s);
}
}
```

# ## 8.3 Task Scheduling on Multiprocessor Systems

A complete computer program has dozens of codes that represent instructions to the computer in solving a problem. The codes may be written in primary languages like C++, C#, and Java, or secondary languages such as MATLAB®, Mathematica, and Maple. A big program may have thousands of lines of codes that require a fast computer for processing. The execution of codes in the program may become slow especially if they involve many mathematical routines for handling large arrays, images, and graphics. A sequential computer, such as a desktop or a laptop, may not be suitable for this task because the computer only has a single processor to handle all the complex operations. The processing may be too slow and not good enough to meet the program requirement. A computer with many processors can do the job better as the job can be distributed to many processors instead of one for a faster and reliable result.

The codes in a complete computer program can be partitioned into several tasks or routines. A task, in this case, may represent a single job that is independent of other tasks. The task is a set of codes created specifically to tackle a small part of the problem. For example, the computer routine for finding the inverse of a matrix is a task while a routine for determining a square array is diagonal is another task. The magnitude of the task is called its length and is measured in unit of time of execution. Obviously, the tasks in a program have different lengths depending on the complexity of the job they are doing. A task for computing the inverse of a matrix of size 100 × 100 will definitely take longer to complete than another task that adds two matrices. Therefore, the former has a larger length than the latter. A single big program may have hundreds of small tasks where each is specialized to do one piece of a job.