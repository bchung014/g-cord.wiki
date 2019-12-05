# Frontend Routes

* `Root`
    * `App`
        * `Navbar`
        * `Main`
        * `Footer`

The `Main` component will be architect-ed as follows:
* `/`
    * `Splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/servers`
    * `ServerForm`
    * `ServerIndex`
    * `DirectMessages`
* `/servers/:serverId/:channelId`
    * `ChannelIndex`
    * `MemberIndex`
    * `ChannelChat`