
# Bonmin development Wiki


## New in trunk

*09/04/2007, Pierre:* I have added two new methods for doing some diving strategies with Cbc.
As a consequence I renamed a few options. `bonmin.nodeselect_stra` is renamed to `bonmin.node_comparison` and there is a new option `bonmin.tree_search_strategy`:

 * `bonmin.node_comparison` behave the same way has before.
 * `bonmin.tree_search_strategy ` can take three values:
   * `top-node` will behave same way has before (all nodes are put onto a heap and at each iteration of bab the top node is selected). 
   * `dive` will do some dives into the tree from the best node on the heap until it hits a leaf.
   * `bonmin.dfs-dive` will do the same but with a few more backtracking before abandoning the current sub-tree. It can also start backtracking earlier if the current estimate is worst than the cutoff or if getting too deep in the tree.
    

*09/15/2007, Pierre:* To make use of estimates (best-guess) node comparison strategy, Cbc has to be configure with --enable-cbc-parallel  
    


## Useful links
 * [some tables](https://docs.google.com/leaf?id=0B1UExmfxhtIBMTlkNGRhMmEtNzI3Yy00NWNiLWJhNWMtZjA3OGRkNTQ4Zjkz&hl=en)
 * [info for project managers](https://projects.coin-or.org/BuildTools/wiki/pm-main)
 * [Benchmarks of GAMS/Bonmin vs. other GAMS/MINLP solver](http://www.coin-or.org/GAMSlinks/benchmarks)

### Bonmin web pages
 * [HTML User's Manual](http://www.coin-or.org/Bonmin/Intro/index.html)
 * [Reference manual (trunk 12/20/2007)](http://www.coin-or.org/Bonmin/Doxygen/index.html)
 * [all available options in stable 1.5](http://www.coin-or.org/Bonmin/option_pages/options_list_bonmin.html) (as of 07/25/2011)


### Couenne
 * [Couenne](https://projects.coin-or.org/Couenne)

### Bonmin's Externals web pages

 * CoinUtils [Wiki](https://projects.coin-or.org/CoinUtils), [doxydoc](http://www.coin-or.org/Doxygen/CoinUtils/classes.html), latest release ![](https://projects.coin-or.org/CoinUtils/chrome/site/CoinUtils-latest-release.png), latest stable ![](https://projects.coin-or.org/CoinUtils/chrome/site/CoinUtils-latest-stable.png)
 * Osi [Wiki](https://projects.coin-or.org/Osi), [doxydoc](http://www.coin-or.org/Doxygen/Osi/classes.html), latest release ![](https://projects.coin-or.org/Osi/chrome/site/Osi-latest-release.png), latest stable ![](https://projects.coin-or.org/Osi/chrome/site/Osi-latest-stable.png)
 * Clp [Wiki](https://projects.coin-or.org/Clp), [doxydoc](http://www.coin-or.org/Doxygen/Clp/classes.html), latest release ![](https://projects.coin-or.org/Clp/chrome/site/Clp-latest-release.png), latest stable ![](https://projects.coin-or.org/Clp/chrome/site/Clp-latest-stable.png)
 * Cgl [Wiki](https://projects.coin-or.org/Cgl), [doxydoc](http://www.coin-or.org/Doxygen/Cgl/classes.html), latest release ![](https://projects.coin-or.org/Cgl/chrome/site/Cgl-latest-release.png), latest stable ![](https://projects.coin-or.org/Cgl/chrome/site/Cgl-latest-stable.png)
 * Cbc [Wiki](https://projects.coin-or.org/Cbc), [doxydoc](http://www.coin-or.org/Doxygen/Cbc/classes.html), latest release ![](https://projects.coin-or.org/Cbc/chrome/site/Cbc-latest-release.png), latest stable ![](https://projects.coin-or.org/Cbc/chrome/site/Cbc-latest-stable.png)
 * Ipopt [Wiki](https://projects.coin-or.org/Ipopt), [doxydoc](http://www.coin-or.org/Doxygen/Ipopt/classes.html), latest release ![](https://projects.coin-or.org/Ipopt/chrome/site/Ipopt-latest-release.png), latest stable ![](https://projects.coin-or.org/Ipopt/chrome/site/Ipopt-latest-stable.png)
 * Buildtools [Wiki](https://projects.coin-or.org/BuildTools), latest release ![](https://projects.coin-or.org/BuildTools/chrome/site/BuildTools-latest-release.png), latest stable ![](https://projects.coin-or.org/BuildTools/chrome/site/BuildTools-latest-stable.png)


### Bonmin's dependants
 * GAMSlinks [Wiki](https://projects.coin-or.org/GAMSlinks), latest release ![](https://projects.coin-or.org/GAMSlinks/chrome/site/GAMSlinks-latest.png)
---

Attachments:
 * [install_autotools.sh](DevelopperWiki/install_autotools.sh)
