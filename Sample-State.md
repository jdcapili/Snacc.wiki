```
{
    entities: {
        users: {
            2: {
                id: 2,
                display_name: "Rand User1",
                img_avatar: "assets/avatars/rand.png",
                message_ids: [2,16,25],
                channel_ids: [23,25]
            },
            4: {
                ...
            }
        },
        messages: {
            3: {
                id: 3,
                body: "I need help finishing my project!",
                created_at: 01-01-19 Tuesday 11:11 AM,
                author_id: 2,
                channel_id: 24

            },
            8: {
                id: 8,
                body: "Any plans for lunch guys?",
                created_at: 01-01-19 Tuesday 01:35 PM,
                author_id: 4,
                channel_id: 41

            },
            33: {
                ...
            }
        },
        channels: {
            15: {
                id: 15,
                channel_name: "Project 51",
                workspace_id: 17,
                creator_id: 2,
                member_ids: [2,3,7,9],
                message_ids: [2,4,16]
            },
            19: {
                ...
            }
        },
        dm_groups: {
            22: {
                id: 22,
                group_name: 'Rand User1, Rick, Morty, Summer',
                creator_id: 2,
                member_ids: [5,7,12],
                message_ids: [1,3,4,15]

            },
            30: {
                ...
            }
        },
        errors: {
            login: ['invalid username and/or password'],
            message: ['message body cannot be blank'],
            channel: ['channel name cannot be blank']
        },
        session: {
            id: 1213
        }
    }
}