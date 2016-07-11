1. Aha -- at the very bottom it produces something called results.jpeg! (Note that there are two orange boxes -- the data flow arrows in red will tell you which are inputs and which are outputs.)

2. Hmm -- that call to grid.arrange appears to have a bunch of inputs: s5.fig.nine, s5.fig.end, s5.fig.age, and s1.results.

3. It seems that line 170 (the Bayesian model averaging) is generating the warning message. (Note that the first number that appears in each node is a node identifier, not the line number. The line numbers appear at the end of each line in square brackets. If you are not seeing these, then clock on preferences and select "Show line numbers in node labels."

4. The warning is coming from the BMA library (Bayesian model average), and it doesn't look like we can peer inside that function, so we're kind of stuck on that one.

5. It seems that s5.fig.age is the one that is wrong.

6. Aha, the input file is study-5-pnas-19017.csv!
