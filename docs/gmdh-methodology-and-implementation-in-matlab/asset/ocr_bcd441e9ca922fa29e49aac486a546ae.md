![](bbox=[0.2, 0.1, 0.8, 0.45])

Fig. B.7. Testing set performance (histogram-error distribution).

hold

The histogram for testing set is shown in Fig. B.7. The coding for this part is as follows.

```
% plotting the histogram of the errors for testing set:
%
figure(Etc1,10)
histfit(Etc1,10)
xlabel('Error');
set(findobj(gca,'Type','patch'),...
'FaceColor','w','EdgeColor','k')
title('Error Distribution for Testing Set (Polynomial GMDH Model)');
legend('Testing set')
xlabel('Error');
ylabel('Frequency')
set(gcf, 'color', 'white')
hold
```

Estimating the residuals for each set offers an invaluable graphical means to check model performance for each individual data set. The residual values will be calculated for training, validation and testing. The residuals for training set is shown in Fig. B.8. The coding for this part is as follows.