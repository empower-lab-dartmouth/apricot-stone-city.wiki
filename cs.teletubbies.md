## **Waking up in the middle of the night**

## carol-wakes-up
She looks outside the window. Its still dark outside. She tries to sleep again, but in the corner of her eye she detects something weird: the dolls
                },
                {
                    type: 'text',
                    text: 'Carol wakes up',
                },
            ],

            choices: [
                {
                    text: 'look at the dolls',
                    logic: [
                        {
                            do: [
                                {
                                    type: 'goto',
                                    path: ['look-at-the-dolls'],
                                },
                            ],
                        },
                    ],
                },
                {
                    text: 'try to sleep again',
                    logic: [
                        {
                            do: [
                                {
                                    type: 'goto',
                                    path: ['try-to-sleep'],
                                },
                            ],
                        },
                    ],
                },
            ],
        },
        {
            id: 'look-at-the-dolls',
            convo: [
                {
                    type: 'text',
                    text: 'After loooking at the dolls, Carol feels hungry ',
                },
                {
                    type: 'image',
                    src: 'https://user-images.githubusercontent.com/105520369/184097858-ef6efa21-8d54-4203-bd97-132ee31ecf53.png',
                },
            ],

            choices: [
                {
                    text: "go downstairs to find something to eat",
                    logic: [
                        {
                            do: [
                                {
                                    type: 'goto',
                                    path: ['go-downstairs-to-eat'],
                                },
                            ],
                        },
                    ],
                },
                {
                    text: 'try to sleep again',
                    logic: [
                        {
                            do: [
                                {
                                    type: 'goto',
                                    path: ['try-to-sleep'],
                                },
                            ],
                        },
                    ],
                },
            ],
        },
        {
            id: 'try-to-sleep',
            convo: [
                {
                    type: 'text',
                    text: 'Carol goes back to the bed and lies down again. She closes her eyes and... *loud noise and child music*. Someone is watching TV or something downstairs',
                },
            ],

            choices: [
                {
                    text: "go downstairs slowly to find out whos there",
                    logic: [
                        {
                            do: [
                                {
                                    type: 'goto',
                                    path: ['go-downstairs-slowly'],
                                },
                            ],
                        },
                    ],
                },
                {
                    text: 'run down fast to stop the person from escaping',
                    logic: [
                        {
                            do: [
                                {
                                    type: 'goto',
                                    path: ['run-downstairs'],
                                },
                            ],
                        },
                    ],
                },
            ],
        },
        {
            id: 'go-downstairs-to-eat',
            convo: [
                {
                    type: 'text',
                    text: 'Carol goes down the stairs. She wants to go to the kitchen, but in the hallway she recognizes a flickering light',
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
            id: 'go-downstairs-slowly',
            convo: [
                {
                    type: 'text',
                    text: 'Carol slowly goes to the staircase and sneaks down. In the hallway she recognizes a flickering light',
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
            id: 'run-downstairs',
            convo: [
                {
                    type: 'text',
                    text: 'Carol runs down the stairs. She follows the source of the noises. On her way she crashes into a vase.',
                },
            ],

            choices: [
                {
                    text: "catch the vase",
                    logic: [
                        {
                            do: [
                                {
                                    type: 'goto',
                                    path: ['catch-the-vase'],
                                },
                            ],
                        },
                    ],
                },
                {
                    text: "go on",
                    logic: [
                        {
                            do: [

                                {
                                    type: 'goto',
                                    path: ['go-on'],
                                    
                                },
                            ],
                        },
                    ],
                },
            ],
        },
        {
            id: 'go-to-the-light',
            convo: [
                {
                    type: 'text',
                    text: 'Carol gats nearby slowly. Abrupt they turn their heads in Carols direction and ask "DO YOU WANT TO WATCH A MOVIE" with a creepy voice'
                },
                {
                    type: 'text',
                    text: 'She follows the light to its source, in the livingroom. In the livivngroom she sees the Teletubbies watching a cursed sun on one of their screens, while singing the Teletubbies-show opening-theme.',
                },
            ],

            choices: [
                {
                    text: "agree to watch a movie",
                    logic: [
                        {
                            do: [
                                {
                                    type: 'goto',
                                    path: ['agree-watching'],
                                },
                            ],
                        },
                    ],
                },
                {
                    text: "ask which movie",
                    logic: [
                        {
                            do: [
                                {
                                    type: 'goto',
                                    path: ['ask-which-movie'],
                                },
                            ],
                        },
                    ],
                },
            ],
        },
        {
        id: 'catch-the-vase',
            convo: [
                {
                    type: 'text',
                    text: 'Carol just catches the vase closely',
                },
            ],

            choices: [
                {
                    text: "go on",
                    logic: [
                        {
                            do: [
                                {
                                    type: 'goto',
                                    path: ['go-on-2'],
                                },
                            ],
                        },
                    ],
                },
            ],
        },
        {
            id: 'go-on',
                convo: [
                    {
                        type: 'text',
                        text: 'Luckily the vase droped on the fluffy carpet. Now carol can see a flickering light',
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
    ],
})

export default teletubbies