# Shared Perspectives for Query by Example in e-Commerce Systems

Welcome to the shared-perspectives wiki! In this, I'll address the theory behind Shared Perspectives, as well as the basic workflow of the project and how can it be reproduced. The concepts and design space are for [Shared Perspectives](https://github.com/mvallet91/shared-perspectives/wiki/Shared-Perspectives:-Concepts), and [Query by Example](https://github.com/mvallet91/shared-perspectives/wiki/Query-by-Example:-Concepts). The project basically consists of Processing and Application, in the first one we turn reviews into useful representations of a movie, and in the second we use those representations to find similar movies.

For the processing, the main steps were the [Perceptual Feature Extraction](https://github.com/mvallet91/shared-perspectives/wiki/Perceptual-Feature-Extraction) (getting vectors from reviews), and the [Construction of Shared Perspectives](https://github.com/mvallet91/shared-perspectives/wiki/Construction-of-Shared-Perspectives) (clustering said vectors). The whole thing is supported with a [Relational Database](https://github.com/mvallet91/shared-perspectives/wiki/Database-(PyODBC,-Names-from-Amazon,-Posters-and-Overviews-from-TMDb)), that's why those vectors are called _tuples_ here, since they are the encoded representation of the review: values for the Perceptual Features.

Then for the application, we use the Shared Perspectives Tuples (the center of each Shared Perspective) to find movies that were perceived in a similar way by the users. This is mostly evaluated with a [simulation](https://github.com/mvallet91/shared-perspectives/wiki/Evaluation:-User-Simulation), and then we also evaluate the quality of the [Shared Perspectives](https://github.com/mvallet91/shared-perspectives/wiki/Evaluation:-Semantic-Quality-of-Shared-Perspectives).

Finally there is a functional [prototype](https://github.com/mvallet91/shared-perspectives/wiki/Prototype) that is still work in progress, and can be optimized and improved in countless ways!

***
Concepts and Design Space:
* [Shared Perspectives](https://github.com/mvallet91/shared-perspectives/wiki/Shared-Perspectives:-Concepts)
* [Query by Example](https://github.com/mvallet91/shared-perspectives/wiki/Query-by-Example:-Concepts)

***
Processing:
* [Perceptual Feature Extraction](https://github.com/mvallet91/shared-perspectives/wiki/Perceptual-Feature-Extraction)
* [Constructing the Shared Perspectives](https://github.com/mvallet91/shared-perspectives/wiki/Construction-of-Shared-Perspectives)
* [Database](https://github.com/mvallet91/shared-perspectives/wiki/Database-(PyODBC---Names-from-Amazon---Posters-and-Overviews-from-TMDb))

***
Evaluation:
* [Evaluation: User Simulation](https://github.com/mvallet91/shared-perspectives/wiki/Evaluation:-User-Simulation)
* [Evaluation: Semantic Quality of Shared Perspectives](https://github.com/mvallet91/shared-perspectives/wiki/Evaluation:-Semantic-Quality-of-Shared-Perspectives)

***
Applications:
* [Prototype](https://github.com/mvallet91/shared-perspectives/wiki/Prototype)

***

**Disclaimer**: The code is not optimal, many for loops could be lambdas, some lists would be better as some special dictionary, etc. But during the processing and implementation I wasn't feeling very adventurous (like using a calculator to do 2+2 in a test, just to be sure). I'll be working on this continuously.
