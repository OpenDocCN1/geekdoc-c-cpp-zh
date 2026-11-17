```
end
end
%%%%% OPTIONS %%%%%%
X = varargin{1}; % function handle
FUN = varargin{1}; % function handle
if ~ (isvarname(FUN) | isa(FUN,'function_handle'))
error('FUN Must be a Function Handle or M-file Name.')
end
xc=varargin{2}; % Xo
if ~ exist('options','var')
options = LMnlpsquan('default');
end
end
if nargin>=2 % OPTIONS
if isstruct(varargin{3})
options=varargin{3};
else
for i=3:2:size(varargin,2)-1
options=LMnlpsquan(options, varargin{i},varargin{i+1});
end
end
end
else
if ~ exist('options','var')
options = LMnlpsquan('default');
end
end
end
%%%%% INITIATION OF SOLUTION %%%%%%
x = xc(:);
n = length(x);
epx = options.XTol(:);
le = length(epx);
if le==1
epx=epx*ones(n,1);
else
end
end
fprintf('[Dimensions of vector epx ' ,num2str(le),'~ = ',num2str(1x1));
end
epst = options.FunTol(:);
ipr = options.Display;
JAC = options.Jacobian;
maxit = options.MaxIter; % maximum permitted number of iterations
prmlev = options.Print;
f = feval(FUN,x);
[A,v] = gradv(FUN,JAC,x,r,epax);
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
SS = x'*r;
res = 1;
cnt=0;
trcKY = options.Trace; % iteration tracing
if trcKY
```