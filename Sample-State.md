   
   ```
{
        entities {
            users: {
                1: {
                    id: 1,
                    email: "person1@gmail.com",
                    name: "Person One"
                },
                2: {
                    id: 2,
                    email: "person2@gmail.com",
                    name: "Person Two"
                },
                3: {
                    id: 3,
                    email: "person3@gmail.com",
                    name: "Person Three"
                },
            },
            anime: {
                    1: {
                        id: 1,
                        name: "Attack On Titans",
                        description: "It is set in a world where 
                        humanity lives inside cities surrounded by three enormous walls 
                        that protect them from the gigantic man-eating humanoids referred to as Titans; 
                        the story follows Eren Yeager, who vows to exterminate the Titans after a Titan 
                        brings about the destruction of his hometown and the death of his mother.",
                        year: "2013"
                    },
                    2: {
                        id: 2,
                        name: "Cowboy Bebop",
                        description: " IThe futuristic misadventures and tragedies 
                        of an easygoing bounty hunter and his partners.
                        Spike Spiegel is a bounty hunter in the far future with an easy going 
                        attitude and some deadly skill at martial arts.",
                        year: "1998"
                    },
                    3: {
                        id: 3,
                        name: "Demon Slayer",
                        description: " It follows Tanjiro Kamado and his sister Nezuko Kamado as 
                        they seek a cure to Nezuko's demon curse. 
                        Tanjiro and Nezuko become entangled in the affairs of a secret society, 
                        known as the Demon Slayer Corps, that have been waging a secret war against demons for centuries.",
                        year: "2019"
                    }
                }
            watchLists: {
                1: {
                    id: 1,
                    watcherId: 2,
                    watchedId: 3 
                },
                 2: {
                    id: 2,
                    watcherId: 1,
                    watchedId: 2 
                },
                 3: {
                    id: 3,
                    watcherId: 1,
                    watchedId: 3 
                }
            }
            genres: {
                1: {
                    id: 1,
                    name: shonen,

                },
                2: {
                    id: 2,
                    name: adventure
                },
                3: {
                    id: 3,
                    name: action
                }
            }
            filters: {
                1: {
                    filteredId: 3,
                    filterId: 1

                },
                2: {
                    filteredId: 1,
                    filterId: 2

                },
                3: {
                    filteredId: 2,
                    filterId: 2
                }
            } 
        },
        ui: {
            modal: search
            loading: true
        },
        errors: {
            login: [incorrect username or password],
            SignIn: [],
            name: [name can't be more than 15 characters]
        },
        session: { currentUserId: 3 }
        
    }