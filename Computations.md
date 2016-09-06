##Introduction

The computations live in the compute folder of the respository. They are designed to do real calculations.

Each computation is implemented as a function and they generally take a set of key-value pair arguments to control parameters that they are run on.

The computations often call the tutorial functions with specific parameters to do their work, which allows us to reuse the tutorial code without having to duplicate it.

## Description of individual computations

**c_effectOfTrainingSize** - We evaluate performance by training computational observers (e.g. SVM linear classifiers).  The performance level achieved depends on the size of the training set, as well as the information potentially available.  This computation examines the effect of training size for various classifiers, with the classifier run at the cone isomerizations for a half-cosine windowed sinusoidal grating.  Baseline performance is given by the signal-known exactly (untrained) maximum likelihood classifier.  The basic conclusion we draw from this is that one needs thousands of training samples (i.e. 10,000) to get performance levels within a factor of two of the signal known exactly classifier (when performance is expressed as threshold contrast), and that for hundreds of training samples performance can be over a factor of five worse.  This seems important to know.  There may be better ways to train, for example using high-contrast stimuli to train a template and then continuing to use template matching as the contrast gets lower.

**c_BanksEtAlReplicate** - This replicates the calculations presented in Banks, Geisler and Bennett (1987), Vision Research, 27, pp. 1915-1924.  These show contrast sensitivity for an ideal observer placed at the cone photoreceptor mosaic, for half-cosine windowed sinusoids measured in a constant cycles paradigm.  The agreement we get is quite good, with slight differences in overall sensitivity and in rolloff at high temporal frequency.  Given that we have not tried hard to match up all the parameters about optics, pre-receptoral transmittance, receptor aperture, receptor quantal efficiency this level of agreement seems very good.  This computation also shows that the basic behavior of our calculations with light level and stimulus size are correct. 