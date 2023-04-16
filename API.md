# Toast
## What is Toast?
Toast is a message that pop up on the top of the minecraft client.

## Usage
```ts
import Toast from '../../../source/packets/Toast'

new Toast()
.setTitle('A Toast')
.setMessage('This is a example toast message')
.execute(player.client)
```

# Title
## What is Title
Title is a message that pop up on the middle of the minecraft client.

## Usage
```ts
import { Title, TitleType } from '../../../source/packets/Title'

new Title()
.setType(TitleType.setTitle)
.setText('What\'s up? **Sky**')
.setFadeIn(100)
.setFadeOut(100)
.setStayIn(50)
.setXuid("")
.setPlatformOnlineId("")
.execute(player.client)
```

# Plugin
## How to create plugin?
First, Go to `leaf/plugins/<name>/index.ts`
Write code 
```ts
import { Plugin } from "../../../source/api/plugins/Base";

class Example extends Plugin {
  constructor() {
    super({
      name: "Example",
      version: [1, 0, 0],
      serverVersion: [1, 19, 63],
    });
  }

  onEnable(): void {
      this.api.getLogger().info('Hi');
  }
}

export default Example;
``` 
and Run!

## Plugin Events
```ts
onEnable()
onDisable()
onPlayerJoin(player)
onPlayerLeft(player)
onPlayerChat(player)
```