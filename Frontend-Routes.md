# Frontend Routes

Our component are organized as follows
* `/` : Splash page
* `Root`
  * `App`
    * `NavBar`
    * `Sidebar`
      * `SidebarHeader` (dropdown with signout, etc...)
      * `ChannelsIndex`
      * `DMGroupsIndex`
    * `Main`: `/api/workspace/:workspaceId`
      * `Channel`: `/channels/:channelId`
        * `MessagesIndex`
          * `Message`:  `/messages/:id`
      * `DMGroup`: `/dmGroups/:dmGroupId`
        * `MessagesIndex`
          * `Message`: `/messages/:id`
      * `MessageFrom`
