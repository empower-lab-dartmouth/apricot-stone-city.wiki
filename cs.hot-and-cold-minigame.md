## intro
> This minigame is called "hot and cold", it works like this: I'll give you a list of movies and ask you to guess the number of the movie that I'm thinking of. Then I'll give you a temperature score, where higher scores mean you're farther away and lower scores mean you're closer. You get five guesses to try and get the correct answer. Ready to play?

![thermometer](https://user-images.githubusercontent.com/5395091/184211462-57b7f2fd-25d3-4779-a535-d9d5ce6ab282.png)
- [let's play](#game-start)
## game-start 
> Ok, let's let's start a new round. You have five guesses here's the list of movies:
> ...
LOGIC: <NUM_OF_GUESSES> = 0
- take a guess, pick a number between 1 and <NUM_OF_MOVIES> -> goes to #correct-answer or #incorrect-answer
LOGIC: <NUM_OF_GUESSES> += 1
# correct-answer
> You got it! Awesome. That's my guess. You found the correct answer in <NUM_OF_GUESSES> number of guesses
# incorrect-answer
> Ah.. sorry that's not it. Your temperature score is <TEMP_SCORE>, remember, lower scores mean you're closer. You have {{5 - <NUM_OF_GUESSES>}} left. To take a guess, pick a number between 1 and <NUM_OF_MOVIES>. To quit, use the button.
- [quit](#game-ends)
# game-ends
> Thanks for playing! Want to learn more about how this game works?
- yeah!

