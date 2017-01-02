###STRoLL - Spatio Temporal Representations for Life-Long Mobile Robot Navigation

STRoLL is a research project aimed to create affordable robots capable of reliable long-term operation in outdoor, naturally-changing environments. In the end of this 3-year project, our robots will be able to understand the natural processes that change the environment appearance over time and use this knowledge to improve their ability to self-localise and navigate only off-the-shelf, inexpensive sensors.

The project will build upon the previous research aimed at robust visual navigation in environments that exhibit environment changes (see (GRIEF)[https://github.com/gestom/grief], of SURFNaV)and 


This will be achieved by developing spatio-temporal 

It has three main objectives:
<ul>
        <li>Development of spatio-temporal representations that will allow mobile robots to learn from their experience and understand the naturally-occurring changes in their environment.</li>
        <li>Development of the visual navigation, localization and mapping methods that will create, update and exploit the spatio-temporal models so that the robot will be capable of long-term autonomous navigation</li>
        <li>Exhaustive dataset collection that will allow to benchmark the spatio-temporal models and navigation methods at the given testing sites throughout the entire project duration.</li>
</ul>
</body>
~                           

We will build upon the idea of Frequency Map Enhancement (FreMEn), which uses the Fourier transform
to introduce the notion of dynamics into static environment models used in mobile robotics, making them more
suitable for long-term operation in changing environments [1, 2]. Through combination of the FreMEn concept
with Mellin and Laplace transforms, Markov models, Bayesian-grounded probability, Gaussian processes and
hierarchical clustering, we will develop a universal spatio-temporal modelling method that will allow to predict
future environment characteristics based on robots’ past experience. In a series of long-term experiments, we
will demonstrate that the predictive capability of the model developed dramatically improves the efficiency of
visual-based autonomous navigation of mobile robots in outdoor environments.
 


Frequency Map Enhancement (FreMEn) is an enabling technology for long-term mobile robot autonomy in changing environments.
It allows to introduce the notion of dynamics into most spatial models used in the mobile robotics domain, improving the robots'' ability to cope with naturally-occuring environment changes.
FreMEn is based on an assumption that from a mid- to long-term perspective, some of the environment dynamics are periodic.
To reflect that, FreMEn models the uncertainty of elementary environment states by combination of periodic functions rather than by a constant probability, which is usual in environment models used in mobile robotics.

![Spatio-temporal occupancy grid of the Lincoln Centre for Autonomous Systems (L-CAS) office. The static cells are in green and cells that exhibit daily periodicity are in red.](https://raw.githubusercontent.com/wiki/gestom/fremen/pics/grid.png) FreMEn-based occupancy grid of the Lincoln Centre for Autonomous Systems (L-CAS) office. The static cells are in green and cells that exhibit daily periodicity are in red.

###How is that useful ?
Modeling the uncertainties as probabilistic functions of time allows integration of long-term observations of the same environment into memory-efficient spatio-temporal models.
These models can **predict the future environment states** with a given level of confidence.
The predictive power of the FreMEn models improves the ability of mobile robots to operate in changing environments for long periods of time.
In several long-term experiments, FreMEn demonstrated to improve mapping [[1,2](#references)], localization [[3,4](#references)], path planning [[5](#references)], robotic search [[6](#references)], patrolling [[7](#references)] and exploration [[8](#references)].

###How does it work ?
The concept is based on the idea of frequency transforms, which represent functions of time by the frequencies that make them up.
FreMen simply takes a given sequence of long-term observation of a particular environment state, calculates its frequency spectra by the Fourier transform and stores the most prominent spectral components.
These components correspond to the observed periodicities of the given environment state.
Knowledge of the spectral components allows to calculate the probability of the environment state for a given time. 

The picture below illustrates the use of FreMEn for visual localization in changing environments. The long-term observations of a particular image feature visibility (red,centre), are transferred to the spectral domain (left). Transferring the most prominent spectral components (left, green) to the time domain provides an analytic expression (centre) representing the probability of the feature being visible at a given time (green, centre). This allows to predict the feature visibility at a time when the robot performs self-localization (blue). In this case, the FreMEn model is applied to all features visible at a given location, which allows to predict its appearance for a specific time. 

[![FreMEn for Visual Localization](https://raw.githubusercontent.com/wiki/gestom/fremen/pics/features.png)](https://www.youtube.com/watch?v=aTr9KD4XMGc"FreMEn for Visual Localization")
<b>Click the picture to see a detailed explanation - make sure you have sound on.</b>

###Does it apply only to image features ?
No, the concept is quite universal - it works with any environment models that represent the environment by a set of discrete components with binary states, e.g. occupancy grids with cells that are occupied or free or topological map with edges that are traversable or not. The classic models represent the uncertainty of these states by probability, which is constant unless updated through direct observation. FreMEn represents the uncertainty by combination of periodic functions obtained through frequency analysis. An overview of experiments with various FreMEn models is provided as a [poster](http://raw.githubusercontent.com/wiki/gestom/fremen/posters/Fremen_2015.pdf).

###Where can I download it ?

The FreMEn is part of a software release of the EU-funded project [STRANDS](http://strands-project.eu). You can get its source code on [STRANDS github](https://github.com/strands-project/) or as a [Ubuntu package](http://strands.acin.tuwien.ac.at/software.html). FreMEn is implemented as a ROS action server.

###References
1. T.Krajnik, J.P.Fentanes, G.Cielniak, C.Dondrup, T.Duckett: <b>[Spectral Analysis for Long-Term Robotic Mapping.](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2014_ICRA.pdf)</b> In proceedings of the IEEE International Conference on Robotics and Automation (ICRA), 2014. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2014_ICRA.bib)]
2. T.Krajnik, J.M.Santos, B.Seemann, T.Duckett: <b>[FROctomap: An Efficient Spatio-Temporal Environment Representation.](http://raw.githubusercontent.com/wiki/gestom/fremen/papers//fremen_2014_TAROS.pdf)</b> In proceedings of Towards Autonomous Robotic Systems (TAROS), 2014. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2014_TAROS.bib)]
3. T.Krajnik, J.P.Fentanes, O.M.Mozos, T.Duckett, J.Ekekrantz, M.Hanheide: <b>[Long-term topological localisation for service robots in dynamic environments using spectral maps.](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2014_IROS.pdf)</b> In proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2014. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2014_IROS.bib)]
4. T.Krajnik, J.P.Fentanes, J.Santos, K.Kusumam, T.Duckett: <b>[FreMEn: Frequency Map Enhancement for Long-Term Mobile Robot Autonomy in Changing Environments.](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2015_ICRA_VPRCE.pdf)</b> In proceedings of the ICRA Workshop on Visual Place Recognition in Changing Environments (VPRiCE), 2014. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2015_ICRA_VPRCE.bib)]
5. J.P.Fentanes, B.Lacerda, T.Krajnik, N.Hawes, M.Hanheide: <b>[Now or later? predicting and maximising success of navigation actions from long-term experience.](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2015_ICRA_navigation.pdf)</b> In proceedings of the IEEE International Conference on Robotics and Automation (ICRA), 2015. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2015_ICRA_navigation.bib)]
6. T.Krajnik, M.Kulich, L.Mudrova, R.Ambrus, T.Duckett: <b>[Where is waldo at time t? using spatio-temporal models for mobile robot search.](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2015_ICRA_search.pdf)</b> In proceedings of the IEEE International Conference on Robotics and Automation (ICRA), 2015. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2015_ICRA_search.bib)]
7. T.Krajnik, J.M.Santos, T.Duckett: <b>[Life-Long Spatio-Temporal Exploration of Dynamic Environments.](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2015_ECMR_exploration.pdf)</b> In proceedings of the European Conference on Mobile Robotics (ECMR), 2015. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2015_ECMR_exploration.bib)]
8. J.M.Santos, T.Krajnik, J.P.Fentanes, T.Duckett: <b>[Lifelong Information-driven Exploration to Complete and Refine 4D Spatio-Temporal Maps.](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2016_RAL_exploration.pdf).</b> Robotics and Automation Letters (RAL), 2016. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2016_RAL_exploration.bib)]

