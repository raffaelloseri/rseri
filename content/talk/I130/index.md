---
abstract: "When agent-based models (ABMs) deal with complex adaptive systems, there is always the possibility that the simulated data reflects the complexity typical of those environments (Edmonds and Meyer, 2015). For this reason, modelers should equip themselves with tools that are capable of dealing effectively with complexity, especially when it appears at multiple interactive (sometimes nested) levels, for example, from institutional to organizational and from organizational to individual (Secchi and Cowley, 2018). Statistical tools are, in this respect, particularly useful. In this paper, we consider the situation, often encountered in the study of ABMs, in which a modeller wants to make sure that the output of an ABM is close enough to a historical or real-world trend or pattern. As simulated data are created out of a mix of inputs and assumptions on the behaviours of agents in an environment, there can be a number of parameter values that produce patterns that are close to the one in the empirical data. The choice of the parameter values is often based on graphical representations in which the combination of parameter values more closely replicating the observed pattern is chosen as the true one. In this paper, we present a method of simulated minimum distance that allows to make better informed judgements on the validity of this preference. The method can be seen as an estimation technique that tries to identify which values of the parameters of an ABM provide simulations that are as similar as possible to a set of real data. The method works as follows. We suppose to have a pattern of evolution over time and a distance between time series. The pattern is supposed to be fixed. We suppose to identify $K$ combinations of parameters among which we want to find the one that more closely replicates the pattern. For each combination of parameters, we simulate $n$ realizations of the ABM and we compute the distances of these realizations with respect to the original time pattern. While other choices are clearly possible, in this paper we choose the combination of the parameters yielding the smallest empirical average distance. As the number of possible parameters is finite, this is a case of discrete parameter estimation (see Choirat et al., 2012). It is well known that the rate of convergence of the algorithm to the true value is exponential, i.e. the probability of choosing a combination of parameters that does not yield the smallest average distance converges exponentially fast to 0. The main problem of this algorithm is that it is sensitive to outliers and is prone to incorrectly identify a point whenever two combinations of parameters provide very similar patterns. Therefore we propose two procedures that investigate the sensitivity of the procedure. The first one is a derivation of the model confidence set of Hansen et al. (2011). Let us denote as $M^{*}$ the set of combinations of parameters that yield the smallest average distance. Given a level of confidence $\\alpha$, the method identifies a set $\\widehat{M}^{*}_{1-\\alpha}$ of combinations of parameters. When $n$ is large, the set $\\widehat{M}^{*}_{1-\\alpha}$ contains with probability at least $1-\\alpha$ the set $M^{*}$. Therefore the algorithm identifies a set of combinations of parameters that approximate fairly well the pattern. We propose to supplement this analysis with a second one. The rate of decrease of the probabilities not corresponding to the combination of parameters yielding the smallest average distance can be characterized through so-called large deviations principles (see, e.g., Dembo and Zeitouni, 2010). We show how, on the basis of the data, it is possible to characterize the rate of decrease of these probabilities. This tool can be used to make sensitivity analyses on some combinations of parameters. As the techniques explained above appear quite daunting, we then use an existing validated model – the inquisitiveness model (see. Bardone and Secchi, 2017) – to apply the methods."
all_day: true
authors:
- Samuele Centorrino
- Mario Martinoli
- Davide Secchi
- admin
date: "2019-05-03"
date_end: "2019-05-04"
event: "Fourth Agent-Based Models of Organizational Behavior (ABMO4) Workshop: Modeling Organizational and Institutional Complexity"
event_url: ""
featured: false
image:
  caption: ''
  focal_point: Right
links:
- icon: twitter
  icon_pack: fab
  name: Follow
  url: https://twitter.com/rfl_seri
location: Bolzano, Italy
math: true
projects:
- "Project003"
publishDate: "2018-01-01T00:00:00Z"
slides: ""
summary: "International conference"
tags:
- Organizational behavior
- Statistics
title: "A simulated minimum-distance method for the calibration of ABMs"
url_code: ""
url_pdf: ""
url_slides: ""
url_video: ""
---
