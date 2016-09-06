##Introduction

Managing and keeping track of the output of computational projects is challenging.  Code gets modified, parameters get fiddled with, and the number of output files grows.  Being able to associate a given output file (say, a summary plot) with the parameters and code that generated it is hard.

We have not solved this general problem.

But we have tried to be somewhat systematic, and to do so in a manner that will allow us to improve matters going forward.  All of the writing and reading of data and plots in this project is funnelled through a read/write class, IBIOColorDetectReadWriteBasic.  This is a sub-class an abstract parent class IBIOColorDetectReadWrite.  When we read or write, the method is passed a cell array of parameter structs.  Each struct   