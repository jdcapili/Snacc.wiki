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
    * `Main`:
      * `Channel`: `/channels/:channelId`
        * `MessagesIndex`
          * `Message`:  `/messages/:id`
      * `DMGroup`: `/dmGroups/:dmGroupId`
        * `MessagesIndex`
          * `Message`: `/messages/:id`
      * `MessageForm`
      * `ModalForm` (for Channel and DMGroup creation)
