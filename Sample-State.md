```
{
    entities: {
        users: {
            2: {
                id: 2,
                display_name: "Rand User1",
                img_avatar: "assets/avatars/rand.png",
                message_id: [2,16,25],
                channel_id: [23,25]
            },
            4: {
                ...
            }
        },
        messages: {
            3: {
                id: 3,
                body: "I need help finishing my project!",
                author_id: 2,
                channel_id: 24

            },
            8: {
                id: 8,
                body: "Any plans for lunch guys?",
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
                name: "Project 51",
                workspace_id: 17,
                creator_id: 2,
                member_ids: [3,7,9]
            },
            19: {
                ...
            }
        },
        dm_groups: {
            22: {
                id: 22,
                creator_id: 2,
                member_ids: [5,7,12]

            },
            30: {
                ...
            }
        },
        workspaces: {
            20: {
                id: 20,
                name: "C 137",
                admin_id: 11
                member_ids: [15,18,20]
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
            currentUserId: 1213
        }
    }
}