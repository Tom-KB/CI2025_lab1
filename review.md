## review (francesco Liaci - s349552)

The code works and exploits two search approaches, hill climbing and simulated annealing, together with several variants of the tweak function to diversify the search even more

The hill climbing algorithm iteratively improves the current solution accepting better moves and the code even detects if a plateau is reached (i.e. a certain number of steps without fitness improvement) or when we hit the iteration limit and stops. The simulated annealing approach instead exploits the probabilistic acceptance of worse solutions. There is also a plot for each implementation showing the evolution of fitness over steps

Comparing the results across the three problems, both algorithms perform similarly on smaller instances (problem 1 and 2) and get nearly identical fitness values. As the problem size increases (problem 3) simulated annealing tends to perform slightly better on average (or at least the results are much more stable) thanks also to its ability to escape local optima. The richer tweak function (Addition + Move + Removal + Swap) seems to be the best choice for both algorithms, because it shows more diversity in generating the neighborhood 

An improvement could be to introduce an adaptive cooling in the simulated annealing part. Right now the temperature decreases at a fixed rate but, for instance, if the algorithm doesn’t find any improvement for a while the temperature could decrease more slowly to allow more exploration. The code already includes a function to detect a plateau but it could be also a good idea to add random restarts, so when the algorithm detects that it has been on a plateau for too long it restart the search from a new random valid solution, without throwing away the progress reached
