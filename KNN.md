# Ship Route Prediction 

The directory `knn` implements a ship route prediction (SRP) algorithm based on [K-Nearest Neighbor](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm).

## Usage
First of all, be sure that all the SQL tables contained in the folder `dump` (located in the root directory) are loaded in your SQL server. Then modify the file `config.ini` with your parameters. 
Finally run the following steps:
* `python setup.py` to setup the system, split data in training and testsets and calculate next status
* `python train.py` to train the algorithm
* `python predict.py -l latitude -n longitude -c heading -s speed -b basic_class -p prediction_step` to predict the next status.
