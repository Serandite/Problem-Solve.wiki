* 사람이 작성한 언어를 컴퓨터가 실행할 수 있는 기계어로 변환하는 과정입니다.

#### preprocessor
* 프로그램이 컴파일되기 이전에 프로그램에 대한 사전 처리하는 과정입니다.

1. 전처리(Preprocessing)

>  .c 파일 → 전처리기를 통해 .i 파일 생성

2. 컴파일(Compilation)

> .i 파일 → 어셈블리 코드(.s)로 변환

3. 어셈블리(Assembly)

> .s 파일 → 목적 코드(Object Code, .o)로 변환

4. 링크(Link)

> 여러 .o 파일 및 라이브러리를 하나의 실행 파일로 결합

* 전처리기는 컴파일러가 아닌 선행처리기에 의해서 처리되는 문장이기 때문에 명령문 끝에 ";"을 사용하지 않습니다. 

#### macro
- 프로그램 내에서 특정한 데이터가 문자열로 정의되고 처리되는 과정입니다.

![image](https://github.com/user-attachments/assets/e9b36e17-5fc4-44c9-b105-661473301949)

- 매크로의 경우 자료형이 존재하지 않으므로 메모리 공간을 가지고 있지 않습니다.

```
#define SIZE 5

void main()
{
   SIZE = 10;
}
```

- 매크로의 과정은 컴파일 이전에 실행되며, 각 매크로가 실행될 때 매크로의 대체 목록을 넣어야 하므로 프로그램의 크기가 커지게 됩니다.

#### standard output function
*  형식 지정자를 포함한 문자열을 이용해 여러 개의 데이터를 형식에 맞게 출력할 수 있는 표준 출력 함수입니다.

```
#include <stdio.h>

void main()
{
    printf("League of Legend");
}
```
* 표준 출력 함수는 일시적으로 데이터를 저장하는 메모리 공간에 데이터를 저장한 다음, 저장된 문자열을 표준 출력 장치에 출력합니다.

#### format specifier
* 특정한 값을 특정한 형식으로 지정하기 위해 사용되는 기호입니다.

| 형식 지정자 | 설명                    | 자료형        |
|-------------|-------------------------|----------------|
| %d        | 부호 있는 10진수 정수    | int          |
| %u        | 부호 없는 10진수 정수    | unsigned int |
| %f        | 소수점이 있는 실수       | float        |
| %c        | 단일 문자                | char         |
| %s        | 문자열                   | char [ ]      |
| %x        | 16진수          | int          |
| %o        | 8진수                    | int          |
| %p        | 메모리 주소 (포인터)     | data type * |


```
#include <stdio.h>

void main()
{
    char character = 'A';

    printf(" The value of the character variable : %c", character);
}
```

* 형식 지정자는 하나의 표준 출력 함수에 여러 개의 서식을 넣을 수 있으며, 서식 지정자의 순서는 왼쪽에서부터 시작합니다.

```
#include <stdio.h>

void main()
{
    float decimal = 6.125f;

    printf("The value of the decimal variable : %c", decimal);
}
```

형식 지정자의 경우 변수의 형태가 일치하지 않으면 원하는 값이 출력되지 않습니다.
