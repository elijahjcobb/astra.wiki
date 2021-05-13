# PUIMutableBinaryStatus

This component allows the user to change a boolean state variable.

```tsx
import {PUIMutableBinaryStatus} from "./pstdl-ui";
import {ReactElement, useState} from "react";

export function TestBed(): ReactElement {

	const [isOn, setIsOn] = useState(true);

	return <div className={"TestBed"}>
		<PUIMutableBinaryStatus
			value={isOn}
			setValue={setIsOn}
			label={"Front Lights"}
		/>
	</div>
}
```

![image-20210513190038912](image-20210513190038912.png)