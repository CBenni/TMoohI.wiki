TMoohI emits a global status periodically, which summarizes the state of the server. This page gives a breakdown of the values it provides
Example data:

    "since": 1444690084.363198, // time the user first connected
    "queue": 0, // number of messages in the queue
    "users": { // maps userkeys to user objects
        "cbenni/3909968": {
            "ClientMessages": 0, // total number of messages sent by clients
            "nick": "cbenni", // twitch nick name
            "connections": { // maps clusters to the connections that have been created to that cluster
                "event": [],
                "normal": [
                    {
                        "server": "192.16.64.175:443", // ip:port combination of the twitch chat (TMI) server
                        "id": "normal/cbenni #1", // unique connection id
                        "connected": true, // true if the connection connected successfully, false else.
                        "channels": [ // list of channels joined by this connection
                            {
                                "key": "#cbenni", // channel key (either #channel or #channel@cluster)
                                "cluster": "normal", // cluster
                                "data": { // stateful channel information
                                    "353": [ // parsed IRC message object
                                        ":cbenni.tmi.twitch.tv 353 cbenni = #cbenni :cbenni", // full message in raw text format
                                        "", // ircv3 data
                                        ":cbenni.tmi.twitch.tv", // username/hostmask
                                        "353", // command
                                        [ // parameters
                                            "cbenni",
                                            "=",
                                            "#cbenni"
                                        ], // trailing data
                                        ":cbenni"
                                    ],
                                    "366": [
                                        ":cbenni.tmi.twitch.tv 366 cbenni #cbenni :End of /NAMES list",
                                        "",
                                        ":cbenni.tmi.twitch.tv",
                                        "366",
                                        [
                                            "cbenni",
                                            "#cbenni"
                                        ],
                                        ":End of /NAMES list"
                                    ],
                                    "JOIN": [
                                        ":cbenni!cbenni@cbenni.tmi.twitch.tv JOIN #cbenni",
                                        "",
                                        ":cbenni!cbenni@cbenni.tmi.twitch.tv",
                                        "JOIN",
                                        [
                                            "#cbenni"
                                        ],
                                        ""
                                    ],
                                    "USERSTATE": [
                                        "@color=#420404;display-name=CBenni;emote-sets=0,166,362,1690,5002,10621,10624,13678;subscriber=0;turbo=0;user-type=mod :tmi.twitch.tv USERSTATE #cbenni",
                                        "@color=#420404;display-name=CBenni;emote-sets=0,166,362,1690,5002,10621,10624,13678;subscriber=0;turbo=0;user-type=mod",
                                        ":tmi.twitch.tv",
                                        "USERSTATE",
                                        [
                                            "#cbenni"
                                        ],
                                        ""
                                    ],
                                    "ROOMSTATE": [
                                        "@broadcaster-lang=;r9k=0;slow=1;subs-only=0 :tmi.twitch.tv ROOMSTATE #cbenni",
                                        "@broadcaster-lang=;r9k=0;slow=1;subs-only=0",
                                        ":tmi.twitch.tv",
                                        "ROOMSTATE",
                                        [
                                            "#cbenni"
                                        ],
                                        ""
                                    ],
                                    "HOSTTARGET": null
                                },
                                "name": "#cbenni"
                            },
                            {
                                "key": "#kbenni.nor",
                                "cluster": "normal",
                                "data": {
                                    "353": [
                                        ":cbenni.tmi.twitch.tv 353 cbenni = #kbenni.nor :cbenni",
                                        "",
                                        ":cbenni.tmi.twitch.tv",
                                        "353",
                                        [
                                            "cbenni",
                                            "=",
                                            "#kbenni.nor"
                                        ],
                                        ":cbenni"
                                    ],
                                    "366": [
                                        ":cbenni.tmi.twitch.tv 366 cbenni #kbenni.nor :End of /NAMES list",
                                        "",
                                        ":cbenni.tmi.twitch.tv",
                                        "366",
                                        [
                                            "cbenni",
                                            "#kbenni.nor"
                                        ],
                                        ":End of /NAMES list"
                                    ],
                                    "JOIN": [
                                        ":cbenni!cbenni@cbenni.tmi.twitch.tv JOIN #kbenni.nor",
                                        "",
                                        ":cbenni!cbenni@cbenni.tmi.twitch.tv",
                                        "JOIN",
                                        [
                                            "#kbenni.nor"
                                        ],
                                        ""
                                    ],
                                    "USERSTATE": [
                                        "@color=#420404;display-name=CBenni;emote-sets=0,166,362,1690,5002,10621,10624,13678;subscriber=0;turbo=0;user-type=mod :tmi.twitch.tv USERSTATE #kbenni.nor",
                                        "@color=#420404;display-name=CBenni;emote-sets=0,166,362,1690,5002,10621,10624,13678;subscriber=0;turbo=0;user-type=mod",
                                        ":tmi.twitch.tv",
                                        "USERSTATE",
                                        [
                                            "#kbenni.nor"
                                        ],
                                        ""
                                    ],
                                    "ROOMSTATE": [
                                        "@broadcaster-lang=;r9k=1;slow=0;subs-only=0 :tmi.twitch.tv ROOMSTATE #kbenni.nor",
                                        "@broadcaster-lang=;r9k=1;slow=0;subs-only=0",
                                        ":tmi.twitch.tv",
                                        "ROOMSTATE",
                                        [
                                            "#kbenni.nor"
                                        ],
                                        ""
                                    ],
                                    "HOSTTARGET": null
                                },
                                "name": "#kbenni"
                            }
                        ],
                        "joinedchannels": [
                            "#cbenni",
                            "#kbenni"
                        ]
                    }
                ],
                "group": []
            },
            "clients": [ // list of clients connected into TMoohI
                {
                    "since": 1444690095.649631,
                    "sent": 0
                }
            ],
            "TMIMessages": 0, // number of TMI messages processed
            "channels": { // list of channels
                "#cbenni": {
                    "key": "#cbenni",
                    "cluster": "normal",
                    "data": {
                        "353": [
                            ":cbenni.tmi.twitch.tv 353 cbenni = #cbenni :cbenni",
                            "",
                            ":cbenni.tmi.twitch.tv",
                            "353",
                            [
                                "cbenni",
                                "=",
                                "#cbenni"
                            ],
                            ":cbenni"
                        ],
                        "366": [
                            ":cbenni.tmi.twitch.tv 366 cbenni #cbenni :End of /NAMES list",
                            "",
                            ":cbenni.tmi.twitch.tv",
                            "366",
                            [
                                "cbenni",
                                "#cbenni"
                            ],
                            ":End of /NAMES list"
                        ],
                        "JOIN": [
                            ":cbenni!cbenni@cbenni.tmi.twitch.tv JOIN #cbenni",
                            "",
                            ":cbenni!cbenni@cbenni.tmi.twitch.tv",
                            "JOIN",
                            [
                                "#cbenni"
                            ],
                            ""
                        ],
                        "USERSTATE": [
                            "@color=#420404;display-name=CBenni;emote-sets=0,166,362,1690,5002,10621,10624,13678;subscriber=0;turbo=0;user-type=mod :tmi.twitch.tv USERSTATE #cbenni",
                            "@color=#420404;display-name=CBenni;emote-sets=0,166,362,1690,5002,10621,10624,13678;subscriber=0;turbo=0;user-type=mod",
                            ":tmi.twitch.tv",
                            "USERSTATE",
                            [
                                "#cbenni"
                            ],
                            ""
                        ],
                        "ROOMSTATE": [
                            "@broadcaster-lang=;r9k=0;slow=1;subs-only=0 :tmi.twitch.tv ROOMSTATE #cbenni",
                            "@broadcaster-lang=;r9k=0;slow=1;subs-only=0",
                            ":tmi.twitch.tv",
                            "ROOMSTATE",
                            [
                                "#cbenni"
                            ],
                            ""
                        ],
                        "HOSTTARGET": null
                    },
                    "name": "#cbenni"
                },
                "#kbenni.nor": {
                    "key": "#kbenni.nor",
                    "cluster": "normal",
                    "data": {
                        "353": [
                            ":cbenni.tmi.twitch.tv 353 cbenni = #kbenni.nor :cbenni",
                            "",
                            ":cbenni.tmi.twitch.tv",
                            "353",
                            [
                                "cbenni",
                                "=",
                                "#kbenni.nor"
                            ],
                            ":cbenni"
                        ],
                        "366": [
                            ":cbenni.tmi.twitch.tv 366 cbenni #kbenni.nor :End of /NAMES list",
                            "",
                            ":cbenni.tmi.twitch.tv",
                            "366",
                            [
                                "cbenni",
                                "#kbenni.nor"
                            ],
                            ":End of /NAMES list"
                        ],
                        "JOIN": [
                            ":cbenni!cbenni@cbenni.tmi.twitch.tv JOIN #kbenni.nor",
                            "",
                            ":cbenni!cbenni@cbenni.tmi.twitch.tv",
                            "JOIN",
                            [
                                "#kbenni.nor"
                            ],
                            ""
                        ],
                        "USERSTATE": [
                            "@color=#420404;display-name=CBenni;emote-sets=0,166,362,1690,5002,10621,10624,13678;subscriber=0;turbo=0;user-type=mod :tmi.twitch.tv USERSTATE #kbenni.nor",
                            "@color=#420404;display-name=CBenni;emote-sets=0,166,362,1690,5002,10621,10624,13678;subscriber=0;turbo=0;user-type=mod",
                            ":tmi.twitch.tv",
                            "USERSTATE",
                            [
                                "#kbenni.nor"
                            ],
                            ""
                        ],
                        "ROOMSTATE": [
                            "@broadcaster-lang=;r9k=1;slow=0;subs-only=0 :tmi.twitch.tv ROOMSTATE #kbenni.nor",
                            "@broadcaster-lang=;r9k=1;slow=0;subs-only=0",
                            ":tmi.twitch.tv",
                            "ROOMSTATE",
                            [
                                "#kbenni.nor"
                            ],
                            ""
                        ],
                        "HOSTTARGET": null
                    },
                    "name": "#kbenni"
                }
            }
        }
    }
