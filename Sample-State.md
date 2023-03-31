    {
        entities: {
	        users: {
                1: {
                    id: 1, 
                    username: "papaya",
                    tag: 1234, 
                    email: "holymoly@gmail.com"
                },
                2: {
                    id: 2, 
                    username: "$47hi-liter"
                    tag: 1891,
                    email: "timwhatsup@gmail.com"
                },
                3: {
                    id: 3,
                    username: "IHaveNoroVirus",
                    tag: 8104,
                    email: "jupiter@who.com"
                }
            },


            servers: {
                1: {
                    id: 1,
                    name: "community",
                    owner_id: 2,
                    subscribers: [
                        1, 2, 3
                    ]
                },
                2: {
                    id: 2,
                    name: "StepppingOnLegos"
                    ownerId: 3,
                    subscribers: [
                        1, 3
                    ]
                }
            },
            privateConvos: {
                1: {
                    id: 1, 
                    users: [
                        1, 2
                    ]
                },
                2: {
                    id: 2,
                    users: [
                        1, 3
                    ]
                }
            },
            messages: {
                1: {
                    id: 1, 
                    authorId: 3, 
                    content: "i'm so sick and i stepped on a lego lmao"
                    contextId: 2
                },
                2: {
                    id: 2,
                    authorId: 2, 
                    content: "rip"
                    contextId: 2
                }
                3: {
                    id: 3,
                    authorId: 3, 
                    content: "im so sad"
                    contextId: 2
                }
            },
            privateMessages: {
                1: {
                    id: 1,
                    authorId: 3,
                    content: "am I talking too muich?"
                    convoId: 2
                }, 
                2: {
                    id: 2, 
                    authorId: 1, 
                    content: "I hate people who make typos"
                    convoId: 2
                }
            ,}
            serverSubscriptions: {
                1: {
                    id: 1, 
                    subscriberId: 3, 
                    serverId: 1, 
                }, 
                2: {
                    id: 2, 
                    subscriberId: 1, 
                    serverId: 2
                }
	    },
	    session: {
		user: {id: 1 }
	    },
	    ui: {
		modalOpen: true
	    },
	    errors: {
		userErrors: [],
		sessionErrors: [],
	    }
    }