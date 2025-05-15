* 데이터를 나타내는 최소의 단위이며, 0 또는 1의 조합으로 논리 계산을 하는 단위입니다.

![computer-7336378_640](https://github.com/user-attachments/assets/c7cd4b5e-b6b5-4601-b87a-296488146a64)

* 메모리는 비트 단위로 데이터를 저장할 수 있으며, 1개의 비트에는 0 또는 1의 값만 저장할 수 있습니다.

#### process of converting decimal to binary
* 10진수를 1이 될 때까지 계속 2로 나누어 준 다음 나눈 위치의 나머지 값을 아래에서 위로 순서대로 정렬합니다.

#### bit operator
* 비트 단위로 논리 연산을 수행하기 위해 사용하는 연산자입니다.

| 연산자               | 기호     | 정의                       |
|----------------------|----------|----------------------------------|
| AND Operator      | & | 두 개의 피연산자가 모두 1이면 1을 반환하는 연산자입니다.                         |

```
#include <stdio.h>

void main()
{
    char x = 10; 
    char y = 6; 

    printf("The result of the AND operation : %d", x & y);
}

```

| 연산자               | 기호     | 정의                       |
|----------------------|----------|----------------------------------|
| OR Operator      | \| | 두 개의 피연산자 중에 하나라도 1 이 있다면 1을 반환하는 연산자입니다.                        |

```
#include <stdio.h>

void main()
{
    char x = 2; 
    char y = 7; 

    printf("The result of the OR operation : %d", x | y);
}
```

| 연산자               | 기호     | 정의                       |
|----------------------|----------|----------------------------------|
| XOR Operator     | ^ | 두 개의 피연산자가 서로 같으면 0을 반환하고, 서로 다르면 1을 반환하는 연산자입니다.                       |

```
#include <stdio.h>

void main()
{
    char x = 3; 
    char y = 8; 

    printf("The result of the XOR operation : %d", x ^ y);
}
```

| 연산자               | 기호     | 정의                       |
|----------------------|----------|----------------------------------|
| NOT Operator      | ~ | 하나의 피연산자의 값을 반전시키는 연산자입니다.                       |

```
#include <stdio.h>

void main()
{
    char power = 1; 

    printf("The result of the NOT operation : %d", ~power);
}
```

| 연산자               | 기호     | 정의                       |
|----------------------|----------|----------------------------------|
| Left Shift Operator      | << | 값의 모든 비트를 지정한 수만큼 왼쪽으로 이동시키는 연산자입니다.                    |

```
#include <stdio.h>

void main()
{
    char packet = 6; 

    printf("Result of shifting the packet variable to the left twice : %d", packet << 2);
}
```

| 연산자               | 기호     | 정의                       |
|----------------------|----------|----------------------------------|
| Right Shift Operator      | >> | 값의 모든 비트를 지정한 수만큼 오른쪽으로 이동시키는 연산자입니다.                    |

```
#include <stdio.h>

void main()
{
    char packet = 15; 

    printf("Result of shifting the packet variable to the right twice : %d", packet >> 2);
}
```

* 비트의 경우 가장 앞에 있는 비트는 부호를 나타내며, 1이 있다면 값은 음수가 됩니다.
