# Icon 공통 컴포넌트

Icon은 프로젝트 진행시 많이 사용하게 되고, 아이콘을 위해서 react-icons와 같은 라이브러리를 매번 설치하기엔 낭비라고 판단해 공통 컴포넌트를 제작

```js
// assets > icons > index.ts에서 이렇게 export를 한다.
export { ReactComponent as IconLink } from "./link.svg";
export { ReactComponent as IconPreview } from "./preview.svg";
export { ReactComponent as IconLeft } from "./left.svg";
export { ReactComponent as IconRight } from "./right.svg";
export { ReactComponent as IconLoading } from "./loading.svg";
export { ReactComponent as IconSun } from "./sun.svg";
export { ReactComponent as IconMoon } from "./moon.svg";
```

```js
// Icon 컴포넌트 구현
import { SVGProps } from "react";
import * as icon from "assets/icons/index";
import "styles/components/Icon.style.css";

type IconNameType = keyof typeof icon;

interface IconProps extends SVGProps<SVGSVGElement> {
  name: IconNameType;
  size?: number;
  width?: number | string;
  height?: number | string;
}

const DEFAULT_SIZE = 24;

export default function Icon({
  name,
  size = DEFAULT_SIZE,
  width,
  height,
  ...rest
}: IconProps) {
  const SVGIcon = icon[name];

  return (
    <SVGIcon
      {...rest}
      style={{
        width: `${width ? `${width}` : `${size}px`}`,
        height: `${height ? `${height}` : `${size}px`}`,
      }}
    />
  );
}
```
``` <Icon name='IconSun' size={30}/> ``` 이런식으로 사용할 수 있도록 구현