How does the algorithm know which movies it should recommend, based on your movie taste? That is a question we asked ourself, when we wanted to create an algorithm with that feature. 


Machine learning is the right answer to that question.

![](https://us.123rf.com/450wm/bsd555/bsd5551704/bsd555170400143/75737954-gute-idee-ikone-drop-schatten-eureka-silhouette-symbol-menschliches-gehirn-in-gl%C3%BChbirne-negativer-ra.jpg?ver=6)


 So how did we start? Our first step was to collect movie data, since it is the basic building block of our algorithm. After that we sorted the movies into seven different genres, with each six movies. Every movie we rated from one to ten in each genre, for example:



<img width="634" alt="Bildschirmfoto 2022-08-11 um 14 59 40" src="https://user-images.githubusercontent.com/110830478/184139491-d3a3027e-e7dc-464f-af46-a96b5fe8c154.png">

In the end we have a total of forty-two differently rated films, which we then structured in an Array (defined in the script).

<img width="319" alt="Bildschirmfoto 2022-08-11 um 15 30 38" src="https://user-images.githubusercontent.com/110830478/184145408-880ed280-223a-42be-9250-8dc952bee817.png">

After that we created a function with the name "findKNearestNeighbors" that searches for the movie, which is 


