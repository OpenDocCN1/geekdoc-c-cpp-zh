```
set(pr1,'LineStyle','-','LineWidth',1.5,'Color','k','MarkerSize',6)
xlabel('Length of the Pipe (ft)','Fontsize',12)
ylabel('Pressure Drop (psia)','Fontsize',12)
```

Before concluding that the final model is valid, this step must be repeated until the desired actual behavior is obtained by changing the training parameters in the `gmdhbuild.m`.