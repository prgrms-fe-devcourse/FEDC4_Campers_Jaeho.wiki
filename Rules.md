## typesciprt

`interface`가 아닌 `type`으로 통일한다.

## Chakra

* `string` 타입이나 동적 상수 및 변수를 컴포넌트의 prop으로 넣어야 할때는 중괄호 `{}`를 쓰지만 아닌 경우 '""'로 쓴다
* 고정된 값은 `px`을 사용하지만 아닌 경우 숫자를 사용한다.
* `useState<boolean>`은 `chakra`에서 제공하는 hook인 `useBoolean`을 사용하도록 한다.
* component(chakra)에 prop을 줄 때 `{}`를 사용하는 경우는 `number`와 `state` 형식만 가능하게 하고 나머지는(`string`)은 `""`로 한다