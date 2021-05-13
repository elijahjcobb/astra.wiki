# PUIPicker

This component allows the user to select from a predefined set of options. Provide an array options and this component will manage a state variable corresponding to the index of the selected option.

See [PUISegmentedPicker](PUISegmentedPicker) for a similar component.

```tsx
import {PUIPicker} from "./pstdl-ui";
import {ReactElement, useState} from "react";

export function TestBed(): ReactElement {

	const [mode, setMode] = useState(0);
	const options = ["Manual", "Vision", "Command"]

	return <div className={"TestBed"}>
		<PUIPicker
			label={"Drive Mode"}
			options={options}
			value={mode}
			setValue={setMode}
		/>
	</div>
}
```

![image-20210513190742666](image-20210513190742666.png)

