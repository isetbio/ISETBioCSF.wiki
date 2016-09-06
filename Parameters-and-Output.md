##Introduction

Managing and keeping track of the output of computational projects is challenging.  Code gets modified, parameters get fiddled with, and the number of output files grows.  Being able to associate a given output file (say, a summary plot) with the parameters and code that generated it is hard.

We have not solved this general problem.

But we have tried to be somewhat systematic, and to do so in a manner that will allow us to improve matters going forward.

The behavior of the tutorials and computations in this project are controlled by a set of parameter structures matched up with the pieces of the computations we want to specify.  So for example, a gaborParams struct specifies the stimulus modulation, while a mosaicParams struct specifies the cone mosaic.  The idea is that we set all the parameter structures as part of doing any computation, and then pass the structures to routines that write and read data.  The write and read routines are then responsible for organizing output in a manner that allows us to associate files with the parameters that created them in an way that avoids confusion.


  All of the writing and reading of data and plots in this project is funnelled through a read/write class, IBIOColorDetectReadWriteBasic.  This is a sub-class an abstract parent class IBIOColorDetectReadWrite.  When we read or write, the method is passed a cell array of parameter structs.  Each struct   