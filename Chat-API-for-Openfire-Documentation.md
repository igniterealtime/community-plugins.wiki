# Chat API for Openfire

Chat API REST+SSE Documentation

## Access

## <a name="__Methods">Methods</a>

[ Jump to [Models](#__Models) ]

### Table of Contents

#### [Admin](#Admin)

*   [`get /restapi/v1/archive/messages/unread/{jid}`](#restapiV1ArchiveMessagesUnreadJidGet)
*   [`delete /restapi/v1/bookmarks/{bookmarkID}`](#restapiV1BookmarksBookmarkIDDelete)
*   [`get /restapi/v1/bookmarks/{bookmarkID}`](#restapiV1BookmarksBookmarkIDGet)
*   [`delete /restapi/v1/bookmarks/{bookmarkID}/property`](#restapiV1BookmarksBookmarkIDPropertyDelete)
*   [`get /restapi/v1/bookmarks/{bookmarkID}/property`](#restapiV1BookmarksBookmarkIDPropertyGet)
*   [`put /restapi/v1/bookmarks/{bookmarkID}/property`](#restapiV1BookmarksBookmarkIDPropertyPut)
*   [`put /restapi/v1/bookmarks/{bookmarkID}`](#restapiV1BookmarksBookmarkIDPut)
*   [`get /restapi/v1/bookmarks/`](#restapiV1BookmarksGet)
*   [`post /restapi/v1/bookmarks`](#restapiV1BookmarksPost)
*   [`get /restapi/v1/bookmarks/user/{userID}`](#restapiV1BookmarksUserUserIDGet)
*   [`get /restapi/v1/bookmarks/userid`](#restapiV1BookmarksUseridGet)
*   [`get /restapi/v1/chatrooms`](#restapiV1ChatroomsGet)
*   [`post /restapi/v1/chatrooms`](#restapiV1ChatroomsPost)
*   [`delete /restapi/v1/chatrooms/{roomName}/admins/group/{groupname}`](#restapiV1ChatroomsRoomNameAdminsGroupGroupnameDelete)
*   [`post /restapi/v1/chatrooms/{roomName}/admins/group/{groupname}`](#restapiV1ChatroomsRoomNameAdminsGroupGroupnamePost)
*   [`delete /restapi/v1/chatrooms/{roomName}/admins/{jid}`](#restapiV1ChatroomsRoomNameAdminsJidDelete)
*   [`post /restapi/v1/chatrooms/{roomName}/admins/{jid}`](#restapiV1ChatroomsRoomNameAdminsJidPost)
*   [`delete /restapi/v1/chatrooms/{roomName}`](#restapiV1ChatroomsRoomNameDelete)
*   [`get /restapi/v1/chatrooms/{roomName}`](#restapiV1ChatroomsRoomNameGet)
*   [`delete /restapi/v1/chatrooms/{roomName}/members/group/{groupname}`](#restapiV1ChatroomsRoomNameMembersGroupGroupnameDelete)
*   [`post /restapi/v1/chatrooms/{roomName}/members/group/{groupname}`](#restapiV1ChatroomsRoomNameMembersGroupGroupnamePost)
*   [`delete /restapi/v1/chatrooms/{roomName}/members/{jid}`](#restapiV1ChatroomsRoomNameMembersJidDelete)
*   [`post /restapi/v1/chatrooms/{roomName}/members/{jid}`](#restapiV1ChatroomsRoomNameMembersJidPost)
*   [`get /restapi/v1/chatrooms/{roomName}/occupants`](#restapiV1ChatroomsRoomNameOccupantsGet)
*   [`delete /restapi/v1/chatrooms/{roomName}/outcasts/group/{groupname}`](#restapiV1ChatroomsRoomNameOutcastsGroupGroupnameDelete)
*   [`post /restapi/v1/chatrooms/{roomName}/outcasts/group/{groupname}`](#restapiV1ChatroomsRoomNameOutcastsGroupGroupnamePost)
*   [`delete /restapi/v1/chatrooms/{roomName}/outcasts/{jid}`](#restapiV1ChatroomsRoomNameOutcastsJidDelete)
*   [`post /restapi/v1/chatrooms/{roomName}/outcasts/{jid}`](#restapiV1ChatroomsRoomNameOutcastsJidPost)
*   [`delete /restapi/v1/chatrooms/{roomName}/owners/group/{groupname}`](#restapiV1ChatroomsRoomNameOwnersGroupGroupnameDelete)
*   [`post /restapi/v1/chatrooms/{roomName}/owners/group/{groupname}`](#restapiV1ChatroomsRoomNameOwnersGroupGroupnamePost)
*   [`delete /restapi/v1/chatrooms/{roomName}/owners/{jid}`](#restapiV1ChatroomsRoomNameOwnersJidDelete)
*   [`post /restapi/v1/chatrooms/{roomName}/owners/{jid}`](#restapiV1ChatroomsRoomNameOwnersJidPost)
*   [`get /restapi/v1/chatrooms/{roomName}/participants`](#restapiV1ChatroomsRoomNameParticipantsGet)
*   [`put /restapi/v1/chatrooms/{roomName}`](#restapiV1ChatroomsRoomNamePut)
*   [`get /restapi/v1/groups`](#restapiV1GroupsGet)
*   [`delete /restapi/v1/groups/{groupName}`](#restapiV1GroupsGroupNameDelete)
*   [`get /restapi/v1/groups/{groupName}`](#restapiV1GroupsGroupNameGet)
*   [`put /restapi/v1/groups/{groupName}`](#restapiV1GroupsGroupNamePut)
*   [`post /restapi/v1/groups`](#restapiV1GroupsPost)
*   [`delete /restapi/v1/lockouts/{username}`](#restapiV1LockoutsUsernameDelete)
*   [`post /restapi/v1/lockouts/{username}`](#restapiV1LockoutsUsernamePost)
*   [`post /restapi/v1/messages/users`](#restapiV1MessagesUsersPost)
*   [`get /restapi/v1/sessions`](#restapiV1SessionsGet)
*   [`delete /restapi/v1/sessions/{username}`](#restapiV1SessionsUsernameDelete)
*   [`get /restapi/v1/sessions/{username}`](#restapiV1SessionsUsernameGet)
*   [`post /restapi/v1/sipaccounts/close/{username}`](#restapiV1SipaccountsCloseUsernamePost)
*   [`get /restapi/v1/sipaccounts/extension/{extension}`](#restapiV1SipaccountsExtensionExtensionGet)
*   [`get /restapi/v1/sipaccounts`](#restapiV1SipaccountsGet)
*   [`post /restapi/v1/sipaccounts/open/{username}`](#restapiV1SipaccountsOpenUsernamePost)
*   [`post /restapi/v1/sipaccounts`](#restapiV1SipaccountsPost)
*   [`delete /restapi/v1/sipaccounts/{username}`](#restapiV1SipaccountsUsernameDelete)
*   [`get /restapi/v1/sipaccounts/username/{username}`](#restapiV1SipaccountsUsernameUsernameGet)
*   [`get /restapi/v1/system/properties`](#restapiV1SystemPropertiesGet)
*   [`post /restapi/v1/system/properties`](#restapiV1SystemPropertiesPost)
*   [`delete /restapi/v1/system/properties/{propertyKey}`](#restapiV1SystemPropertiesPropertyKeyDelete)
*   [`get /restapi/v1/system/properties/{propertyKey}`](#restapiV1SystemPropertiesPropertyKeyGet)
*   [`put /restapi/v1/system/properties/{propertyKey}`](#restapiV1SystemPropertiesPropertyKeyPut)
*   [`get /restapi/v1/system/statistics/sessions`](#restapiV1SystemStatisticsSessionsGet)
*   [`get /restapi/v1/users`](#restapiV1UsersGet)
*   [`post /restapi/v1/users`](#restapiV1UsersPost)
*   [`delete /restapi/v1/users/{username}`](#restapiV1UsersUsernameDelete)
*   [`get /restapi/v1/users/{username}`](#restapiV1UsersUsernameGet)
*   [`delete /restapi/v1/users/{username}/groups`](#restapiV1UsersUsernameGroupsDelete)
*   [`get /restapi/v1/users/{username}/groups`](#restapiV1UsersUsernameGroupsGet)
*   [`delete /restapi/v1/users/{username}/groups/{groupName}`](#restapiV1UsersUsernameGroupsGroupNameDelete)
*   [`post /restapi/v1/users/{username}/groups/{groupName}`](#restapiV1UsersUsernameGroupsGroupNamePost)
*   [`post /restapi/v1/users/{username}/groups`](#restapiV1UsersUsernameGroupsPost)
*   [`put /restapi/v1/users/{username}`](#restapiV1UsersUsernamePut)
*   [`get /restapi/v1/users/{username}/roster`](#restapiV1UsersUsernameRosterGet)
*   [`post /restapi/v1/users/{username}/roster`](#restapiV1UsersUsernameRosterPost)
*   [`delete /restapi/v1/users/{username}/roster/{rosterJid}`](#restapiV1UsersUsernameRosterRosterJidDelete)
*   [`put /restapi/v1/users/{username}/roster/{rosterJid}`](#restapiV1UsersUsernameRosterRosterJidPut)
*   [`get /restapi/v1/userservice`](#restapiV1UserserviceGet)
*   [`post /restapi/v1/userservice`](#restapiV1UserservicePost)

#### [Chat](#Chat)

*   [`get /restapi/v1/chat/contacts`](#restapiV1ChatContactsGet)
*   [`post /restapi/v1/chat/contacts`](#restapiV1ChatContactsPost)
*   [`delete /restapi/v1/chat/contacts/{rosterJid}`](#restapiV1ChatContactsRosterJidDelete)
*   [`put /restapi/v1/chat/contacts/{rosterJid}`](#restapiV1ChatContactsRosterJidPut)
*   [`get /restapi/v1/chat/messages`](#restapiV1ChatMessagesGet)
*   [`post /restapi/v1/chat/messages/{to}`](#restapiV1ChatMessagesToPost)
*   [`post /restapi/v1/chat/presence`](#restapiV1ChatPresencePost)
*   [`get /restapi/v1/chat/rooms`](#restapiV1ChatRoomsGet)
*   [`delete /restapi/v1/chat/rooms/{roomName}`](#restapiV1ChatRoomsRoomNameDelete)
*   [`get /restapi/v1/chat/rooms/{roomName}`](#restapiV1ChatRoomsRoomNameGet)
*   [`post /restapi/v1/chat/rooms/{roomName}/{invitedJid}`](#restapiV1ChatRoomsRoomNameInvitedJidPost)
*   [`get /restapi/v1/chat/rooms/{roomName}/occupants`](#restapiV1ChatRoomsRoomNameOccupantsGet)
*   [`get /restapi/v1/chat/rooms/{roomName}/participants`](#restapiV1ChatRoomsRoomNameParticipantsGet)
*   [`post /restapi/v1/chat/rooms/{roomName}`](#restapiV1ChatRoomsRoomNamePost)
*   [`put /restapi/v1/chat/rooms/{roomName}`](#restapiV1ChatRoomsRoomNamePut)
*   [`get /restapi/v1/chat/users`](#restapiV1ChatUsersGet)
*   [`delete /restapi/v1/chat/users/{propertyName}`](#restapiV1ChatUsersPropertyNameDelete)
*   [`post /restapi/v1/chat/users/{propertyName}`](#restapiV1ChatUsersPropertyNamePost)
*   [`post /restapi/v1/chat/xmpp`](#restapiV1ChatXmppPost)

# <a name="Admin">Admin</a>

<a name="restapiV1ArchiveMessagesUnreadJidGet"></a>

<a name="restapiV1ArchiveMessagesUnreadJidGet"></a>

    get /restapi/v1/archive/messages/unread/{jid}



Retrieve all unread chat messages delivered offline (<span class="nickname">restapiV1ArchiveMessagesUnreadJidGet)

### Path parameters

jid (required)

<span class="param-type">Path Parameter —



### Return type

[MsgArchiveEntity](#MsgArchiveEntity)

### Example data

Content-Type: application/json

    {
      "jid" : "aeiou",
      "count" : 123
    }

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [MsgArchiveEntity](#MsgArchiveEntity)

* * *

<a name="restapiV1BookmarksBookmarkIDDelete"></a>

<a name="restapiV1BookmarksBookmarkIDDelete"></a>

    delete /restapi/v1/bookmarks/{bookmarkID}



(<span class="nickname">restapiV1BookmarksBookmarkIDDelete)

### Path parameters


bookmarkID (required)

<span class="param-type">Path Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1BookmarksBookmarkIDGet"></a>

<a name="restapiV1BookmarksBookmarkIDGet"></a>

    get /restapi/v1/bookmarks/{bookmarkID}



(<span class="nickname">restapiV1BookmarksBookmarkIDGet)

### Path parameters



bookmarkID (required)

<span class="param-type">Path Parameter —



### Return type

[Bookmark](#Bookmark)

### Example data

Content-Type: application/json

    {
      "bookmarkID" : 123,
      "globalBookmark" : true,
      "propertyNames" : "{}",
      "name" : "aeiou",
      "property" : "aeiou",
      "groups" : [ "aeiou" ],
      "type" : "aeiou",
      "value" : "aeiou",
      "properties" : [ "aeiou" ],
      "users" : [ "aeiou" ]
    }

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [Bookmark](#Bookmark)

* * *

<a name="restapiV1BookmarksBookmarkIDPropertyDelete"></a>

<a name="restapiV1BookmarksBookmarkIDPropertyDelete"></a>

    delete /restapi/v1/bookmarks/{bookmarkID}/property



(<span class="nickname">restapiV1BookmarksBookmarkIDPropertyDelete)

### Path parameters



bookmarkID (required)

<span class="param-type">Path Parameter —



### Query parameters



name (required)

<span class="param-type">Query Parameter —



### Return type

[Bookmark](#Bookmark)

### Example data

Content-Type:

### Responses

#### 200

OK [Bookmark](#Bookmark)

* * *

<a name="restapiV1BookmarksBookmarkIDPropertyGet"></a>

<a name="restapiV1BookmarksBookmarkIDPropertyGet"></a>

    get /restapi/v1/bookmarks/{bookmarkID}/property



(<span class="nickname">restapiV1BookmarksBookmarkIDPropertyGet)

### Path parameters



bookmarkID (required)

<span class="param-type">Path Parameter —



### Query parameters



name (required)

<span class="param-type">Query Parameter —



### Return type

String

### Example data

Content-Type:

### Responses

#### 200

OK [String](#String)

* * *

<a name="restapiV1BookmarksBookmarkIDPropertyPut"></a>

<a name="restapiV1BookmarksBookmarkIDPropertyPut"></a>

    put /restapi/v1/bookmarks/{bookmarkID}/property



(<span class="nickname">restapiV1BookmarksBookmarkIDPropertyPut)

### Path parameters



bookmarkID (required)

<span class="param-type">Path Parameter —



### Query parameters



name (required)

<span class="param-type">Query Parameter —

value (required)

<span class="param-type">Query Parameter —



### Return type

[Bookmark](#Bookmark)

### Example data

Content-Type:

### Responses

#### 200

OK [Bookmark](#Bookmark)

* * *

<a name="restapiV1BookmarksBookmarkIDPut"></a>

<a name="restapiV1BookmarksBookmarkIDPut"></a>

    put /restapi/v1/bookmarks/{bookmarkID}



(<span class="nickname">restapiV1BookmarksBookmarkIDPut)

### Path parameters



bookmarkID (required)

<span class="param-type">Path Parameter —



### Request body



body [Bookmark](#Bookmark) (required)

<span class="param-type">Body Parameter —



### Return type

[Bookmark](#Bookmark)

### Example data

Content-Type:

### Responses

#### 200

OK [Bookmark](#Bookmark)

* * *

<a name="restapiV1BookmarksGet"></a>

<a name="restapiV1BookmarksGet"></a>

    get /restapi/v1/bookmarks/



(<span class="nickname">restapiV1BookmarksGet)

### Return type

[Bookmarks](#Bookmarks)

### Example data

Content-Type: application/json

    {
      "bookmarks" : [ {
        "bookmarkID" : 123,
        "globalBookmark" : true,
        "propertyNames" : "{}",
        "name" : "aeiou",
        "property" : "aeiou",
        "groups" : [ "aeiou" ],
        "type" : "aeiou",
        "value" : "aeiou",
        "properties" : [ "aeiou" ],
        "users" : [ "aeiou" ]
      } ]
    }


### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [Bookmarks](#Bookmarks)

* * *

<a name="restapiV1BookmarksPost"></a>

<a name="restapiV1BookmarksPost"></a>

    post /restapi/v1/bookmarks



(<span class="nickname">restapiV1BookmarksPost)

### Request body



body [Bookmark](#Bookmark) (required)

<span class="param-type">Body Parameter —



### Return type

[Bookmark](#Bookmark)

### Example data

Content-Type:

### Responses

#### 200

OK [Bookmark](#Bookmark)

* * *

<a name="restapiV1BookmarksUserUserIDGet"></a>

<a name="restapiV1BookmarksUserUserIDGet"></a>

    get /restapi/v1/bookmarks/user/{userID}



(<span class="nickname">restapiV1BookmarksUserUserIDGet)

### Path parameters



userID (required)

<span class="param-type">Path Parameter —



### Return type

[Bookmarks](#Bookmarks)

### Example data

Content-Type:

### Responses

#### 200

OK [Bookmarks](#Bookmarks)

* * *

<a name="restapiV1BookmarksUseridGet"></a>

<a name="restapiV1BookmarksUseridGet"></a>

    get /restapi/v1/bookmarks/userid



(<span class="nickname">restapiV1BookmarksUseridGet)

### Query parameters



userid (required)

<span class="param-type">Query Parameter —



### Return type

String

### Example data

Content-Type:

### Responses

#### 200

OK [String](#String)

* * *

<a name="restapiV1ChatroomsGet"></a>

<a name="restapiV1ChatroomsGet"></a>

    get /restapi/v1/chatrooms



(<span class="nickname">restapiV1ChatroomsGet)

### Query parameters



expandGroups (optional)

<span class="param-type">Query Parameter —

search (required)

<span class="param-type">Query Parameter —

servicename (optional)

<span class="param-type">Query Parameter —

type (optional)

<span class="param-type">Query Parameter —



### Return type

[MUCRoomEntities](#MUCRoomEntities)

### Example data

Content-Type: application/json

    {
      "mucRooms" : [ {
        "registrationEnabled" : true,
        "maxUsers" : 123,
        "moderated" : true,
        "subject" : "aeiou",
        "description" : "aeiou",
        "owners" : [ "aeiou" ],
        "password" : "aeiou",
        "outcastGroups" : [ "aeiou" ],
        "ownerGroups" : [ "aeiou" ],
        "logEnabled" : true,
        "members" : [ "aeiou" ],
        "canAnyoneDiscoverJID" : true,
        "canOccupantsChangeSubject" : true,
        "canChangeNickname" : true,
        "memberGroups" : [ "aeiou" ],
        "persistent" : true,
        "adminGroups" : [ "aeiou" ],
        "publicRoom" : true,
        "outcasts" : [ "aeiou" ],
        "broadcastPresenceRoles" : [ "aeiou" ],
        "creationDate" : "{}",
        "membersOnly" : true,
        "canOccupantsInvite" : true,
        "roomName" : "aeiou",
        "loginRestrictedToNickname" : true,
        "modificationDate" : "{}",
        "naturalName" : "aeiou",
        "admins" : [ "aeiou" ]
      } ]
    }

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [MUCRoomEntities](#MUCRoomEntities)

* * *

<a name="restapiV1ChatroomsPost"></a>

<a name="restapiV1ChatroomsPost"></a>

    post /restapi/v1/chatrooms



(<span class="nickname">restapiV1ChatroomsPost)

### Request body



body [MUCRoomEntity](#MUCRoomEntity) (required)

<span class="param-type">Body Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1ChatroomsRoomNameAdminsGroupGroupnameDelete"></a>

<a name="restapiV1ChatroomsRoomNameAdminsGroupGroupnameDelete"></a>

    delete /restapi/v1/chatrooms/{roomName}/admins/group/{groupname}



(<span class="nickname">restapiV1ChatroomsRoomNameAdminsGroupGroupnameDelete)

### Path parameters



groupname (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatroomsRoomNameAdminsGroupGroupnamePost"></a>

<a name="restapiV1ChatroomsRoomNameAdminsGroupGroupnamePost"></a>

    post /restapi/v1/chatrooms/{roomName}/admins/group/{groupname}



(<span class="nickname">restapiV1ChatroomsRoomNameAdminsGroupGroupnamePost)

### Path parameters



groupname (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1ChatroomsRoomNameAdminsJidDelete"></a>

<a name="restapiV1ChatroomsRoomNameAdminsJidDelete"></a>

    delete /restapi/v1/chatrooms/{roomName}/admins/{jid}



(<span class="nickname">restapiV1ChatroomsRoomNameAdminsJidDelete)

### Path parameters



jid (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatroomsRoomNameAdminsJidPost"></a>

<a name="restapiV1ChatroomsRoomNameAdminsJidPost"></a>

    post /restapi/v1/chatrooms/{roomName}/admins/{jid}



(<span class="nickname">restapiV1ChatroomsRoomNameAdminsJidPost)

### Path parameters



jid (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1ChatroomsRoomNameDelete"></a>

<a name="restapiV1ChatroomsRoomNameDelete"></a>

    delete /restapi/v1/chatrooms/{roomName}



(<span class="nickname">restapiV1ChatroomsRoomNameDelete)

### Path parameters



roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatroomsRoomNameGet"></a>

<a name="restapiV1ChatroomsRoomNameGet"></a>

    get /restapi/v1/chatrooms/{roomName}



(<span class="nickname">restapiV1ChatroomsRoomNameGet)

### Path parameters



roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



expandGroups (optional)

<span class="param-type">Query Parameter —

servicename (optional)

<span class="param-type">Query Parameter —



### Return type

[MUCRoomEntity](#MUCRoomEntity)

### Example data

Content-Type: application/json

    {
      "registrationEnabled" : true,
      "maxUsers" : 123,
      "moderated" : true,
      "subject" : "aeiou",
      "description" : "aeiou",
      "owners" : [ "aeiou" ],
      "password" : "aeiou",
      "outcastGroups" : [ "aeiou" ],
      "ownerGroups" : [ "aeiou" ],
      "logEnabled" : true,
      "members" : [ "aeiou" ],
      "canAnyoneDiscoverJID" : true,
      "canOccupantsChangeSubject" : true,
      "canChangeNickname" : true,
      "memberGroups" : [ "aeiou" ],
      "persistent" : true,
      "adminGroups" : [ "aeiou" ],
      "publicRoom" : true,
      "outcasts" : [ "aeiou" ],
      "broadcastPresenceRoles" : [ "aeiou" ],
      "creationDate" : "{}",
      "membersOnly" : true,
      "canOccupantsInvite" : true,
      "roomName" : "aeiou",
      "loginRestrictedToNickname" : true,
      "modificationDate" : "{}",
      "naturalName" : "aeiou",
      "admins" : [ "aeiou" ]
    }

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [MUCRoomEntity](#MUCRoomEntity)

* * *

<a name="restapiV1ChatroomsRoomNameMembersGroupGroupnameDelete"></a>

<a name="restapiV1ChatroomsRoomNameMembersGroupGroupnameDelete"></a>

    delete /restapi/v1/chatrooms/{roomName}/members/group/{groupname}



(<span class="nickname">restapiV1ChatroomsRoomNameMembersGroupGroupnameDelete)

### Path parameters



groupname (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatroomsRoomNameMembersGroupGroupnamePost"></a>

<a name="restapiV1ChatroomsRoomNameMembersGroupGroupnamePost"></a>

    post /restapi/v1/chatrooms/{roomName}/members/group/{groupname}



(<span class="nickname">restapiV1ChatroomsRoomNameMembersGroupGroupnamePost)

### Path parameters



groupname (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1ChatroomsRoomNameMembersJidDelete"></a>

<a name="restapiV1ChatroomsRoomNameMembersJidDelete"></a>

    delete /restapi/v1/chatrooms/{roomName}/members/{jid}



(<span class="nickname">restapiV1ChatroomsRoomNameMembersJidDelete)

### Path parameters



jid (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatroomsRoomNameMembersJidPost"></a>

<a name="restapiV1ChatroomsRoomNameMembersJidPost"></a>

    post /restapi/v1/chatrooms/{roomName}/members/{jid}



(<span class="nickname">restapiV1ChatroomsRoomNameMembersJidPost)

### Path parameters



jid (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1ChatroomsRoomNameOccupantsGet"></a>

<a name="restapiV1ChatroomsRoomNameOccupantsGet"></a>

    get /restapi/v1/chatrooms/{roomName}/occupants



(<span class="nickname">restapiV1ChatroomsRoomNameOccupantsGet)

### Path parameters



roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Return type

[OccupantEntities](#OccupantEntities)

### Example data

Content-Type: application/json

    {
      "occupants" : [ {
        "role" : "aeiou",
        "jid" : "aeiou",
        "affiliation" : "aeiou"
      } ]
    }

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [OccupantEntities](#OccupantEntities)

* * *

<a name="restapiV1ChatroomsRoomNameOutcastsGroupGroupnameDelete"></a>

<a name="restapiV1ChatroomsRoomNameOutcastsGroupGroupnameDelete"></a>

    delete /restapi/v1/chatrooms/{roomName}/outcasts/group/{groupname}



(<span class="nickname">restapiV1ChatroomsRoomNameOutcastsGroupGroupnameDelete)

### Path parameters



groupname (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatroomsRoomNameOutcastsGroupGroupnamePost"></a>

<a name="restapiV1ChatroomsRoomNameOutcastsGroupGroupnamePost"></a>

    post /restapi/v1/chatrooms/{roomName}/outcasts/group/{groupname}



(<span class="nickname">restapiV1ChatroomsRoomNameOutcastsGroupGroupnamePost)

### Path parameters



groupname (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1ChatroomsRoomNameOutcastsJidDelete"></a>

<a name="restapiV1ChatroomsRoomNameOutcastsJidDelete"></a>

    delete /restapi/v1/chatrooms/{roomName}/outcasts/{jid}



(<span class="nickname">restapiV1ChatroomsRoomNameOutcastsJidDelete)

### Path parameters



jid (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatroomsRoomNameOutcastsJidPost"></a>

<a name="restapiV1ChatroomsRoomNameOutcastsJidPost"></a>

    post /restapi/v1/chatrooms/{roomName}/outcasts/{jid}



(<span class="nickname">restapiV1ChatroomsRoomNameOutcastsJidPost)

### Path parameters



jid (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1ChatroomsRoomNameOwnersGroupGroupnameDelete"></a>

<a name="restapiV1ChatroomsRoomNameOwnersGroupGroupnameDelete"></a>

    delete /restapi/v1/chatrooms/{roomName}/owners/group/{groupname}



(<span class="nickname">restapiV1ChatroomsRoomNameOwnersGroupGroupnameDelete)

### Path parameters



groupname (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatroomsRoomNameOwnersGroupGroupnamePost"></a>

<a name="restapiV1ChatroomsRoomNameOwnersGroupGroupnamePost"></a>

    post /restapi/v1/chatrooms/{roomName}/owners/group/{groupname}



(<span class="nickname">restapiV1ChatroomsRoomNameOwnersGroupGroupnamePost)

### Path parameters



groupname (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1ChatroomsRoomNameOwnersJidDelete"></a>

<a name="restapiV1ChatroomsRoomNameOwnersJidDelete"></a>

    delete /restapi/v1/chatrooms/{roomName}/owners/{jid}



(<span class="nickname">restapiV1ChatroomsRoomNameOwnersJidDelete)

### Path parameters



jid (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatroomsRoomNameOwnersJidPost"></a>

<a name="restapiV1ChatroomsRoomNameOwnersJidPost"></a>

    post /restapi/v1/chatrooms/{roomName}/owners/{jid}



(<span class="nickname">restapiV1ChatroomsRoomNameOwnersJidPost)

### Path parameters



jid (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1ChatroomsRoomNameParticipantsGet"></a>

<a name="restapiV1ChatroomsRoomNameParticipantsGet"></a>

    get /restapi/v1/chatrooms/{roomName}/participants



(<span class="nickname">restapiV1ChatroomsRoomNameParticipantsGet)

### Path parameters



roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Return type

[ParticipantEntities](#ParticipantEntities)

### Example data

Content-Type: application/json

    {
      "participants" : [ {
        "role" : "aeiou",
        "jid" : "aeiou",
        "affiliation" : "aeiou"
      } ]
    }

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [ParticipantEntities](#ParticipantEntities)

* * *

<a name="restapiV1ChatroomsRoomNamePut"></a>

<a name="restapiV1ChatroomsRoomNamePut"></a>

    put /restapi/v1/chatrooms/{roomName}



(<span class="nickname">restapiV1ChatroomsRoomNamePut)

### Path parameters



roomName (required)

<span class="param-type">Path Parameter —



### Request body



body [MUCRoomEntity](#MUCRoomEntity) (required)

<span class="param-type">Body Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1GroupsGet"></a>

<a name="restapiV1GroupsGet"></a>

    get /restapi/v1/groups



(<span class="nickname">restapiV1GroupsGet)

### Return type

[GroupEntities](#GroupEntities)

### Example data

Content-Type: application/json

    {
      "groups" : [ {
        "members" : [ "aeiou" ],
        "name" : "aeiou",
        "description" : "aeiou",
        "admins" : [ "aeiou" ]
      } ]
    }

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [GroupEntities](#GroupEntities)

* * *

<a name="restapiV1GroupsGroupNameDelete"></a>

<a name="restapiV1GroupsGroupNameDelete"></a>

    delete /restapi/v1/groups/{groupName}



(<span class="nickname">restapiV1GroupsGroupNameDelete)

### Path parameters



groupName (required)

<span class="param-type">Path Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1GroupsGroupNameGet"></a>

<a name="restapiV1GroupsGroupNameGet"></a>

    get /restapi/v1/groups/{groupName}



(<span class="nickname">restapiV1GroupsGroupNameGet)

### Path parameters



groupName (required)

<span class="param-type">Path Parameter —



### Return type

[GroupEntity](#GroupEntity)

### Example data

Content-Type: application/json

    {
      "members" : [ "aeiou" ],
      "name" : "aeiou",
      "description" : "aeiou",
      "admins" : [ "aeiou" ]
    }

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [GroupEntity](#GroupEntity)

* * *

<a name="restapiV1GroupsGroupNamePut"></a>

<a name="restapiV1GroupsGroupNamePut"></a>

    put /restapi/v1/groups/{groupName}



(<span class="nickname">restapiV1GroupsGroupNamePut)

### Path parameters



groupName (required)

<span class="param-type">Path Parameter —



### Request body



body [GroupEntity](#GroupEntity) (required)

<span class="param-type">Body Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1GroupsPost"></a>

<a name="restapiV1GroupsPost"></a>

    post /restapi/v1/groups



(<span class="nickname">restapiV1GroupsPost)

### Request body



body [GroupEntity](#GroupEntity) (required)

<span class="param-type">Body Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1LockoutsUsernameDelete"></a>

<a name="restapiV1LockoutsUsernameDelete"></a>

    delete /restapi/v1/lockouts/{username}



(<span class="nickname">restapiV1LockoutsUsernameDelete)

### Path parameters



username (required)

<span class="param-type">Path Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1LockoutsUsernamePost"></a>

<a name="restapiV1LockoutsUsernamePost"></a>

    post /restapi/v1/lockouts/{username}



(<span class="nickname">restapiV1LockoutsUsernamePost)

### Path parameters



username (required)

<span class="param-type">Path Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1MessagesUsersPost"></a>

<a name="restapiV1MessagesUsersPost"></a>

    post /restapi/v1/messages/users



(<span class="nickname">restapiV1MessagesUsersPost)

### Request body



body [MessageEntity](#MessageEntity) (required)

<span class="param-type">Body Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1SessionsGet"></a>

<a name="restapiV1SessionsGet"></a>

    get /restapi/v1/sessions



(<span class="nickname">restapiV1SessionsGet)

### Return type

[SessionEntities](#SessionEntities)

### Example data

Content-Type: application/json

    {
      "sessions" : [ {
        "hostName" : "aeiou",
        "sessionStatus" : "aeiou",
        "lastActionDate" : "{}",
        "sessionId" : "aeiou",
        "creationDate" : "{}",
        "priority" : 123,
        "secure" : true,
        "node" : "aeiou",
        "ressource" : "aeiou",
        "presenceMessage" : "aeiou",
        "hostAddress" : "aeiou",
        "presenceStatus" : "aeiou",
        "username" : "aeiou"
      } ]
    }

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [SessionEntities](#SessionEntities)

* * *

<a name="restapiV1SessionsUsernameDelete"></a>

<a name="restapiV1SessionsUsernameDelete"></a>

    delete /restapi/v1/sessions/{username}



(<span class="nickname">restapiV1SessionsUsernameDelete)

### Path parameters



username (required)

<span class="param-type">Path Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1SessionsUsernameGet"></a>

<a name="restapiV1SessionsUsernameGet"></a>

    get /restapi/v1/sessions/{username}



(<span class="nickname">restapiV1SessionsUsernameGet)

### Path parameters



username (required)

<span class="param-type">Path Parameter —



### Return type

[SessionEntities](#SessionEntities)

### Example data

Content-Type: application/json

    {
      "sessions" : [ {
        "hostName" : "aeiou",
        "sessionStatus" : "aeiou",
        "lastActionDate" : "{}",
        "sessionId" : "aeiou",
        "creationDate" : "{}",
        "priority" : 123,
        "secure" : true,
        "node" : "aeiou",
        "ressource" : "aeiou",
        "presenceMessage" : "aeiou",
        "hostAddress" : "aeiou",
        "presenceStatus" : "aeiou",
        "username" : "aeiou"
      } ]
    }

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [SessionEntities](#SessionEntities)

* * *

<a name="restapiV1SipaccountsCloseUsernamePost"></a>

<a name="restapiV1SipaccountsCloseUsernamePost"></a>

    post /restapi/v1/sipaccounts/close/{username}



(<span class="nickname">restapiV1SipaccountsCloseUsernamePost)

### Path parameters



username (required)

<span class="param-type">Path Parameter —



### Responses

#### 200

OK[](#)

#### 400

Bad Request[](#)

* * *

<a name="restapiV1SipaccountsExtensionExtensionGet"></a>

<a name="restapiV1SipaccountsExtensionExtensionGet"></a>

    get /restapi/v1/sipaccounts/extension/{extension}



(<span class="nickname">restapiV1SipaccountsExtensionExtensionGet)

### Path parameters



extension (required)

<span class="param-type">Path Parameter —



### Return type

[SipAccount](#SipAccount)

### Example data

Content-Type: application/json

    {
      "sipUsername" : "aeiou",
      "server" : "aeiou",
      "stunServer" : "aeiou",
      "voiceMailNumber" : "aeiou",
      "displayName" : "aeiou",
      "useStun" : true,
      "enabled" : true,
      "stunPort" : "aeiou",
      "cachedSize" : 123,
      "password" : "aeiou",
      "authUsername" : "aeiou",
      "promptCredentials" : true,
      "outboundproxy" : "aeiou",
      "status" : "aeiou",
      "username" : "aeiou"
    }

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [SipAccount](#SipAccount)

* * *

<a name="restapiV1SipaccountsGet"></a>

<a name="restapiV1SipaccountsGet"></a>

    get /restapi/v1/sipaccounts



(<span class="nickname">restapiV1SipaccountsGet)

### Query parameters



count (optional)

<span class="param-type">Query Parameter —

start (optional)

<span class="param-type">Query Parameter —



### Return type

[SipAccounts](#SipAccounts)

### Example data

Content-Type: application/json

    {
      "accounts" : [ {
        "sipUsername" : "aeiou",
        "server" : "aeiou",
        "stunServer" : "aeiou",
        "voiceMailNumber" : "aeiou",
        "displayName" : "aeiou",
        "useStun" : true,
        "enabled" : true,
        "stunPort" : "aeiou",
        "cachedSize" : 123,
        "password" : "aeiou",
        "authUsername" : "aeiou",
        "promptCredentials" : true,
        "outboundproxy" : "aeiou",
        "status" : "aeiou",
        "username" : "aeiou"
      } ]
    }

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [SipAccounts](#SipAccounts)

* * *

<a name="restapiV1SipaccountsOpenUsernamePost"></a>

<a name="restapiV1SipaccountsOpenUsernamePost"></a>

    post /restapi/v1/sipaccounts/open/{username}



(<span class="nickname">restapiV1SipaccountsOpenUsernamePost)

### Path parameters



username (required)

<span class="param-type">Path Parameter —



### Responses

#### 200

OK[](#)

#### 400

Bad Request[](#)

* * *

<a name="restapiV1SipaccountsPost"></a>

<a name="restapiV1SipaccountsPost"></a>

    post /restapi/v1/sipaccounts



(<span class="nickname">restapiV1SipaccountsPost)

### Request body



body [SipAccount](#SipAccount) (required)

<span class="param-type">Body Parameter —



### Responses

#### 200

OK[](#)

#### 201

Created[](#)

* * *

<a name="restapiV1SipaccountsUsernameDelete"></a>

<a name="restapiV1SipaccountsUsernameDelete"></a>

    delete /restapi/v1/sipaccounts/{username}



(<span class="nickname">restapiV1SipaccountsUsernameDelete)

### Path parameters



username (required)

<span class="param-type">Path Parameter —



### Responses

#### 200

OK[](#)

#### 400

Bad Request[](#)

* * *

<a name="restapiV1SipaccountsUsernameUsernameGet"></a>

<a name="restapiV1SipaccountsUsernameUsernameGet"></a>

    get /restapi/v1/sipaccounts/username/{username}



(<span class="nickname">restapiV1SipaccountsUsernameUsernameGet)

### Path parameters



username (required)

<span class="param-type">Path Parameter —



### Return type

[SipAccount](#SipAccount)

### Example data

Content-Type: application/json

    {
      "sipUsername" : "aeiou",
      "server" : "aeiou",
      "stunServer" : "aeiou",
      "voiceMailNumber" : "aeiou",
      "displayName" : "aeiou",
      "useStun" : true,
      "enabled" : true,
      "stunPort" : "aeiou",
      "cachedSize" : 123,
      "password" : "aeiou",
      "authUsername" : "aeiou",
      "promptCredentials" : true,
      "outboundproxy" : "aeiou",
      "status" : "aeiou",
      "username" : "aeiou"
    }

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [SipAccount](#SipAccount)

* * *

<a name="restapiV1SystemPropertiesGet"></a>

<a name="restapiV1SystemPropertiesGet"></a>

    get /restapi/v1/system/properties



(<span class="nickname">restapiV1SystemPropertiesGet)

### Return type

[SystemProperties](#SystemProperties)

### Example data

Content-Type: application/json

    {
      "properties" : [ {
        "value" : "aeiou",
        "key" : "aeiou"
      } ]
    }

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [SystemProperties](#SystemProperties)

* * *

<a name="restapiV1SystemPropertiesPost"></a>

<a name="restapiV1SystemPropertiesPost"></a>

    post /restapi/v1/system/properties



(<span class="nickname">restapiV1SystemPropertiesPost)

### Request body



body [SystemProperty](#SystemProperty) (required)

<span class="param-type">Body Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1SystemPropertiesPropertyKeyDelete"></a>

<a name="restapiV1SystemPropertiesPropertyKeyDelete"></a>

    delete /restapi/v1/system/properties/{propertyKey}



(<span class="nickname">restapiV1SystemPropertiesPropertyKeyDelete)

### Path parameters



propertyKey (required)

<span class="param-type">Path Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1SystemPropertiesPropertyKeyGet"></a>

<a name="restapiV1SystemPropertiesPropertyKeyGet"></a>

    get /restapi/v1/system/properties/{propertyKey}



(<span class="nickname">restapiV1SystemPropertiesPropertyKeyGet)

### Path parameters



propertyKey (required)

<span class="param-type">Path Parameter —



### Return type

[SystemProperty](#SystemProperty)

### Example data

Content-Type: application/json

    {
      "value" : "aeiou",
      "key" : "aeiou"
    }

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [SystemProperty](#SystemProperty)

* * *

<a name="restapiV1SystemPropertiesPropertyKeyPut"></a>

<a name="restapiV1SystemPropertiesPropertyKeyPut"></a>

    put /restapi/v1/system/properties/{propertyKey}



(<span class="nickname">restapiV1SystemPropertiesPropertyKeyPut)

### Path parameters



propertyKey (required)

<span class="param-type">Path Parameter —



### Request body



body [SystemProperty](#SystemProperty) (required)

<span class="param-type">Body Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1SystemStatisticsSessionsGet"></a>

<a name="restapiV1SystemStatisticsSessionsGet"></a>

    get /restapi/v1/system/statistics/sessions



(<span class="nickname">restapiV1SystemStatisticsSessionsGet)

### Return type

[SessionsCount](#SessionsCount)

### Example data

Content-Type: application/json

    {
      "localSessions" : 123,
      "clusterSessions" : 123
    }

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [SessionsCount](#SessionsCount)

* * *

<a name="restapiV1UsersGet"></a>

<a name="restapiV1UsersGet"></a>

    get /restapi/v1/users



(<span class="nickname">restapiV1UsersGet)

### Query parameters



propertyKey (required)

<span class="param-type">Query Parameter —

propertyValue (required)

<span class="param-type">Query Parameter —

search (required)

<span class="param-type">Query Parameter —



### Return type

[UserEntities](#UserEntities)

### Example data

Content-Type: application/json

    {
      "users" : [ {
        "password" : "aeiou",
        "name" : "aeiou",
        "show" : "aeiou",
        "email" : "aeiou",
        "properties" : [ {
          "value" : "aeiou",
          "key" : "aeiou"
        } ],
        "status" : "aeiou",
        "username" : "aeiou"
      } ]
    }

### Example data

Content-Type: application/xml

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [UserEntities](#UserEntities)

* * *

<a name="restapiV1UsersPost"></a>

<a name="restapiV1UsersPost"></a>

    post /restapi/v1/users



(<span class="nickname">restapiV1UsersPost)

### Request body



body [UserEntity](#UserEntity) (required)

<span class="param-type">Body Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1UsersUsernameDelete"></a>

<a name="restapiV1UsersUsernameDelete"></a>

    delete /restapi/v1/users/{username}



(<span class="nickname">restapiV1UsersUsernameDelete)

### Path parameters



username (required)

<span class="param-type">Path Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1UsersUsernameGet"></a>

<a name="restapiV1UsersUsernameGet"></a>

    get /restapi/v1/users/{username}



(<span class="nickname">restapiV1UsersUsernameGet)

### Path parameters



username (required)

<span class="param-type">Path Parameter —



### Return type

[UserEntity](#UserEntity)

### Example data

Content-Type: application/json

    {
      "password" : "aeiou",
      "name" : "aeiou",
      "show" : "aeiou",
      "email" : "aeiou",
      "properties" : [ {
        "value" : "aeiou",
        "key" : "aeiou"
      } ],
      "status" : "aeiou",
      "username" : "aeiou"
    }

### Example data

Content-Type: application/xml

      string
      string
      string
      string
      string
      string

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [UserEntity](#UserEntity)

* * *

<a name="restapiV1UsersUsernameGroupsDelete"></a>

<a name="restapiV1UsersUsernameGroupsDelete"></a>

    delete /restapi/v1/users/{username}/groups



(<span class="nickname">restapiV1UsersUsernameGroupsDelete)

### Path parameters



username (required)

<span class="param-type">Path Parameter —



### Request body



body [UserGroupsEntity](#UserGroupsEntity) (required)

<span class="param-type">Body Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1UsersUsernameGroupsGet"></a>

<a name="restapiV1UsersUsernameGroupsGet"></a>

    get /restapi/v1/users/{username}/groups



(<span class="nickname">restapiV1UsersUsernameGroupsGet)

### Path parameters



username (required)

<span class="param-type">Path Parameter —



### Return type

[UserGroupsEntity](#UserGroupsEntity)

### Example data

Content-Type: application/json

    {
      "groupNames" : [ "aeiou" ]
    }

### Example data

Content-Type: application/xml

      string

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [UserGroupsEntity](#UserGroupsEntity)

* * *

<a name="restapiV1UsersUsernameGroupsGroupNameDelete"></a>

<a name="restapiV1UsersUsernameGroupsGroupNameDelete"></a>

    delete /restapi/v1/users/{username}/groups/{groupName}



(<span class="nickname">restapiV1UsersUsernameGroupsGroupNameDelete)

### Path parameters



groupName (required)

<span class="param-type">Path Parameter —

username (required)

<span class="param-type">Path Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1UsersUsernameGroupsGroupNamePost"></a>

<a name="restapiV1UsersUsernameGroupsGroupNamePost"></a>

    post /restapi/v1/users/{username}/groups/{groupName}



(<span class="nickname">restapiV1UsersUsernameGroupsGroupNamePost)

### Path parameters



groupName (required)

<span class="param-type">Path Parameter —

username (required)

<span class="param-type">Path Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1UsersUsernameGroupsPost"></a>

<a name="restapiV1UsersUsernameGroupsPost"></a>

    post /restapi/v1/users/{username}/groups



(<span class="nickname">restapiV1UsersUsernameGroupsPost)

### Path parameters



username (required)

<span class="param-type">Path Parameter —



### Request body



body [UserGroupsEntity](#UserGroupsEntity) (required)

<span class="param-type">Body Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1UsersUsernamePut"></a>

<a name="restapiV1UsersUsernamePut"></a>

    put /restapi/v1/users/{username}



(<span class="nickname">restapiV1UsersUsernamePut)

### Path parameters



username (required)

<span class="param-type">Path Parameter —



### Request body



body [UserEntity](#UserEntity) (required)

<span class="param-type">Body Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1UsersUsernameRosterGet"></a>

<a name="restapiV1UsersUsernameRosterGet"></a>

    get /restapi/v1/users/{username}/roster



(<span class="nickname">restapiV1UsersUsernameRosterGet)

### Path parameters



username (required)

<span class="param-type">Path Parameter —



### Return type

[RosterEntities](#RosterEntities)

### Example data

Content-Type: application/json

    {
      "roster" : [ {
        "jid" : "aeiou",
        "subscriptionType" : 123,
        "nickname" : "aeiou",
        "show" : "aeiou",
        "groups" : [ "aeiou" ],
        "status" : "aeiou"
      } ]
    }

### Example data

Content-Type: application/xml

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [RosterEntities](#RosterEntities)

* * *

<a name="restapiV1UsersUsernameRosterPost"></a>

<a name="restapiV1UsersUsernameRosterPost"></a>

    post /restapi/v1/users/{username}/roster



(<span class="nickname">restapiV1UsersUsernameRosterPost)

### Path parameters



username (required)

<span class="param-type">Path Parameter —



### Request body



body [RosterItemEntity](#RosterItemEntity) (required)

<span class="param-type">Body Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1UsersUsernameRosterRosterJidDelete"></a>

<a name="restapiV1UsersUsernameRosterRosterJidDelete"></a>

    delete /restapi/v1/users/{username}/roster/{rosterJid}



(<span class="nickname">restapiV1UsersUsernameRosterRosterJidDelete)

### Path parameters



rosterJid (required)

<span class="param-type">Path Parameter —

username (required)

<span class="param-type">Path Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1UsersUsernameRosterRosterJidPut"></a>

<a name="restapiV1UsersUsernameRosterRosterJidPut"></a>

    put /restapi/v1/users/{username}/roster/{rosterJid}



(<span class="nickname">restapiV1UsersUsernameRosterRosterJidPut)

### Path parameters



rosterJid (required)

<span class="param-type">Path Parameter —

username (required)

<span class="param-type">Path Parameter —



### Request body



body [RosterItemEntity](#RosterItemEntity) (required)

<span class="param-type">Body Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1UserserviceGet"></a>

<a name="restapiV1UserserviceGet"></a>

    get /restapi/v1/userservice



(<span class="nickname">restapiV1UserserviceGet)

### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1UserservicePost"></a>

<a name="restapiV1UserservicePost"></a>

    post /restapi/v1/userservice



(<span class="nickname">restapiV1UserservicePost)

### Responses

#### 204

No Content[](#)

* * *

# <a name="Chat">Chat</a>

<a name="restapiV1ChatContactsGet"></a>

<a name="restapiV1ChatContactsGet"></a>

    get /restapi/v1/chat/contacts



Retrieve roster contacts (<span class="nickname">restapiV1ChatContactsGet)

### Return type

[RosterEntities](#RosterEntities)

### Example data

Content-Type: application/json

    {
      "roster" : [ {
        "jid" : "aeiou",
        "subscriptionType" : 123,
        "nickname" : "aeiou",
        "show" : "aeiou",
        "groups" : [ "aeiou" ],
        "status" : "aeiou"
      } ]
    }

### Example data

Content-Type: application/xml

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [RosterEntities](#RosterEntities)

* * *

<a name="restapiV1ChatContactsPost"></a>

<a name="restapiV1ChatContactsPost"></a>

    post /restapi/v1/chat/contacts



Add a new roster contact (<span class="nickname">restapiV1ChatContactsPost)

### Request body



body [RosterItemEntity](#RosterItemEntity) (required)

<span class="param-type">Body Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1ChatContactsRosterJidDelete"></a>

<a name="restapiV1ChatContactsRosterJidDelete"></a>

    delete /restapi/v1/chat/contacts/{rosterJid}



Remove contact from roster (<span class="nickname">restapiV1ChatContactsRosterJidDelete)

### Path parameters



rosterJid (required)

<span class="param-type">Path Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1ChatContactsRosterJidPut"></a>

<a name="restapiV1ChatContactsRosterJidPut"></a>

    put /restapi/v1/chat/contacts/{rosterJid}



Update existing roster contact (<span class="nickname">restapiV1ChatContactsRosterJidPut)

### Path parameters



rosterJid (required)

<span class="param-type">Path Parameter —



### Request body



body [RosterItemEntity](#RosterItemEntity) (required)

<span class="param-type">Body Parameter —



### Responses

#### 201

Created[](#)

* * *

<a name="restapiV1ChatMessagesGet"></a>

<a name="restapiV1ChatMessagesGet"></a>

    get /restapi/v1/chat/messages



Retrieve old archived mesages (<span class="nickname">restapiV1ChatMessagesGet)

This operation requires the monitoring plugin to work. It performs a database seaach using the supplied parameters or list of keywords

### Query parameters



end (required)

<span class="param-type">Query Parameter —

keywords (required)

<span class="param-type">Query Parameter —

room (required)

<span class="param-type">Query Parameter —

service (required)

<span class="param-type">Query Parameter —

start (required)

<span class="param-type">Query Parameter —

to (required)

<span class="param-type">Query Parameter —



### Return type

[Conversations](#Conversations)

### Example data

Content-Type: application/json

    {
      "conversations" : [ {
        "participantList" : [ "aeiou" ],
        "external" : true,
        "participations" : [ {
          "left" : "{}",
          "joined" : "{}",
          "nickname" : "aeiou"
        } ],
        "messageCount" : 123,
        "conversationID" : 123,
        "conversationParticipants" : [ "aeiou" ],
        "messages" : [ {
          "sentDate" : "{}",
          "conversationID" : 123,
          "stanza" : "aeiou",
          "fromJID" : {
            "node" : "aeiou",
            "resource" : "aeiou",
            "domain" : "aeiou"
          },
          "from" : "aeiou",
          "to" : "aeiou",
          "body" : "aeiou",
          "roomEvent" : true,
          "toJID" : ""
        } ],
        "lastActivity" : "{}",
        "room" : "",
        "startDate" : "{}",
        "chatRoom" : "aeiou",
        "participants" : [ "" ]
      } ]
    }

### Example data

Content-Type: application/xml

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [Conversations](#Conversations)

* * *

<a name="restapiV1ChatMessagesToPost"></a>

<a name="restapiV1ChatMessagesToPost"></a>

    post /restapi/v1/chat/messages/{to}



Post a chat or groupchat message (<span class="nickname">restapiV1ChatMessagesToPost)

### Path parameters



to (required)

<span class="param-type">Path Parameter —



### Request body



body [string](#string) (required)

<span class="param-type">Body Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatPresencePost"></a>

<a name="restapiV1ChatPresencePost"></a>

    post /restapi/v1/chat/presence



Broadcast own presence to others (<span class="nickname">restapiV1ChatPresencePost)

### Query parameters



show (required)

<span class="param-type">Query Parameter —

status (required)

<span class="param-type">Query Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatRoomsGet"></a>

<a name="restapiV1ChatRoomsGet"></a>

    get /restapi/v1/chat/rooms



Retrieve a list of groupchat/muc rooms (<span class="nickname">restapiV1ChatRoomsGet)

### Query parameters



expandGroups (optional)

<span class="param-type">Query Parameter —

search (required)

<span class="param-type">Query Parameter —

servicename (optional)

<span class="param-type">Query Parameter —

type (optional)

<span class="param-type">Query Parameter —



### Return type

[MUCRoomEntities](#MUCRoomEntities)

### Example data

Content-Type: application/json

    {
      "mucRooms" : [ {
        "registrationEnabled" : true,
        "maxUsers" : 123,
        "moderated" : true,
        "subject" : "aeiou",
        "description" : "aeiou",
        "owners" : [ "aeiou" ],
        "password" : "aeiou",
        "outcastGroups" : [ "aeiou" ],
        "ownerGroups" : [ "aeiou" ],
        "logEnabled" : true,
        "members" : [ "aeiou" ],
        "canAnyoneDiscoverJID" : true,
        "canOccupantsChangeSubject" : true,
        "canChangeNickname" : true,
        "memberGroups" : [ "aeiou" ],
        "persistent" : true,
        "adminGroups" : [ "aeiou" ],
        "publicRoom" : true,
        "outcasts" : [ "aeiou" ],
        "broadcastPresenceRoles" : [ "aeiou" ],
        "creationDate" : "{}",
        "membersOnly" : true,
        "canOccupantsInvite" : true,
        "roomName" : "aeiou",
        "loginRestrictedToNickname" : true,
        "modificationDate" : "{}",
        "naturalName" : "aeiou",
        "admins" : [ "aeiou" ]
      } ]
    }

### Example data

Content-Type: application/xml

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [MUCRoomEntities](#MUCRoomEntities)

* * *

<a name="restapiV1ChatRoomsRoomNameDelete"></a>

<a name="restapiV1ChatRoomsRoomNameDelete"></a>

    delete /restapi/v1/chat/rooms/{roomName}



Leave a groupchat/muc room (<span class="nickname">restapiV1ChatRoomsRoomNameDelete)

### Path parameters



roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



service (optional)

<span class="param-type">Query Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatRoomsRoomNameGet"></a>

<a name="restapiV1ChatRoomsRoomNameGet"></a>

    get /restapi/v1/chat/rooms/{roomName}



Retrieve a specific groupchat/muc room (<span class="nickname">restapiV1ChatRoomsRoomNameGet)

### Path parameters



roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



expandGroups (optional)

<span class="param-type">Query Parameter —

servicename (optional)

<span class="param-type">Query Parameter —



### Return type

[MUCRoomEntity](#MUCRoomEntity)

### Example data

Content-Type: application/json

    {
      "registrationEnabled" : true,
      "maxUsers" : 123,
      "moderated" : true,
      "subject" : "aeiou",
      "description" : "aeiou",
      "owners" : [ "aeiou" ],
      "password" : "aeiou",
      "outcastGroups" : [ "aeiou" ],
      "ownerGroups" : [ "aeiou" ],
      "logEnabled" : true,
      "members" : [ "aeiou" ],
      "canAnyoneDiscoverJID" : true,
      "canOccupantsChangeSubject" : true,
      "canChangeNickname" : true,
      "memberGroups" : [ "aeiou" ],
      "persistent" : true,
      "adminGroups" : [ "aeiou" ],
      "publicRoom" : true,
      "outcasts" : [ "aeiou" ],
      "broadcastPresenceRoles" : [ "aeiou" ],
      "creationDate" : "{}",
      "membersOnly" : true,
      "canOccupantsInvite" : true,
      "roomName" : "aeiou",
      "loginRestrictedToNickname" : true,
      "modificationDate" : "{}",
      "naturalName" : "aeiou",
      "admins" : [ "aeiou" ]
    }

### Example data

Content-Type: application/xml

      string
      string
      string
      true
      true
      true
      true
      not implemented io.swagger.models.properties.ObjectProperty@5e032f61
      string
      true
      true
      not implemented io.swagger.models.properties.BaseIntegerProperty@8cb7453e
      string
      string
      true
      true
      not implemented io.swagger.models.properties.ObjectProperty@5e032f61
      string
      string
      string
      string
      string
      string
      true
      true
      true
      string
      string

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [MUCRoomEntity](#MUCRoomEntity)

* * *

<a name="restapiV1ChatRoomsRoomNameInvitedJidPost"></a>

<a name="restapiV1ChatRoomsRoomNameInvitedJidPost"></a>

    post /restapi/v1/chat/rooms/{roomName}/{invitedJid}



Invite someone else to a groupchat/muc room (<span class="nickname">restapiV1ChatRoomsRoomNameInvitedJidPost)

### Path parameters



invitedJid (required)

<span class="param-type">Path Parameter —

roomName (required)

<span class="param-type">Path Parameter —



### Request body



body [string](#string) (required)

<span class="param-type">Body Parameter —



### Query parameters



service (optional)

<span class="param-type">Query Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatRoomsRoomNameOccupantsGet"></a>

<a name="restapiV1ChatRoomsRoomNameOccupantsGet"></a>

    get /restapi/v1/chat/rooms/{roomName}/occupants



Retrieve a list of groupchat/muc room occupants (<span class="nickname">restapiV1ChatRoomsRoomNameOccupantsGet)

### Path parameters



roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Return type

[OccupantEntities](#OccupantEntities)

### Example data

Content-Type: application/json

    {
      "occupants" : [ {
        "role" : "aeiou",
        "jid" : "aeiou",
        "affiliation" : "aeiou"
      } ]
    }

### Example data

Content-Type: application/xml

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [OccupantEntities](#OccupantEntities)

* * *

<a name="restapiV1ChatRoomsRoomNameParticipantsGet"></a>

<a name="restapiV1ChatRoomsRoomNameParticipantsGet"></a>

    get /restapi/v1/chat/rooms/{roomName}/participants



Retrieve a list of groupchat/muc room participants (<span class="nickname">restapiV1ChatRoomsRoomNameParticipantsGet)

### Path parameters



roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



servicename (optional)

<span class="param-type">Query Parameter —



### Return type

[ParticipantEntities](#ParticipantEntities)

### Example data

Content-Type: application/json

    {
      "participants" : [ {
        "role" : "aeiou",
        "jid" : "aeiou",
        "affiliation" : "aeiou"
      } ]
    }

### Example data

Content-Type: application/xml

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [ParticipantEntities](#ParticipantEntities)

* * *

<a name="restapiV1ChatRoomsRoomNamePost"></a>

<a name="restapiV1ChatRoomsRoomNamePost"></a>

    post /restapi/v1/chat/rooms/{roomName}



Post a message to a groupchat/muc room (<span class="nickname">restapiV1ChatRoomsRoomNamePost)

### Path parameters



roomName (required)

<span class="param-type">Path Parameter —



### Request body



body [string](#string) (required)

<span class="param-type">Body Parameter —



### Query parameters



service (optional)

<span class="param-type">Query Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatRoomsRoomNamePut"></a>

<a name="restapiV1ChatRoomsRoomNamePut"></a>

    put /restapi/v1/chat/rooms/{roomName}



Join a groupchat/muc room (<span class="nickname">restapiV1ChatRoomsRoomNamePut)

### Path parameters



roomName (required)

<span class="param-type">Path Parameter —



### Query parameters



service (optional)

<span class="param-type">Query Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatUsersGet"></a>

<a name="restapiV1ChatUsersGet"></a>

    get /restapi/v1/chat/users



Search the user directory (<span class="nickname">restapiV1ChatUsersGet)

### Query parameters



search (required)

<span class="param-type">Query Parameter —



### Return type

[UserEntities](#UserEntities)

### Example data

Content-Type: application/json

    {
      "users" : [ {
        "password" : "aeiou",
        "name" : "aeiou",
        "show" : "aeiou",
        "email" : "aeiou",
        "properties" : [ {
          "value" : "aeiou",
          "key" : "aeiou"
        } ],
        "status" : "aeiou",
        "username" : "aeiou"
      } ]
    }

### Example data

Content-Type: application/xml

### Produces

This API call produces the following media types according to the <span class="header">Accept request header; the media type will be conveyed by the <span class="heaader">Content-Type response header.

*   `application/json`
*   `application/xml`

### Responses

#### 200

OK [UserEntities](#UserEntities)

* * *

<a name="restapiV1ChatUsersPropertyNameDelete"></a>

<a name="restapiV1ChatUsersPropertyNameDelete"></a>

    delete /restapi/v1/chat/users/{propertyName}



Remove own user profile property (<span class="nickname">restapiV1ChatUsersPropertyNameDelete)

### Path parameters



propertyName (required)

<span class="param-type">Path Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatUsersPropertyNamePost"></a>

<a name="restapiV1ChatUsersPropertyNamePost"></a>

    post /restapi/v1/chat/users/{propertyName}



Add or update own user profile property (<span class="nickname">restapiV1ChatUsersPropertyNamePost)

### Path parameters



propertyName (required)

<span class="param-type">Path Parameter —



### Request body



body [string](#string) (required)

<span class="param-type">Body Parameter —



### Responses

#### 200

OK[](#)

* * *

<a name="restapiV1ChatXmppPost"></a>

<a name="restapiV1ChatXmppPost"></a>

    post /restapi/v1/chat/xmpp



send a raw XMPP message to any destination (<span class="nickname">restapiV1ChatXmppPost)

### Request body



body [string](#string) (required)

<span class="param-type">Body Parameter —



### Responses

#### 200

OK[](#)

* * *



## <a name="__Models">Models</a>

[ Jump to [Methods](#__Methods) ]

### Table of Contents

1.  [`ArchivedMessage`](#ArchivedMessage)
2.  [`Bookmark`](#Bookmark)
3.  [`Bookmarks`](#Bookmarks)
4.  [`Conversation`](#Conversation)
5.  [`ConversationParticipation`](#ConversationParticipation)
6.  [`Conversations`](#Conversations)
7.  [`GroupEntities`](#GroupEntities)
8.  [`GroupEntity`](#GroupEntity)
9.  [`JID`](#JID)
10.  [`MUCRoomEntities`](#MUCRoomEntities)
11.  [`MUCRoomEntity`](#MUCRoomEntity)
12.  [`MessageEntity`](#MessageEntity)
13.  [`MsgArchiveEntity`](#MsgArchiveEntity)
14.  [`OccupantEntities`](#OccupantEntities)
15.  [`OccupantEntity`](#OccupantEntity)
16.  [`ParticipantEntities`](#ParticipantEntities)
17.  [`ParticipantEntity`](#ParticipantEntity)
18.  [`RosterEntities`](#RosterEntities)
19.  [`RosterItemEntity`](#RosterItemEntity)
20.  [`SessionEntities`](#SessionEntities)
21.  [`SessionEntity`](#SessionEntity)
22.  [`SessionsCount`](#SessionsCount)
23.  [`SipAccount`](#SipAccount)
24.  [`SipAccounts`](#SipAccounts)
25.  [`SystemProperties`](#SystemProperties)
26.  [`SystemProperty`](#SystemProperty)
27.  [`UserEntities`](#UserEntities)
28.  [`UserEntity`](#UserEntity)
29.  [`UserGroupsEntity`](#UserGroupsEntity)
30.  [`UserProperty`](#UserProperty)



### <a name="ArchivedMessage">ArchivedMessage -</a> 



body (optional)

<span class="param-type">[String](#string)

conversationID (optional)

<span class="param-type">[Integer](#integer)

from (optional)

<span class="param-type">[String](#string)

fromJID (optional)

<span class="param-type">[JID](#JID)

roomEvent (optional)

<span class="param-type">[Boolean](#boolean)

sentDate (optional)

<span class="param-type">[Object](#object)

stanza (optional)

<span class="param-type">[String](#string)

to (optional)

<span class="param-type">[String](#string)

toJID (optional)

<span class="param-type">[JID](#JID)







### <a name="Bookmark">Bookmark -</a> 



bookmarkID (optional)

<span class="param-type">[Integer](#integer)

globalBookmark (optional)

<span class="param-type">[Boolean](#boolean)

groups (optional)

<span class="param-type">[array[String]](#string)

name (optional)

<span class="param-type">[String](#string)

properties (optional)

<span class="param-type">[array[String]](#string)

property (optional)

<span class="param-type">[String](#string)

propertyNames (optional)

<span class="param-type">[Object](#object)

type (optional)

<span class="param-type">[String](#string)

Enum:

group_chat

url

users (optional)

<span class="param-type">[array[String]](#string)

value (optional)

<span class="param-type">[String](#string)







### <a name="Bookmarks">Bookmarks -</a> 



bookmarks (optional)

<span class="param-type">[array[Bookmark]](#Bookmark)







### <a name="Conversation">Conversation -</a> 



chatRoom (optional)

<span class="param-type">[String](#string)

conversationID (optional)

<span class="param-type">[Integer](#integer)

conversationParticipants (optional)

<span class="param-type">[array[String]](#string)

external (optional)

<span class="param-type">[Boolean](#boolean)

lastActivity (optional)

<span class="param-type">[Object](#object)

messageCount (optional)

<span class="param-type">[Integer](#integer)

messages (optional)

<span class="param-type">[array[ArchivedMessage]](#ArchivedMessage)

participantList (optional)

<span class="param-type">[array[String]](#string)

participants (optional)

<span class="param-type">[array[JID]](#JID)

participations (optional)

<span class="param-type">[array[ConversationParticipation]](#ConversationParticipation)

room (optional)

<span class="param-type">[JID](#JID)

startDate (optional)

<span class="param-type">[Object](#object)







### <a name="ConversationParticipation">ConversationParticipation -</a> 



joined (optional)

<span class="param-type">[Object](#object)

left (optional)

<span class="param-type">[Object](#object)

nickname (optional)

<span class="param-type">[String](#string)







### <a name="Conversations">Conversations -</a> 



conversations (optional)

<span class="param-type">[array[Conversation]](#Conversation)







### <a name="GroupEntities">GroupEntities -</a> 



groups (optional)

<span class="param-type">[array[GroupEntity]](#GroupEntity)







### <a name="GroupEntity">GroupEntity -</a> 



admins (optional)

<span class="param-type">[array[String]](#string)

description (optional)

<span class="param-type">[String](#string)

members (optional)

<span class="param-type">[array[String]](#string)

name (optional)

<span class="param-type">[String](#string)







### <a name="JID">JID -</a> 



domain (optional)

<span class="param-type">[String](#string)

node (optional)

<span class="param-type">[String](#string)

resource (optional)

<span class="param-type">[String](#string)







### <a name="MUCRoomEntities">MUCRoomEntities -</a> 



mucRooms (optional)

<span class="param-type">[array[MUCRoomEntity]](#MUCRoomEntity)







### <a name="MUCRoomEntity">MUCRoomEntity -</a> 



adminGroups (optional)

<span class="param-type">[array[String]](#string)

admins (optional)

<span class="param-type">[array[String]](#string)

broadcastPresenceRoles (optional)

<span class="param-type">[array[String]](#string)

canAnyoneDiscoverJID (optional)

<span class="param-type">[Boolean](#boolean)

canChangeNickname (optional)

<span class="param-type">[Boolean](#boolean)

canOccupantsChangeSubject (optional)

<span class="param-type">[Boolean](#boolean)

canOccupantsInvite (optional)

<span class="param-type">[Boolean](#boolean)

creationDate (optional)

<span class="param-type">[Object](#object)

description (optional)

<span class="param-type">[String](#string)

logEnabled (optional)

<span class="param-type">[Boolean](#boolean)

loginRestrictedToNickname (optional)

<span class="param-type">[Boolean](#boolean)

maxUsers (optional)

<span class="param-type">[Integer](#integer)

memberGroups (optional)

<span class="param-type">[array[String]](#string)

members (optional)

<span class="param-type">[array[String]](#string)

membersOnly (optional)

<span class="param-type">[Boolean](#boolean)

moderated (optional)

<span class="param-type">[Boolean](#boolean)

modificationDate (optional)

<span class="param-type">[Object](#object)

naturalName (optional)

<span class="param-type">[String](#string)

outcastGroups (optional)

<span class="param-type">[array[String]](#string)

outcasts (optional)

<span class="param-type">[array[String]](#string)

ownerGroups (optional)

<span class="param-type">[array[String]](#string)

owners (optional)

<span class="param-type">[array[String]](#string)

password (optional)

<span class="param-type">[String](#string)

persistent (optional)

<span class="param-type">[Boolean](#boolean)

publicRoom (optional)

<span class="param-type">[Boolean](#boolean)

registrationEnabled (optional)

<span class="param-type">[Boolean](#boolean)

roomName (optional)

<span class="param-type">[String](#string)

subject (optional)

<span class="param-type">[String](#string)







### <a name="MessageEntity">MessageEntity -</a> 



body (optional)

<span class="param-type">[String](#string)







### <a name="MsgArchiveEntity">MsgArchiveEntity -</a> 



count (optional)

<span class="param-type">[Integer](#integer)

jid (optional)

<span class="param-type">[String](#string)







### <a name="OccupantEntities">OccupantEntities -</a> 



occupants (optional)

<span class="param-type">[array[OccupantEntity]](#OccupantEntity)







### <a name="OccupantEntity">OccupantEntity -</a> 



affiliation (optional)

<span class="param-type">[String](#string)

jid (optional)

<span class="param-type">[String](#string)

role (optional)

<span class="param-type">[String](#string)







### <a name="ParticipantEntities">ParticipantEntities -</a> 



participants (optional)

<span class="param-type">[array[ParticipantEntity]](#ParticipantEntity)







### <a name="ParticipantEntity">ParticipantEntity -</a> 



affiliation (optional)

<span class="param-type">[String](#string)

jid (optional)

<span class="param-type">[String](#string)

role (optional)

<span class="param-type">[String](#string)







### <a name="RosterEntities">RosterEntities -</a> 



roster (optional)

<span class="param-type">[array[RosterItemEntity]](#RosterItemEntity)







### <a name="RosterItemEntity">RosterItemEntity -</a> 



groups (optional)

<span class="param-type">[array[String]](#string)

jid (optional)

<span class="param-type">[String](#string)

nickname (optional)

<span class="param-type">[String](#string)

show (optional)

<span class="param-type">[String](#string)

status (optional)

<span class="param-type">[String](#string)

subscriptionType (optional)

<span class="param-type">[Integer](#integer)







### <a name="SessionEntities">SessionEntities -</a> 



sessions (optional)

<span class="param-type">[array[SessionEntity]](#SessionEntity)







### <a name="SessionEntity">SessionEntity -</a> 



creationDate (optional)

<span class="param-type">[Object](#object)

hostAddress (optional)

<span class="param-type">[String](#string)

hostName (optional)

<span class="param-type">[String](#string)

lastActionDate (optional)

<span class="param-type">[Object](#object)

node (optional)

<span class="param-type">[String](#string)

presenceMessage (optional)

<span class="param-type">[String](#string)

presenceStatus (optional)

<span class="param-type">[String](#string)

priority (optional)

<span class="param-type">[Integer](#integer)

ressource (optional)

<span class="param-type">[String](#string)

secure (optional)

<span class="param-type">[Boolean](#boolean)

sessionId (optional)

<span class="param-type">[String](#string)

sessionStatus (optional)

<span class="param-type">[String](#string)

username (optional)

<span class="param-type">[String](#string)







### <a name="SessionsCount">SessionsCount -</a> 



clusterSessions (optional)

<span class="param-type">[Integer](#integer)

localSessions (optional)

<span class="param-type">[Integer](#integer)







### <a name="SipAccount">SipAccount -</a> 



authUsername (optional)

<span class="param-type">[String](#string)

cachedSize (optional)

<span class="param-type">[Integer](#integer)

displayName (optional)

<span class="param-type">[String](#string)

enabled (optional)

<span class="param-type">[Boolean](#boolean)

outboundproxy (optional)

<span class="param-type">[String](#string)

password (optional)

<span class="param-type">[String](#string)

promptCredentials (optional)

<span class="param-type">[Boolean](#boolean)

server (optional)

<span class="param-type">[String](#string)

sipUsername (optional)

<span class="param-type">[String](#string)

status (optional)

<span class="param-type">[String](#string)

Enum:

Registered

Registering

RegistrationFailed

Unregistered

Unregistering

stunPort (optional)

<span class="param-type">[String](#string)

stunServer (optional)

<span class="param-type">[String](#string)

useStun (optional)

<span class="param-type">[Boolean](#boolean)

username (optional)

<span class="param-type">[String](#string)

voiceMailNumber (optional)

<span class="param-type">[String](#string)







### <a name="SipAccounts">SipAccounts -</a> 



accounts (optional)

<span class="param-type">[array[SipAccount]](#SipAccount)







### <a name="SystemProperties">SystemProperties -</a> 



properties (optional)

<span class="param-type">[array[SystemProperty]](#SystemProperty)







### <a name="SystemProperty">SystemProperty -</a> 



key (optional)

<span class="param-type">[String](#string)

value (optional)

<span class="param-type">[String](#string)







### <a name="UserEntities">UserEntities -</a> 



users (optional)

<span class="param-type">[array[UserEntity]](#UserEntity)







### <a name="UserEntity">UserEntity -</a> 



email (optional)

<span class="param-type">[String](#string)

name (optional)

<span class="param-type">[String](#string)

password (optional)

<span class="param-type">[String](#string)

properties (optional)

<span class="param-type">[array[UserProperty]](#UserProperty)

show (optional)

<span class="param-type">[String](#string)

status (optional)

<span class="param-type">[String](#string)

username (optional)

<span class="param-type">[String](#string)







### <a name="UserGroupsEntity">UserGroupsEntity -</a> 

groupNames (optional)

<span class="param-type">[array[String]](#string)


### <a name="UserProperty">UserProperty -</a> 

key (optional)

<span class="param-type">[String](#string)

value (optional)

<span class="param-type">[String](#string)