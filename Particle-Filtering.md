Micro-location is a non-linear bayesian tracking problem. The state sequence $\left\{y_i, i \in N\right\}$ of the target is given by 
\begin{equation}
y_i=g_i(y_{i-1}, m_{i-1})
\end{equation}
where $g_i$ is a non-linear state function of $y_{i-1}$. $\left\{m_{i-1}, i \in N\right\}$ is an independent, identically distributed (i.i.d) process representing the noise sequence. The basic idea behind positioning is to estimate the state $y_{i}$ recursively using the measurement $z_i$ where $z_i$ is given by 
\begin{equation}
z_i=h_i(y_{i}, n_{i})
\end{equation}
where $h_i$ is a non-linear function.  $\left\{n_{i}, i \in N\right\}$ is the i.i.d measurement noise sequence. We are particularly interested in estimating the filtered  $y_i$ on the basis of all measurements available.  
$z_{1:i}=\left\{z_{k}, k=1......i \right\}$ up to time i. On the basis of Bayesian approach, the tracking problem recursively calculates the belief in state $y_i$ at a time $i$, on the basis of the measurements obtained $z_{1:i}$ upto time $i$. Therefore we must construct the pdf $p(y_i|z_{1:i})$. Let's assume that the prior $p(y_0|z_0)=p(x_0)$  is known. So the pdf $p(y_i|z_{1:i})$ can be recursively obtained by a) predicting b) updating.
Now for prediction state, suppose that the pdf $p(y_{i-1}|z_{1:i-1})$ is available at time $i-1$. During the prediction stage,  equation 1 is used for attaining the prior state pdf at time $i$ using Chapman-Kolmogorov equation 
\begin{equation}
p(y_i|z_{1:i-1}) = \int p(y_i|y_{i-1}) p(y_{k-1}|z_{1:i-1})dy_{i-1}
\end{equation}
During the update state, at time $i$, the measurement $z_k$ becomes available which can then be used to update the pdf using the bayes rule.
\begin{equation}
p(y_i|z_{1:i}) =  \frac{p(z_i|y_i)p(y_i|z_{1:i-1})}{p(z_i|z_{i-1})} 
\end{equation}
where 
\begin{equation}
p(z_i|z_{i-1})= \int {p(z_i|y_i)p(y_i|z_{i-1})dy_i}
\end{equation}
Equation 3 and 4 are the prediction and update state and lay the foundation for optimal bayes solution. Determining it analytically is not possible as it is conceptual solution \cite{arulampalam2002tutorial}. Therefore we use particle filtering to obtain the results that is a sequential Monte Carlo (MC) method that involves recursively calculating the relevant probability distributions \cite{djuric2003particle}. %It relies on a set of random samples (particles) that have weights (probability density) \cite{klepal2007influence}. Particle filter can numerically approximate equation 3, 4, 5 as under.  

%\begin{enumerate}
	%\item Initialize: Set the counter=0 and generate $I$ number of particles using the initial probability density. All the particles should have equal weights. Mathematically
%	\begin{equation*}
%	{\left\{y_{0}^k \right\}}_{k=1}^I ~ p_{y_0} ,  w_{0}^k = \frac{1}{I}
%	\end{equation*}
%	\item Predication State: The new position of every single particle is determined using equation 2 
%	\item Update State: The weights are updated using the likelihood function and the weights are then normalized 
%\end{enumerate}
 It uses the concept of importance sampling and uses discrete random measures for approximating probability distributions. Particle Filtering is suitable for non-linear and non-Gaussian environments. There are different types of particle filtering methods of which Sequential Importance Sampling (SIS) is the most renowned one \cite{lee2010comparison}. 
%Particle filtering is a Monte Carlo (MC) method used to implement a recursive Bayesian filter through MC simulations \cite{arulampalam2002tutorial}. 
The basic idea in SIS type of particle filtering is the representation of the required posterior probability density function (pdf) using a number of random samples that have specific weights \cite{arulampalam2002tutorial}. The weights and samples are used to calculate the estimates. % With an increase in the number of samples, the MC characterization turns into an equivalent representation of the usual functional description of posterior pdf. Similarly the SIS filter's performance approaches the optimal Bayesian estimate. 
\par Let $ \left\{y_{o:i}^k, w_{i}^k\right\}$ be the set of random measures that are used to characterize the posterior pdf $p(y_{0:i}|z_{1:i})$ where the set 
$\left\{ y_{0:i}^k, k=0,.....N_s\right\}$ is the support points set having weight given by $\left\{ w_{i}^k, k=0,.....N_s\right\}$ and $y_{0:i}\left\{ y_{j}, j=0,.....i\right\}$ is the set of the states up till time $i$. After normalizing the weights, the posterior probability density at $i$ will be approximately 
\begin{equation}
p(y_{0:i}|z_{1:i}) \approx \sum\limits_{k=1}^{N_s} w_i^k\delta(y_{0:i}-y_{0:i}^k)
\end{equation}
Hence this results in a discrete weighted approximation of the true posterior probability.  Importance sampling (see \cite{bergman1999recursive}) is used to choose the weights so the weights will be 
\begin{equation}
w_i^k \propto \frac{p(y_{0:i}^k|z_{1:i})}{q(y_{0:i}^k|z_{1:i})}
\end{equation}
where $q(y_{0:i}|z_{1:i})$ is the importance density. 
\par Since the process is sequential, then at every single iteration, the obtained samples could be an approximation to the $p(y_{0:i-1}|z_{1:i-1})$ and we need to approximate $p(y_{0:i}^k|z_{1:i}) $  with a new sample set.  In case the importance density is chosen for factorizing such that 
\begin{equation}
q(y_{0:i}^k|z_{1:i}) = q(y_i|y_{0:i-1},z_{1:i})q(y_{0:i-1}|z_{1:i-1})
\end{equation}
Then new samples $y_{0:i}^k~q(y_{0:i}|z_{1:i}) $ can be obtained through the augmentation of the existing samples $y_{0:i}^k \sim q(y_{0:i-1}|z_{1:i-1}) $ with the new state $y_i^k \sim q(y_i|y_{o:i-1},z_{1:i})$. The weight updated equation can be found to be (see \cite{arulampalam2002tutorial})
\begin{equation}
y_i^k = w_{i-1}^k \frac{p(z_i|y_i^k)p(y_i^k|y_{i-1}^k) }{q(y_i^k|y_{0:i-1}^k,z_{1:i})}
\end{equation}
Similarly the posterior filtered probability density $p(y_i|z_{1:i})$ is approximated as 
\begin{equation}
p(y_i|z_{1:i}) \approx \sum\limits_{k=1}^{N_s} w_{i}^k \delta(y_i-y_i^k)
\end{equation}
Hence the SIS algorithm recursively propagates the weights and particles as every measurement is obtained sequentially.