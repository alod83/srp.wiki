# Ship Route Prediction 

The directory `srp` implements a ship route prediction (SRP) algorithm based on different multiclass classification algorithms:
* [K-Nearest Neighbor](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm)
* One-vs-One
* One-vs-Rest
* Naive Bayes: Bernoulli and Gaussian
* Decision Tree
* Support Vector Machines (SVM)
* Kernel Approximation
* SGD

## Usage
First of all, be sure that all the SQL tables contained in the folder `dump` (located in the root directory) are loaded in your SQL server. Then modify the file `config.ini` with your parameters. 
Finally run the following steps:
* `python setup.py` to setup the system, split data in training and testsets and calculate next status
* `python train.py` to train the algorithm
* `python predict.py -l latitude -n longitude -c heading -s speed -b basic_class -a algorithm` to predict the next status.

## Predict
The predict script receives the following parameters as input:
* -l latitude - the value of the latitude (mandatory)
* -n longitude - the value of the longitude (mandatory)
* -c heading - the value of the heading (mandatory)
* -s speed - the value of the speed (mandatory)
* -b basic_class - the value of the basic class of the ship (0 - small ship, 1 - big ship) (mandatory)
* -a algorithm - the algorithm which must be used for prediction (optional, default value is knn). Allowed algorithms are: knn, gaussian-nb, bernoulli-nb, sgd, kernel-approx, linear-svm, decision-tree, one-vs-rest, one-vs-one.

The output of prediction is a GeoJSON object with the following structure:
`{
"type": "FeatureCollection",
    	"features": [
{ 
  		"type": "Feature",
         		"geometry": {
           			"type": "Polygon",
           			"coordinates": [ [ [X1,Y1], [X2,Y2], [X3,Y3],[X1,Y1] ] ],
        		 },
       		  "properties": {
"probability_30": "value",
"probability_45": "value",
"probability_60": "value",
}
 },
	{ 
	 },
	…
 ]
}
`