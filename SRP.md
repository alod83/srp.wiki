# Ship Route Prediction 

The directory `srp` implements the ship route prediction (SRP) algorithm described in [1].
The algorithm is based on association rules (Fp-growth) to establish relationships among different cells. The Fp-growth algorithm associates each pair of cells a confidence, which defines the probability that a vessel moves from one cell to the other. Since this algorithm works well only with discrete values, the authors extend it through the use of a Markov Model.

The algorithm proposed by Deng is defined by the following two steps (mapped to relative directories in the code):
* **training**: split the area in different non overlapping cells (0.1° x 0.1°); map data to different clusters, depending on the current cell, speed and course,extract the most frequent routes through the Fp-growth algorithm and associate to each pair of cell the transition probability from a cell to the other (apply Market Basket Analysis)
* **test**: given the current position, speed and course of the ship, extract the probabilities that the ship next steps fall in each cell; use a Markov chain to mitigate some types of errors, such as non zero probability for a non-adjacent cell.

## Usage
First of all, be sure that all the SQL tables contained in the folder `dump` (located in the root directory) are loaded in your SQL server. Then modify the file `config.ini` with your parameters. Finally, run the command `sh run_srp.sh` from the directory `srp`.

## References
[1] F.Deng,S.Guo,Y.Deng,H.Chu,Q.Zhu,andF.Sun, Vesseltrack information mining using ais data in Multisensor Fusion and Information Integration for Intelligent Systems (MFI), 2014 International Conference on, Sept 2014, pp. 1–6. 