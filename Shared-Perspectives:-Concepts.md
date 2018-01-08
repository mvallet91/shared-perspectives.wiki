The main inspiration for SPs is that when people talk about experience items, their perceptual features are usually the center of the conversation. Comments like "this movie is so scary", or "that book is super engaging", are the usual way to communicate such experiences. Yet this is not common in e-commerce platforms, only factual features. Using factual attributes in SQL or ’normal’ queries works great when the user knows exactly the item they are looking for, and does not involve users’ experience.

On the other hand, the Recommender Systems mentioned before are there for users with completely open possibilities, expecting the system to suggest something they may be interested in. The goal of SPs is to cover the middle ground and enable users to search for experience items, supported by the Query by Example process, in an exploratory fashion. This allows for custom search in all kinds of situations, with no system knowledge and no need for user profile or information.

The main concepts required for this are the following:

* Factual Feature (F): It is a single objective attribute of an item, with only one possible value. They are mostly independent with each other and across items. This is the traditional,or regular attribute widely used in current systems, for ex-ample title, release year, director, etc.

* Perceptual Feature (PF): It is a single perceptual attribute of an item. It shares most characteristics of a factual feature F, with the exception that it belongs to a Perceptual Feature Family. This means that a PF represents only part of its Family, therefore it should be paired with the other members to form a perception, and not used for QBE by itself. The domain of each PF is determined by the extraction method, such as ’acting’ for movies, or ’implicit feature_1’.

* Perceptual Feature Family (PFF): Ordered set of PFs that are semantically related. It is a set PFF={P F1...P Fk}. A PFF is the possible output of an extraction method, if a given method generates a vector with k features, there will be k PFs in that Family. There can be several PFF for a given system, and they are independent of each other.

* Perceptual Tuple (PT): A set of values that belong to an item, for a PFF. This represents an individual perception from a feedback document towards an item. A PFT is the actual set of feature values extracted from a method. For instance, for a method with a PFF of acting, storyline, and directing, the PFT could be (2, 3, 0) for review 5 for The Green Mile. Since Families are independent, an item mayor may not have PFTs for different Families from the same document.

* Perceptual Family Relation (PFR): It is the normalized table that stores all the PT for a single Family. There will be as many PFR as extraction methods used for a given system.

* Shared Perspective (SP): Each one of the groups of similar PTs for an item. Depending on the format of the extraction method, a clustering algorithm that can work with the PTs obtained is applied. Parameters and implementation details will vary for every system, as long as similar PTs can be divided into groups.

* Shared Perspective Tuple (SPT): The representative tuple of a SP. The representative is a tuple with the most similar values to the rest of the PTs in the same SP, such as a centroid, medoid, or average. The SPTs of an item will be the representation in the Query by Example.

* Shared Perspective Relation (SPR): Constructed from the SPTs of one PFF. For example, it would contain all the SPT obtained by using one extraction method with its respective clustering algorithm on the reviews of movies.