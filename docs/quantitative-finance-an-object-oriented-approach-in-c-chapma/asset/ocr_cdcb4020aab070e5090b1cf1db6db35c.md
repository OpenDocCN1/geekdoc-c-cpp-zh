```
Array<double,2> paths(8,4);
paths = 1.00, 1.09, 1.08, 1.34,
    1.00, 1.16, 1.26, 1.54,
    1.00, 1.22, 1.07, 1.03,
    1.00, 0.93, 0.97, 0.92,
    1.00, 1.11, 1.56, 1.52,
    1.00, 0.76, 0.77, 0.90,
    1.00, 0.92, 0.84, 1.01,
    1.00, 0.88, 1.22, 1.34;
Array<double,1> T(4);
T = 0.0, 1.0, 2.0, 3.0;
double K = 1.10;
Payoff put(K,-1);
boost ::function<double (double)> f;
f = boost ::bind(std ::mem_fun(&Payoff ::operator()), _put_, _1);
FlatTermStructure ts(0.06,0.0,10.0);
Array<double,3> genpaths(8,4,1);
genpaths(Range ::all(),Range ::all(),0) = paths;
Array<double,2> numerical_values(8,4);
for (i=0;i<4;i++) numerical_values(Range ::all(),i) = 1.0/ts(T(i));
boost ::function<double (double,const Array<double,1>&)> payoff = boost ::bind(LSArrayAdapter<_-1,2,f,0>);
vector<boost ::function<double (double,const Array<double,1>&)> > basisfunctions;
int degree = 2;
for(int i=0;i<degree;i++) {
    p(0) = 1;
    add_polynomial_basis_function(basisfunctions,p); }
LongstaffSchwartzExerciseBoundary
    gens(T,genpaths,numerical_values,payoff,basisfunctions);
Array<double,2> genpath(4,1);
Array<double,1> num(4);
for (i=0;i<8;i++) {
    genpath = gens.paths(1,Range ::all(),Range ::all());
    num = numerical_values(i,Range ::all());
    MCestimate += gens.apply(genpath,num); }
std::cout << MCestimate.mean() << std::endl;
```

# Listing 7.19: Longstaff/Schwartz toy example using LongstaffSchwartz-ExerciseBoundary

of t and the underlying financial variables at time t (contained in the Array finvars)

+   • a std::vector of

```
boost ::function<double (double t,
const Array<double,1>& finvars)
```