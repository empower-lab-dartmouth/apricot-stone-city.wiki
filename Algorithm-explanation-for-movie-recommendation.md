owner: wawi1dro


## Introduction
> Did you ever ask yourself, how a movie platform algorithm can give you perfect movie recommendations based on your movie preference? If not, this is our approach for a possible solution. All you need are the following components:<br />


> -> movie Database (MOVIE_LIBRARY)<br />

![Movie-List](https://user-images.githubusercontent.com/110830478/184249977-d683dfd4-923c-4fb7-acff-3331cccf8fdb.png)
         

> -> user movie preference (SAMPLE_TARGET)<br />

![Sample_target](https://user-images.githubusercontent.com/110830478/184235461-be5a6872-330a-41e5-a4e3-acc72841b529.png)

> -> AI algorithm ‚K-Nearest neighbor‘ (findKNearestNeighbors1)<br />

![NearestNeighbor](https://user-images.githubusercontent.com/110830478/184238169-5cab278c-dfec-4a8b-b79f-b3ca0002ca78.png)

* [Continue](#Movie-Database)

## Movie-Database
> Our program provides an intelligent decision support, for finding the best three movie matches, based on the movie preference of the user. 
To achieve this, the program is searching through its movie Database (movie list), comparing the genre characteristics of each movie (movie datapoint), with the corresponding given movie preference (target Datapoint). 

* [Continue](#K-Nearest-Neighbor)

## K-Nearest-Neighbor
> To have a more accurate result, the program is using the euclidean distance formula, also used in ‚K-Nearest Neighbor‘ algorithm.
The ‚K-Nearest Neighbor‘ algorithm finds the distance between two movie Datapoints in our movie space.

![nearestneighbor](https://s3.amazonaws.com/stackabuse/media/k-nearest-neighbors-algorithm-python-scikit-learn-2.png))
* [Continue](#Rating)

## Rating
> The outcome of each distance calculation is the grade of similarity (rating) between two Datapoints.
The more a movie is resembling the user preference, the smaller the calculated distance value is.
This distance value is stored after each comparison in the respective movie Datapoint.

![rating](https://user-images.githubusercontent.com/110830478/184241182-816ac5a7-3d65-4ed2-a7d0-0b42633c69fd.png))

* [Continue](#Result)

## Result
> Finally the program is sorting the movie list by distance from small to big and listing the first three movies of this list.
![result](https://user-images.githubusercontent.com/110830478/184243398-b86b2f0d-5eae-4fa5-ac3d-8b11b5ab4b3b.png)