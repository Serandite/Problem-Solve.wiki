* 어떤 조건이 주어질 때 해당 조건에 따라 동작을 수행하도록 실행하는 명령문입니다.

#### Relational Operators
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

#### if Statement
* 어떤 특정한 조건을 비교하여 조건이 맞다면 실행되는 조건문입니다.

```
#include <stdio.h>

void main()
{
    int level = 99;

    if(level == 99)
    {
        printf("You can get promoted.");
    }
}
```
* if 문은 조건은 1일 때 실행이 되며, 0일 때 실행되지 않습니다.

#### else if Statement
* if문에서 여러 개의 조건을 순차적으로 검사하고 싶을 때 사용하는 조건문입니다.

```
#include <stdio.h>

void main()
{
    int second = 3600;

    if(second == 60)
    {
        printf("1 minute");
    }
    else if(second == 3600)
    {
        printf("1 hour");
    }
}
```

* else if 문의 경우 여러 개를 사용할 수 있으며, if 문부터 위에서 하나씩 검사하다가 가장 먼저 조건이 맞는 분기로 들어갑니다.

#### else Statement
* if 문을 포함한 여러 조건문에서 모든 조건이 맞지 않을 때 실행되는 조건문입니다.

```
#include <stdio.h>

void main()
{
    int number= 0;

    if(number > 0)
    {
        printf("Positive Number");
    }
    else if(number < 0)
    {
        printf("Negative Number");
    }
    else
    {
        printf("Integer");
    }
}
```

*  if 문에 연결된 모든 조건문의 조건이 맞을 때 가장 위에 있는 조건문만 실행됩니다.

#### switch Statement
* 어떤 결과에 따라 그 결과부터 실행되는 명령문입니다.

```
#include <stdio.h>

void main()
{
    int day = 1;

    switch(day)
    {
        case 1 : printf("Monday");
        case 2 : printf("Tuesday");
        case 3 : printf("Wednesday");
        case 4 : printf("Thursday");
        case 5 : printf("Friday");
        case 6 : printf("Saturday");
        case 7 : printf("Sunday");
    }
}
```

* switch 문에는 조건식으로 실수형 변수와 실수형 상수를 사용할 수 없습니다


#### Logical Operators
* 두 개 이상의 조건을 결합하거나 하나의 조건을 반전시키는 연산자입니다.

| 연산자 | 이름       | 설명                                  |
|--------|------------|-----------------------------------------|
| &&   | AND   | 두 개의 조건이 모두 맞다면              |

```
#include <stdio.h>

void main()
{
    int score = 60;
    int attendance = 80;    

    if(score >= 60 && attendace >= 80)
    {
        printf("Graduate");
    }
}
```

* 조건문에서 하나 이상의 조건이 있다면 왼쪽부터 조건을 검사합니다.

| 연산자 | 이름  | 설명                                    |
|--------|-------|-----------------------------------------|
| &vert;&vert;  | OR    | 두 개의 조건 중 하나라도 맞다면         |

```
#include <stdio.h>

void main()
{
    int age = 20;    

    if (age >= 18 || age >= 65) 
    {
        printf("Discount applied.");
    } 
    else 
    {
        printf("Discount not applied.\n");
    }
}
```

| 연산자 | 이름       | 설명                                  |
|--------|------------|-----------------------------------------|
| !   | NOT   | 하나의 조건이 반전된다면          |

```
#include <stdio.h>

void main()
{
    int power = 0;    

    if (!power) 
    {
        printf("The Power is on.");
    } 
    else
    {
        printf("The Power is off.");
    }
```

* 조건문의 논리 표현식을 평가하는 도중, 결과가 이미 확정났다면, 그 이후의 평가를 생략합니다.