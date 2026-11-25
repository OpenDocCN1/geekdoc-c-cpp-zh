```
LSExerciseStrategy<LongstaffSchwartzExerciseBoundary>
exercise_strategy(boundary);
MCMappingGeometricBrownianMotion,Array<double,2> >
mc_mapping(exercise_strategy,gbm,ts,numeraires_index);
boost::function<double (Array<double,2>)> func =
boost::bind(MCMappingGeometricBrownianMotion,
Array<double,2>,
&mc_mapping,_1) ::mapping,
MCGeneric<Array<double,2>,double,
RandomArray<ranlib::NormalUnit<double>,double> >
mc(func,random_container);
MCGatherer<double> mcgatherer;
size_t n = minpaths;
boost::math::normal normal;
double d = boost::math::quantile(normal,0.95);
cout << "Paths,MC value,95% CI lower bound,95% CI upper bound"
<< endl;
while (mcgatherer.number_of_simulations()<maxpaths) {
mc.simulate(mcgatherer,n);
cout << mcgatherer.number_of_simulations() << ',',
<< mcgatherer.mean() << ',',
<< mcgatherer.mean()-d+mcgatherer.stdev() << ',',
<< mcgatherer.mean()+d+mcgatherer.stdev() << endl;
n = mcgatherer.number_of_simulations(); }
```

Listing 7.21: Pricing an American put option using LongstaffSchwartzExerciseBoundary and the generic Monte Carlo algorithm implementation

numbers — typically, z will be an Array<double,2>>). The first version of the operator() generates the realisations under the martingale measure associated with taking the savings account as the numeraire (corresponding to deterministic discounting in the present example), while the second version uses the martingale measure associated with a chosen numeraire — in the case of GeometricBrownianMotion, the variable numeraire_index allows us to choose one of the assets as the numeraire

The constructor of MCTrainingPaths then takes as arguments

+   * an instance of the class representing the underlying stochastic process
+   * the set of time points for which realisations of the stochastic process are to be generated
+   * the number of paths to be generated
+   * an instance of the random variable generator
+   * the initial TermStructure
+   * the numeraire_index

The thus constructed instance of MCTrainingPaths is then used to instantiate a LongstaffSchwartzExerciseBoundary via