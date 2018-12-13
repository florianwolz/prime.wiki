Prime is planned to also support distributed computing on Kubernetes clusters. For this,
we provide a helm chart.yml that allows to spin up the Prime workers on a cluster.

The following calculational steps are executed:

 - Calculate the intertwiners and remaining input coefficients
 - Calculate the output coefficients
 - Calculate the separate basis tensors to a given index structure
 - Contract with the constant intertwiners and run the Gauß algorithm to select a basis from the
   list of tensors
 - Give all the tensors a unique variable
 - Turn the constant coefficients into a polynomial in phi
 - Turn all the closure equations into linear equations for the variables

TODO: Elaborate more