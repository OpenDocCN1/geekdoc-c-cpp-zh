```
```
fprintf (fout2,'\%n 8.3f ', ysave(i));
fprintf (fout3,'\%n 8.3f ', yy);

end %if
end % for
fprintf (fout,'\%n Testing MSE error =%8.3f \%n',mean(error(:,1)));
fprintf (fout,'\%n Testing PDiff error =%8.3f \%n',mean(error(:,2)));
%end

% The Ivakhnenko polynomial is printed only if it is a simple quadratic
if (iter==1)
fprintf (fout1,'\%n Ivakhnenko polynomial\n');
fprintf (fout1,'\%n y = a + bu + cv + duvu + evv^2 + fuvu \%n ');
fprintf (fout1,'\%n W1 = s = Xf, b = Xf, c = Xf, d = Xf, e = Xf, f =
tree(1,1,1),tree(1,1,2),tree(1,1,3),tree(1,1,4),tree(1,1,5),
tree(1,1,6));
fprintf (fout1,'\%n u = x[Xd], v = x[Xd]',itr(2),itr(3));
%end

%Close files
fclose(fout1);
fclose(fout2);
fclose(fout3);

%print on screen
disp (' # Observed Estimate Diff PercDiffError');
disp (' ------------------------------------------------');
for i=1:n
XX = sprintf (' \%d %8.3f %8.3f %8.3f %8.3f ', i, ysave(i), out(i), diff(i),
percent_diff(i));
disp (XX)
end
end

YY1=sprintf('\%n Testing MSE error =%8.3f \%n',mean(error(:,1)));
YY2=sprintf('\%n Testing PDiff error =%8.3f \%n',mean(error(:,2)));
disp (YY1)
disp (YY2)
% The Ivakhnenko polynomial is printed only if it is a simple quadratic
disp ( ' Ivakhnenko polynomial ');
disp (' W1 = s = Xf, b = Xf, c = Xf, d = Xf, e = Xf, f =
tree(1,1,1),tree(1,1,2),tree(1,1,3),tree(1,1,4),tree(1,1,5),
tree(1,1,6));
W2 = sprintf ('\%n u = x[Xd], v = x[Xd]',itr(2),itr(3));
disp (W1)
disp (W2)
```
```