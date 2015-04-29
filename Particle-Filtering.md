This is just a short description of what particle filtering is. References are provided at the end for papers that the reader can look into for better understanding of particle filtering.
#Partilce Filtering. 
Particle Filtering is a sequential Monte Carlo Method that recursively calculates the relevant probability distributions using Importance Sampling and approximation of probability distributions through discrete random measures. Partilce Filtering is suitable for non-linear and non-Gaussian problems. It approximates the relevant distributions with random measures composed of particles and the associated weights of these particles. There are different types of particle filtering methods of which Sequential Importance Sampling (SIS) is the most renowned one. The basic idea in SIS type of particle filtering is the representation of the required posterior
probability density function (pdf) using a number of random samples that have specific weights. The weights and
samples are used to calculate the estimates.
## Prediction
During the prediction stage, the prior state probability density function is calculated. These are mere approximations that are calculated. 

## Update
During the update state for our application, we got the measurements (RSSI values) from the beacons and updated our pdf using bayes rule. 

## Useful References
1) P. M. Djuric, J. H. Kotecha, J. Zhang, Y. Huang, T. Ghirmai, M. F. Bugallo, and J. Miguez, “Particle filtering,” Signal Processing Magazine, IEEE, vol. 20, no. 5, pp. 19–38, 2003.

2) V. Savic, A. Athalye, M. Bolic, and P. M. Djuric, “Particle filtering for indoor rfid tag tracking,” in Statistical Signal Processing Workshop (SSP), 2011 IEEE, pp. 193–196, IEEE, 2011.

3) K.-C. Lee, A. Oka, E. Pollakis, and L. Lampe, “A comparison between unscented kalman filtering and particle 
filtering for rssi-based tracking,” in Positioning Navigation and Communication (WPNC), 2010 7th Workshop
on, pp. 157–163, IEEE, 2010.