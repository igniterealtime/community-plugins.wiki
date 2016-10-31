The purpose of this wiki page is to document the progress of Openfire Meetings (ofmeet) 0.4.x branch. This development is to get ofmeet back in synch with the current development code from the [Jitsi Videobridge XMPP component](https://github.com/jitsi/jitsi-videobridge), the [lib-jitsi-meet JavaScript library](https://github.com/jitsi/lib-jitsi-meet) and the [Jitsi Meet web application](https://github.com/jitsi/jitsi-meet).

In porting the code and assembling everything into a single Openfire plugin, two types of changes/modifications will be made to the original code.

1. Prosody behaves different form Openfire and a PR for it may not be accepted by Jitsi team
2. Openfire Meetings specific features.

Changes for type 1 will be stamped with the initials BAO and issues or pull requests will be made on the respective Jitsi project repositories. Until the pull requests or issues are cleared, every time new code is imported, these modifications must be applied.

The following ofmeet features should work out-of-box after type 1 changes have been applied unless the Jitsi project introduce changes to their code that breaks them. **They include:**

1. Audio and video conferencing via focus user from Jitsi-Meet and [Candy web applications](https://candy-chat.github.io/candy/).
1. Openfire XMPP user authentication (http-bind and web-sockets) via authenticated Jetty web session 
1. Screen sharing via Openfire Meetings Chrome extension.

**The following Jitsi Meet features will require more work to replicate expected behaviour in Prosody or to replace the dependent external service with an equivalent Openfire feature.**

1. Use Openfire vCards for user profiles and Avatars
1. Consolidate all user references to the same Openfire user
1. Verify all expected MUC features like member-only rooms  work with ofmeet


Changes for type 2 will be in a separate module/plugin/class or whatever container needed for the isolation. Commits will be discrete blocks of code changes of either type 1 or type 2.

**List of Type 2 changes to be made**

1. Add Jicofo Focus user and component code. The Jitsi Videobridge discovery by Focus user is not working Openfire. There code was modfied to use the value specified in Config.java
1. Support for Telephone conferencing via SIP using [FreeSwitch](https://freeswitch.org/), [ofswitch plugin](https://github.com/igniterealtime/community-plugins/tree/master/ofswitch) and [embedded ctxSip soft phone](https://collecttix.github.io/ctxSip/). Client-side SIP integration preferred over Jigasi SIP gateway
1. Support for MUC Rooms and URL Bookmarks
1. Meeting planning via calendar or by quartz scheduling with invitation by email and web notifications
1. Integration with Openfire Meetings Chrome extension for application sharing, co-browsing and cursor sharing.
1. Remote desktop control via binary messages using Data channels and a native messaging host application for Windows, Mac and Linux.
1. Support for collaboration apps; PDF sharing, coop-editing, coop-drawing, and URL sharing.
1. Integration with Monitoring plugin for meeting recordings
1. Put all Candy Chat and Fastpath client code in a separate child plugin
1. Support manual and auto conference recording. Only works on Linux 64 servers.
1. Smack XMPPConnection Class was patched to use an Openfire Virtual Connection instead of a real TCP connection.
1. ComponentImpl.java we patched to expose getVideobridge() as a public method. This might pass as a PR to Jitsi.








