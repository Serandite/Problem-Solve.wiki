* 어떤 조건이 주어질 때 해당 조건에 따라 동작을 수행하도록 실행하는 명령문입니다.

#### relational operators
* 두 개의 피연산자의 값을 비교하여 그 결과를 0 또는 1이라는 값으로 나타내는 연산자입니다.

| 연산자  | 기호                      | 정의                     |
|--------|---------------------------|--------------------------|
| Greater Than Operator    | >                       | 왼쪽의 값이 더 크다면 |

```
#include <stdio.h>

void main()
{
    int state = 10 > 1;

    printf("The value of the state Variable : %d", state);
}
```

| 연산자  | 기호                      | 정의                     |
|--------|---------------------------|--------------------------|
| Less Than Operator   | <                        | 오른쪽의 값이 더 크다면 |

```
#include <stdio.h>

void main()
{
    int state = 10 < 1;

    printf("The value of the state Variable : %d", state);
}
```

| 연산자  | 기호                      | 정의                     |
|--------|---------------------------|--------------------------|
| Greater Than or Equal To Operator   | >=              | 왼쪽의 값이 크거나 같다면 |

```
#include <stdio.h>

void main()
{
    int state = 10 >= 1;

    printf("The value of the state Variable : %d", state);
}
```

| 연산자  | 기호                      | 정의                     |
|--------|---------------------------|--------------------------|
| Less Than or Equal To Operator  | <=              | 오른쪽의 값이 크거나 같다면 |

```
#include <stdio.h>

void main()
{
    int state = 10 <= 1;

    printf("The value of the state Variable : %d", state);
}
```

| 연산자  | 기호                      | 정의                     |
|--------|---------------------------|--------------------------|
| Equality Operator   | ==                      | 값이 서로 같다면 |

```
#include <stdio.h>

void main()
{
    int state = 10 == 10;

    printf("The value of the state Variable : %d", state);
}
```

| 연산자  | 기호                      | 정의                     |
|--------|---------------------------|--------------------------|
| Not Equal To Operator   | !=               | 값이 서로 다르면 |


```
#include <stdio.h>

void main()
{
    int state = 10 != 10;

    printf("The value of the state Variable : %d", state);
}
```


* 관계 연산자는 조건이 맞을 때 1이라는 값으로 반환되며, 조건이 틀릴 때는 0이라는 값으로 반환됩니다.

