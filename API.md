# API Reference

## Wrapper Functions 

| Factory Method | Parameters (? = optional)| Return Value | Reference
| ----- | ---- | ---- | ---- |
| createClient | AppID, [RtmConfig?](https://docs.agora.io/en/Real-time-Messaging/API%20Reference/RTM_web/interfaces/rtmconfig.html)| A hook that gives an [RtmClient](https://docs.agora.io/en/Real-time-Messaging/API%20Reference/RTM_web/classes/rtmclient.html) instance.| [createInstance](https://docs.agora.io/en/Real-time-Messaging/API%20Reference/RTM_web/modules/agorartm.html#createinstance) |
| createChannel | [ChannelId](https://docs.agora.io/en/Real-time-Messaging/API%20Reference/RTM_web/classes/rtmchannel.html#channelid) | A hook that gives an [RtmChannel](https://docs.agora.io/en/Real-time-Messaging/API%20Reference/RTM_web/classes/rtmchannel.html) instance. The resulting hooks requires the RtmClient instance as a parameter. | [createChannel](https://docs.agora.io/en/Real-time-Messaging/API%20Reference/RTM_web/classes/rtmclient.html#createchannel) |

## Other Agora RTM Methods

For other RTM SDK methods you can directly use them from the [AgoraRTM](https://docs.agora.io/en/Real-time-Messaging/API%20Reference/RTM_web/modules/agorartm.html) object. You can look at the example in the repo to get a better idea.