# PUIImmutableBinaryStatus

This component is an immutable status component that displays a small binary status. It shows `PUIColor.green` for `true` and `PUIColor.red` when `false`.

```tsx
import {PUIImmutableBinaryStatus} from "./pstdl-ui";
import {ReactElement, useState} from "react";

export function TestBed(): ReactElement {

	const [connected, setConnected] = useState(true);

	return <div className={"TestBed"}>
		<PUIImmutableBinaryStatus value={connected} label={"Connected"}/>
	</div>
}
```

![image-20210513184505868](image-20210513184505868.png)

