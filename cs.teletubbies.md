## **Waking up in the middle of the night**

## carol-wakes-up
She looks outside the window. Its still dark outside. She tries to sleep again, but in the corner of her eye she detects something weird: The dolls.

* [look at the dolls](#look-at-the-dolls)
* [try to sleep again](#try-to-sleep-again)

## look-at-the-dolls
After loooking at the dolls, Carol feels hungry. 

<img width="493" alt="Bildschirmfoto 2022-08-10 um 15 48 28" src="https://user-images.githubusercontent.com/105520369/184103378-54d50314-2368-44b3-b509-633976fc584c.png">

* [go downstairs to find something to eat](#go-downstairs-to-find-something-to-eat)
                    
## try-to-sleep-again
Carol goes back to the bed and lies down again. She closes her eyes and... Suddenly she hears loud noise and child music downstairs. Someone is watching TV downstairs. But who? 
* [go downstairs slowly to find out who's there](#go-downstairs-slowly-to-find-out-who's-there)
* [run down fast to stop the person from escaping](#run-down-fast-to-stop-the-person-from-escaping)
* [go to the light source](#go-to-the-light-source)

## run-down-fast-to-stop-the-person-from-escaping
Carol runs down the stairs. She follows the source of the noises. On her way she crashes into a vase. The vase hobbles and falls with full speed to the ground.
* [catch the vase](#catch-the-vase)
* [go on](#go-on)

## go-downstairs-to-find-something-to-eat
Carol goes down the stairs. She wants to go to the kitchen, but in the hallway she recognizes a flickering light.
* [go to the light source](#go-to-the-light-source)

## go-to-the-light-source
She follows the light to its source, in the livingroom. In the livivngroom she sees the Teletubbies watching a cursed sun on one of their screens, while singing the Teletubbies-show opening-theme. Carol gats nearby slowly. Abrupt they turn their heads in Carols direction and ask "DO YOU WANT TO WATCH A MOVIE?" with a creepy voice.
- agree to watch a movie
- ask wich movie


## catch-the-vase
The vase falls and almost is touching the ground but luckily Carol catches it last second and puts it back to where it was.

## go-on
Luckily the vase dropped on the fluffy carpet. In this moment Carol can see a flickering light.


{
            id: 'go-on',
                convo: [
                    {
                        type: 'text',
                        text: 'Luckily the vase droped on the fluffy carpet. Now carol can see a flickering light at the end of the hallway.',
                    },
                ],
    
            choices: [
                {
                    text: "go to the light source",
                    logic: [
                        {
                            do: [
                                {
                                    type: 'goto',
                                    path: ['go-to-the-light'],
                                },
                            ],
                        },
                    ],
                },
            ],
        },
        {
            id: 'agree-watching',
                convo: [
                    {
                        type: 'text',
                        text: 'Carol agrees to watch a Movie with the Teletubbies. .....................',
                    },
                ],
    
            choices: [
                {
                    text: "..................",
                    logic: [
                        {
                            do: [
                                {
                                    type: 'goto',
                                    path: ['ending'],
                                },
                            ],
                        },
                    ],
                },
            ],
        },
        {
            id: 'ask-which-movie',
                convo: [
                    {
                        type: 'text',
                        text: 'Carol asks which movie thy want to watch. "Its your choice", the yellow Teletubbie whispers. .....................................',
                    },
                ],
    
            choices: [
                {
                    text: "..................",
                    logic: [
                        {
                            do: [
                                {
                                    type: 'goto',
                                    path: ['ending'],
                                },
                            ],
                        },
                    ],
                },
            ],
        },
        {
            id: 'ending',
                convo: [
                    {
                        type: 'text',
                        text: 'end(debugging only)',
                    },
                ],
    
            choices: [
                {
                    text: 'Carol fall asleep.',
                    logic: [
                        {
                            do: [
                                {
                                    type: 'goto',
                                    path: [
                                        'root',
                                        'norman-arrives-at-ASC',
                                        'norman-on-the-plane',
                                        'introduction',
                                    ],
                                },
                            ],
                        },
                    ],
                },
            ],
        },