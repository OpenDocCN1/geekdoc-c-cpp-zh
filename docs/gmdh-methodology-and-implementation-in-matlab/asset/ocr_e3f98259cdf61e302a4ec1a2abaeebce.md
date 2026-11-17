```
```matlab
set(gcf, 'color', 'white')
axis square
title('Predicted Pressure Loss va. Measured Pressure Loss');
xlabel('Measured Pressure Loss "psig"');
ylabel('Predicted Pressure Loss "psig"')
legend('Testing set', 'location', 'Northwest')
% Adding Reference Line with 45 degree slope
line([0 ; 300], [0 ; 300])
XMIN; Select the y-value based on your data limits
% Evaluating the correlation coefficient for testing set:
%
Rttl=corrcoef(ftst,fst);
Rttl=min(Rttl(:,1));
good=(1-correlation coefficient = (' num2str(Rttl) '));
hold
```
```

Plotting the histogram of the errors distributions can give better view for the data set performance in terms of the possible errors ranges. The histogram for training set is shown in Fig. B.5. The coding for this part is as follows.

```
```matlab
% plotting the histogram of the errors for training set:
%
figure
```
```

![](bbox=[0.2, 0.55, 0.8, 0.85])

Fig. B.5. Training set performance (histogram-error distribution).