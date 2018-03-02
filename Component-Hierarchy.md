disMike Component Hierarchy


**Session**
* SessionFormContainer
  * SessionForm
  * NewUserForm



**ServerPage**
* NavBar
  * ServerIndexContainer
    * ServerIndexItem
      * ChannelIndexContainer - /server/:id
        * ChannelIndexItem - /server/:id/:id
        * CreateChannelForm
      * MessageIndexContainer
        * MessageIndexItem
      * UserIndexContainer - /server/:id/
        * UserIndexItem
    * CreateServerForm
      


**CreateServerForm**
  * CreateServer
  * JoinServer
     * ServerIndexItem [:id]



**CreateChannelForm**
  * CreateChannel

**CreateMessageForm**
  * CreateMessage


**UserSearch**
* UserSearchIndex
  * UserSearchIndexItem

