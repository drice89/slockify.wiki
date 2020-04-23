### Frontend Routes

Our components are organized as follows
* `Root`
  * `App`
    * `Search Bar` (header)
    * `Menu` (navbar and conversation sub components -> broken down below)
    * Main chat component
    * Right side `Panel`

The following routes, defined in `App`, will render components to the right of the left `Menu`
* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /:user_id/:conversation_id
  * path to channel/direct message/group message
* /:user_id/:conversation_id/details/top
  * Open right side panel
* /:user_id/:conversation_id/details/playlist
  * Channel Playlist in right side panel
* /:user_id/:conversation_id/details/info
  * Display user/channel info in right side panel (DM - shows opposite user info, Channel shows Topic/description)
* /:user_id/:conversation_id/details/members
  * shows the members of the conversation - channel and group messages only
* /:user_id/mentions_reactions
  * @User Mentions and Reactions asc by date
* /:user_id/people
  * User index
* /:user_id/browse_channels
  * Channel List




