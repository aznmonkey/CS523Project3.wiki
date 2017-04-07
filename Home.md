# Project 3: GANmons
CS 523: Multimedia Systems - Generative models for creative intelligence<br>
Spring 2017<br>

## Project Proposal
GANmons generates new images and attributes of 'monsters' using Generative Adversarial Networks (GANs) trained on a dataset of existing creatures and attributes. The goal is to train our neural network on a dataset of existing Pokémon images and attributes (name, type, abilities). After being applied to our GAN, we expect our new GANmons images and attributes to have a similar form to the originals in terms of how appearance and attributes are associated. For example a bird or flying-type GANmon would likely have wings or feathers of some kind. Similarly a grass-type would perhaps have a leafy or plant like appearance. In addition we hope to find interesting results in how names and other attributes such as abilities are associated.

In addition to our training model, we would also like to allow the user of our GAN to be able to interactively sketch out what the desired GANmon appearance similar to [edges2cats](https://affinelayer.com/pixsrv/) an implementation of [pix2pix by Isola et al.](https://github.com/phillipi/pix2pix). Our model will then display an image of the GANmon and display its attributes.

## Literature Review
Summarize and discuss articles on deep learning.

* AdaGAN: Boosting Generative Models (Tolstikhin et al., 2017 - Summary by Xing)
  * [Original Article](https://arxiv.org/abs/1701.02386)
  * [Summary (.wiki)](Literature-Review-1)
  * [Summary (.doc)](https://raw.githubusercontent.com/wiki/aznmonkey/CS523Project3/literatureReview/AdaGANsummary.docx)
  * [Slides]()
* The Sketchy Database: Learning to Retrieve Badly Drawn Bunnies (Sangkloy et al., 2016 - Summary by Kristine)
  * [Original Article](http://sketchy.eye.gatech.edu/paper.pdf)
  * [Summary (.wiki)](Literature-Review-2)
  * [Slides](https://raw.githubusercontent.com/wiki/aznmonkey/CS523Project3/literatureReview/sketchy.pdf)
* Learning What and Where to Draw (Reed at al., 2016 - Summary by Arthur)
  * [Original Article](https://arxiv.org/abs/1610.02454)
  * [Summary (.wiki)](Literature-Review-3)
  * [Summary (.pdf)](https://raw.githubusercontent.com/wiki/aznmonkey/CS523Project3/literatureReview/SummaryLearningWhatAndWhereToDraw.pdf)
  * [Slides](https://raw.githubusercontent.com/wiki/aznmonkey/CS523Project3/literatureReview/Slides-Arthur.pdf)