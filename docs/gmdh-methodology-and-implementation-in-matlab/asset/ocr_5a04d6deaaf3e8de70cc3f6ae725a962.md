```
end

l = 1/y;
if dS>0, ds=-1e300; break, end
end % while INTERNAL CYCLE LOOP
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

if fin, break, end
if dS>Rh+dq
l=1/2;
if l<1c, l=0; end
end

SS=SSP; x=s; r=rd;
[A,v] = getFV(FUN,JAC,x,r,epsx);
X = X+A*v;

end % while END OF MAIN ITERATION CYCLE
% *****************************
if fin>0
if dS>0
SS = SSP;
x = s;
end
end
end

if ipr~=0
disp('~');
feval(printf,sign(ipr),cnt,res,SS,x,dx,1,lc)
end

xf = x;
if trcXY.XY(:,cnt+2)=x; end
if trc.cnt+3(end) = []; end
if res>=maxit, cnt=maxit; end
return

if nargin==0 & nargout==0
help LMFsqman
return
end
```

The main code for the Jacobians' matrices can be shown as follows:

```
function J = finjac(FUN,r,x,epsx)
% FIMJAC Numerical approximation to Jacobi matrix
%
rc = r(:);
lx = length(x);
J = zeros(length(r),lx);
for k = 1:lx
dx = 25*epsx(k);
xd = x; xd(k)=xd(k)+dx;
xd(k)=feval(FUN,xd);
r
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
J(:,k)=((rd(:)-rc(:)/dx);
```