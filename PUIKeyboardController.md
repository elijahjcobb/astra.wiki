# PUIKeyboardController

This controller will allow you to listen to keyboard events using a NodeJS like event. You can supply a handler for `onKeyUp` and `onKeyDown` .

```typescript
import {PUIKeyboardController} from "./pstdl-ui";
PUIKeyboardController.onKeyUp((key: KeyboardEvent) => {
	console.log(key.code + " was just let up.");
})
```