# Agora RTM SDK React Wrapper

A react (react.js) wrapper for [Agora RTM SDK](https://www.npmjs.com/package/agora-rtm-sdk).


## Install
```bash
npm install agora-rtm-react
```

## Usage
```tsx
import React from 'react'
import { createChannel, createClient, RtmMessage } from 'agora-rtm-react'

const useClient = createClient('<Agora App ID>');
const useChannel = createChannel('channelName')

const App = () => {
  const client = useClient();
  const testChannel = useChannel(client)

  const login = async () => {
    await client.login({ uid: 'userId' })
    await testChannel.join()
  }
  
  const sendMsg = async (text: string) => {
    const message = client.createMessage({ text, messageType: 'TEXT' })
    await testChannel.sendMessage(message)
  }
...
}

``` 

## Example
A chat example using the wrapper can be found [here](https://github.com/AgoraIO-Community/Agora-RTM-React/tree/main/example).

## Reference 
You can view the methods in the wrapper [here](https://github.com/AgoraIO-Community/agora-rtm-react/wiki/API).