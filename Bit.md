* 데이터를 나타내는 최소의 단위이며, 0 또는 1의 조합으로 논리 계산을 하는 단위입니다.

![제목_없음-removebg-preview](https://github.com/user-attachments/assets/d74cc483-d066-492f-a005-9f0dc110ebfe)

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

#### over flow
* 특정한 자료형이 표현할 수 있는 최댓값의 범위를 넘어서 연산을 수행하는 과정입니다.

```
#include <stdio.h>

void main()
{
    char data = 128; 

    printf("Value of the data variable" : %d", data);
}
```
![제목_없음-removebg-preview-removebg-preview](https://github.com/user-attachments/assets/c764d119-dfbe-4a4b-9e15-5c63406ae429)

* 오버플로우는 부호 없는 자료형에서도 똑같이 발생하며, 실수일 때 오버플로우가 발생하면 infinity라는 값으로 출력합니다.

#### under flow
* 특정한 자료형이 표현할 수 있는 최솟값의 범위를 넘어서 연산을 수행하는 과정입니다.

```
#include <stdio.h>

void main()
{
    char data = -130; 

    printf("Value of the data variable" : %d", data);
}
```

![제목_없음-removebg-preview](https://github.com/user-attachments/assets/2817f794-01a4-4980-b7a7-b9447a421bf3)


* 언더플로우는 부호 없는 자료형에서도 똑같이 발생하며, 실수일 때 언더플로우가 발생하면 0이라는 값으로 출력합니다.

#### fixed point
* 소수점의 위치를 미리 고정한 다음 실수를 표현하는 방식입니다.

| 번호               | 비트     | 정의                       |
|----------------------|----------|----------------------------------|
| 31     | 1 | 부호 비트 (Sign Bit)                   |
| 30 ~ 16     | 15 | 정수부 (Integer Part)                   |
| 15 ~ 0     | 16 | 소수부 (Fractional Part)                  |

* 고정 소수점은 정수부와 소수부의 크기가 작으므로 표현할 수 있는 범위가 한정되어 있습니다.

#### float point
* 소수점의 위치를 고정하지 않고 소수점의 위치를 나타내는 방법입니다

* IEEE 754 표준

> 32비트 단정도 (Single Precision) : 1 Bit (Sign) - 8 Bit (Exponent), 23 Bit (Mantissa)

> 64비트 배정도 (Double Precision) : 1 Bit (Sign) - 11 Bit (Exponent), 52 Bit (Mantissa)

* 부동 소수점은 컴퓨터에서 실수를 표현하기 위한 효율적인 방법이지만, 정밀도와 근사값의 특성으로 인해 일부 제한이 있습니다.

#### normalization
*  가수(Mantissa)의 값이 1 이상이고 2 미만이 되도록 하는 과정으로 부동 소수점의 가수를 1과 2 사이의 값으로 맞추는 과정입니다.

    (1) 소수점 위치 변경 : 실수를 2진수로 변환한 후, 소수점을 한 칸씩 뒤로 1이 될 때까지 계속 이동합니다.

    (2) 지수 계산 : 소수점을 이동한 만큼 지수(Exponent)를 계산하여 표시합니다.

    (3) 표준화 : 정규화된 형태에서는 가수의 첫 번째 1을 생략하고 나머지 비트만 저장합니다.
