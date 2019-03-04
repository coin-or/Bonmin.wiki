
 Bonmin (*B*asic *O*pen-source *N*onlinear *M*ixed *IN*teger programming) is an experimental open-source C++ code for solving general MINLP (Mixed Integer NonLinear Programming) problems of the form:
```
   min     f(x)

s.t.       g_L <= g(x) <= g_U
           x_L <=  x   <= x_U
           x_i in Z for all i in I and,
           x_i in R for all i not in I.
```
where ` f(x): R^n --> R`, 
` g(x): R^n --> R^m ` are twice continuously differentiable functions and ` I ` is a subset of ` {1,..,n`}.


Bonmin features several algorithms 
 * B-BB is a NLP-based branch-and-bound algorithm,
 * B-OA is an outer-approximation decomposition algorithm,
 * B-QG is an implementation of  Quesada and Grossmann's branch-and-cut algorithm,
 * B-Hyb is a hybrid outer-approximation based branch-and-cut algorithm.

The algorithms in Bonmin are exact when the functions  `f` and `g` are convex; in the case where `f` or `g` or both are non-convex they are heuristics.

For global optima of non-convex MINLPs, a Reformulation-Linearization based Branch-and-bound project is available in COIN-OR: [Couenne](https://projects.coin-or.org/Couenne) 

Bonmin is distributed under the Eclipse Public
License ([EPL](https://opensource.org/licenses/EPL-1.0)) on [COIN-OR](http://www.coin-or.org). The EPL is a license approved by the [OSI](http://www.opensource.org/) (Open Source
Initiative), thus Bonmin is OSI Certified Open Source Software.

You can *use Bonmin* through the [NEOS web interface](http://neos.mcs.anl.gov/neos/solvers/minco:Bonmin/AMPL.html) and through the [JuMP](https://github.com/JuliaOpt/JuMP.jl) modeling language.

Bonmin is also available in the [AMPL](http://www.ampl.com) and [GAMS](http://www.gams.com/) modeling systems. Without buying a license, these systems work as a demo with limited capabilities. AMPL/Bonmin binaries are [available for download](http://ampl.com/products/solvers/open-source/#bonmin).

There is also an interface to MATLAB [OPTI Toolbox](http://www.i2c2.aut.ac.nz/Wiki/OPTI/) under development by 
Jonathan Currie.


For short download and installation instruction see GettingStarted.
Binaries are available as part of the [CoinAll binaries](http://www.coin-or.org/download/binary/CoinAll).

More information and links can be found on [Bonmin homepage](http://www.coin-or.org/Bonmin). More on installation 
and usage can be found in the Bonmin User's Manual (
[html](http://www.coin-or.org/Bonmin/Intro.html), [pdf](https://projects.coin-or.org/Bonmin/browser/stable/1.8/Bonmin/doc/BONMIN_UsersManual.pdf?format=raw)).

Description of the underlying algorithms in Bonmin can be found in:
[P. Bonami, L.T. Biegler, A.R. Conn, G. Cornuejols, I.E. Grossmann, C.D. Laird, J. Lee, A. Lodi, F. Margot, N.Sawaya and A. Waechter, An Algorithmic Framework for Convex Mixed Integer Nonlinear Programs. Discrete Optimization.  5(2):186-204, 2008.](http://dx.doi.org/10.1016/j.disopt.2006.10.011)


## Authors of the code
Project manager: [Pierre Bonami](http://pageperso.lif.univ-mrs.fr/~pierre.bonami/index.html)


### Contributors
 * [Pietro Belotti](http://www.andrew.cmu.edu/user/belotti/), (Carnegie Mellon University),
 * [Pierre Bonami](http://pageperso.lif.univ-mrs.fr/~pierre.bonami/index.html), (Université de la Méditérannée)
 * [Claudia D'Ambrosio](http://www.lix.polytechnique.fr/~dambrosio/) (CNRS LIX, Ecole Polytechnique),
 * [John J. Forrest](http://www.research.ibm.com/people/f/forrest/internet/) (IBM Copr.),
 * Laszlo Ladanyi (IBM Copr.),
 * [Carl Laird](http://www.andrew.cmu.edu/user/claird/), (Carnegie Mellon University),
 * [Jon Lee](http://domino.research.ibm.com/comm/research_people.nsf/pages/jonlee.index.html) (IBM Copr.),
 * [Francois Margot](http://wpweb2.tepper.cmu.edu/fmargot/index.html) (Carnegie Mellon University),
 * [Stefan Vigerske](http://www.math.hu-berlin.de/~stefan/) (GAMS Development Corp.),
 * [Andreas Waechter](http://www.research.ibm.com/people/a/andreasw/) (IBM Copr.)

## Acknowledgments
The code has been developed as part of a [collaboration](http://egon.cheme.cmu.edu/ibm/page.htm) between Carnegie Mellon University and IBM Research to study new algorithms for MINLPs. 
Credit should be given to our colleagues in this collaboration (which are not already cited as contributors): [Larry T. Biegler](http://www.cheme.cmu.edu/people/faculty/lb01.htm), [Andrew R Conn](http://www.research.ibm.com/people/a/arconn/), [Gerard Cornuejols](http://integer.tepper.cmu.edu/), [Ignacio E. Grossmann](http://www.cheme.cmu.edu/people/faculty/grossmann.htm), [Andrea Lodi](http://www.or.deis.unibo.it/lodi.html) and Nick Sawaya. 
They all took a very significant part in every aspects of the work and research which lead to Bonmin.

We, also, warmly thank [Jeff Linderoth](http://www.lehigh.edu/~jtl3/) and [Hans Mittelmann](http://plato.asu.edu/) for their help on installing Bonmin on NEOS and [Stefan Vigerske](http://www.math.hu-berlin.de/~stefan/) for his work on [linking Bonmin with GAMS](https://projects.coin-or.org/GAMSlinks/).


## Project Links

 * [COIN-OR Initiative](http://www.coin-or.org/)
 * [IBM CMU Open Source MINLP project](http://egon.cheme.cmu.edu/ibm/page.htm)
 * [Bonmin mailing list](http://list.coin-or.org/mailman/listinfo/Bonmin)
 * [coin-discuss mailing list](http://list.coin-or.org/mailman/listinfo/coin-discuss)
 * [Report a bug](http://projects.coin-or.org/Bonmin/newticket)
 * ReleasesHistory page
 * HintTricks wiki page
 * DevelopperWiki page


## External Links
 * [AMPL](http://ampl.com/products/solvers/open-source/#bonmin) provides binaries for many major platforms
 * [NEOS](http://www-neos.mcs.anl.gov/) provides a web-interface to Bonmin and various other solvers.
 * [Matlab Interface + Windows x86 & x64 Interface Binaries (OPTI Toolbox)](http://www.i2c2.aut.ac.nz/Wiki/OPTI/)
 * [http://plato.asu.edu/ftp/miqp.html] Hans Mittelmann provides some independent benchmark comparing Bonmin to other MINLP solvers on problems with only quadratic constraints or objective.
 * [http://www.coin-or.org/GAMSlinks/benchmarks/index.html] Stefan Vigerske provides some benchmark of various MINLP solver available in GAMS including Bonmin.



## Improve this page, report a bug, contribute to Bonmin
As an open-source code, contributions to Bonmin are welcome. To submit a contribution to Bonmin please follow the [COIN-OR guidelines](http://www.coin-or.org/contributions.html).

The preferred way to report a bug is to use the ticket system. To report a bug using this system:
 1. [Register and login](http://www.coin-or.org/usingTrac.html),
 1. [Report a bug](http://projects.coin-or.org/Bonmin/newticket).

As all Wiki pages, this page is editable, this means that you can
modify the contents of this page simply by using your
web-browser. First [register and login](http://www.coin-or.org/usingTrac.html) then simply click on the "Edit this page" link at the bottom
of the page. WikiFormatting will give you a detailed description of
available Wiki formatting commands.
