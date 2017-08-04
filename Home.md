Preface
=======

Introduction
------------

PyPop (Python for Population Genomics) is an environment developed at UC
Berkeley for doing large-scale population genetic analyses including:

-   conformity to Hardy-Weinberg expectations

-   tests for balancing or directional selection

-   estimates of haplotype frequencies and measures and tests of
    significance for linkage disequilibrium (LD).

PyPop is an object-oriented framework implemented in the programming
language [Python](http://www.python.org/). Python is a flexible
scripting language which allows rapid prototyping of code and has
powerful features for interfacing with other languages, such as C (in
which we have already implemented many routines and which is
particularly suited to computationally intensive tasks).

The output of the analyses are stored in the XML format (XML is the
eXtensible Markup Language devised by the World Wide Web Consortium, and
is a platform-independent, open standard for storing data). These output
files can then be transformed using standard tools into many other data
formats suitable for machine input (such as PHYLIP or input for
spreadsheet programs such as Excel or statistical packages, such as R),
plain text, or HTML for human-readable format. Storing the output in XML
allows the final viewable output format to be redesigned at will,
without requiring the (often time-consuming) re-running of the analyses
themselves.

PyPop was originally developed for the analysis of data for the 13th
[International Histocompatiblity Workshop and
Conference](http://www.ihwg.org/) held in Seattle, Washington in 2002
(Meyer:etal:2007, Single:etal:2007a, Single:etal:2007a). For more
details on the design and technical details of PyPop, please consult
Lancaster:etal:2003, Lancaster:etal:2007a and Lancaster:etal:2007b.

How to use this guide
---------------------

This guide to PyPop contains three parts:

-   ? describes how to download and install a standalone binary version
    of the application. Programmers and other interested parties can
    download source and can build the application themselves.

-   ? describes how to run PyPop.

-   ? details the population genetic methods and statistics that PyPop
    computes.

Except where noted in the source, PyPop is distributed under the terms
of the [GNU General Public
License](http://www.gnu.org/licenses/gpl.html) (see ?). The list of
authors and contributors follows in ?.

Authors of software components
------------------------------

Alex Lancaster <alexl@users.sourceforge.net>
:   Co-designer of Python framework: author of main engine, text file
    parser, Python extension module framework using SWIG, XML output and
    XSLT post-processing framework (to generate plain text and HTML
    output).

Mark P. Nelson
:   Co-designer of Python framework: implemented and maintained Python
    modules, particularly the module for Hardy-Weinberg analysis.
    Updated and maintained XSLT code.

Richard M. Single <Richard.Single@uvm.edu>
:   Author of haplotype frequency and linkage disequilibrium analysis
    module "emhaplofreq", author of R programs to do further statistical
    analysis and generate graphs and figures in PostScript.

Diogo Meyer <diogo@ib.usp.br>
:   Contributed further statistical analysis code for the R programs.

Owen Solberg <solberg@berkeley.edu>
:   Implemented filter modules, including conversion to allele name
    information to sequence data.

Yingssu Tsai
:   Implemented prototype of the allele names to sequence conversion
    filter module.

Glenys Thomson <glenys@berkeley.edu>
:   Principal investigator and project lead.

gthwe
:   The Hardy-Weinberg "exact test" implementation is a modified version
    of Guo & Thompson's Guo:Thompson:1992 code. Dr. Sun-Wei Guo has
    kindly allowed us to release the code under the [GNU General Public
    License](http://www.gnu.org/licenses/gpl.html). Original code
    available at
    <http://www.stat.washington.edu/thompson/Genepi/Hardy.shtml>.

`slatkin-exact/monte-carlo.c`
:   Montgomery Slatkin's implementation of a Monte Carlo approximation
    of the Ewens-Watterson exact test of neutrality (Slatkin:1994,
    Slatkin:1996). Original code can be found at:
    <http://ib.berkeley.edu/labs/slatkin/monty/Ewens_exact.program>.

`pval`
:   The code in the '`pval`' directory (with the exception of '`pval.c`'
    the SWIG wrapper, `'pval_wrap.i`' and the Makefile) is part of the R
    project's '`nmath`' numerical library <http://www.r-project.org/>
    and is also licensed under the GNU General Public License (GPL).
    Minor modifications have been made to allow the module to build
    correctly.

This work has benefited from the support of NIH grant AI49213 (13th
IHW). Thanks to Steven J. Mack, Kristie A. Mather, Steven G.E. Marsh and
Leslie Louie for helpful comments and testing.
