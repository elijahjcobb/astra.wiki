# PUIGage

A PUIGage is a immutable status component that displays a numerical value in the form of a gage. You can supply a value, range, color, label, unit, and precision and a pretty gage will be displayed. On click, the value in the gage will be added to the user's clipboard.

## Example

```tsx
import {PUIColor, PUIGage} from "./pstdl-ui";
import {ReactElement, useState} from "react";

export function TestBed(): ReactElement {

	const [amps, setAmps] = useState(0.483);

	return <div className={"TestBed"}>
		<PUIGage
			value={amps}
			range={[0, 1]}
			color={PUIColor.yellow}
			label={"Current X"}
			unit={"amps"}
			precision={3}
		/>
	</div>
}
```

![image-20210513183607419](image-20210513183607419.png)