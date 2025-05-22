**변수란?**

* 데이터를 저장할 수 있는 메모리 공간을 생성하는 것입니다.

```
void main()
{
    int data;
}
```

* 변수는 컴퓨터 메모리 RAM에 저장되며, CPU에게 값을 전달하는 목적으로 사용됩니다.

![제목_없음-removebg-preview](https://github.com/user-attachments/assets/7b253b3b-14d3-465b-bf5a-b10b8831a486)

* 변수의 메모리 공간은 프로그램이 실행될 때마다 바뀌며, 변수의 메모리 접근은 이름으로 할 수 있습니다.

#### Variable Naming Conventions
1. 변수의 이름으로 예약어를 사용할 수 없습니다.

``` 
void main()
{
        char char;
}
```

2. 변수의 이름은 숫자로 시작할 수 없습니다.
``` 
void main()
{
        int 2022error;
}
```

3. 변수의 이름으로 공백이 사용될 수 없습니다.
``` 
void main()
{
        int time Delta;
}
```

4. 변수의 경우 이미 중복된 변수의 이름을 허용하지 않지만, 변수의 이름을 대문자와 소문자로 구별하여 사용하면 사용할 수 있습니다.
``` 
void main()
{
        int health;
        int Health;
}
```

5. 변수의 이름으로 특수 문자 "_"만 사용할 수 있습니다.
``` 
void main()
{
        int under_Score;
}
```

#### Assignment Operators
* 변수에 값을 저장하기 위해 사용하는 연산자입니다.

```
void main()
{
        float weight = 67.5f;
}
```
* 컴파일된 프로그램에는 상수 값이 이미 포함되어 있고, 실행될 때 그 값을 복사해서 변수에 저장하게 됩니다.

```
void main()
{
        int storage = 10;

        storage = 20;
}
```

* 변수는 프로그램이 실행되는 동안 값을 바꿀 수 있으며, 원래 저장되어 있는 값은 새로 저장되는 값에 의해 지워집니다.

#### Local Variable
* 함수 내에 선언된 변수로, 함수가 호출될 때 생성되며, 함수가 종료되면 메모리에서 사라지는 특성을 가지고 있는 변수입니다.

```
#include <stdio.h>

void main()
{
        int count;

        printf("the value of the count variable : %d", count);
}
```

* 지역 변수는 선언과 동시에 초기화하지 않으면, 이전에 메모리 위치에 존재했던 값을 가지게 됩니다.

#### Global Variable
* 함수 외부에 선언된 변수로, 프로그램이 실행될 때 생성되며, 프로그램이 종료되어야만 메모리에서 사라지는 특성을 가지고 있는 변수입니다.

```
#include <stdio.h>

int temperature;

void main()
{
    printf("the value of the temperature variable : %d", temperature); 
}
```

* 전역 변수는 선언과 동시에 초기화가 되어 있지 않으면 자동으로 초기화됩니다.

#### Static Variable
* 프로그램이 실행되는 동안 메모리에 존재하며, 선언된 범위 내에서만 접근이 가능한 특성을 가지고 있는 변수입니다.

```
#include <stdio.h>

void Increase()
{
    static int score = 0;

    score ++;

    printf("value of the score variable : %d\n", score);
}

int main() 
{
    Increase();
    Increase();
    Increase();

    return 0;
}
```
* 정적 변수는 단 한 번만 초기화가 이루어집니다.