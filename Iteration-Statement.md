* 프로그램 내에서 특정한 작업을 반복적으로 수행하는 명령문입니다.

#### increment and decrement operators
* 피연산자를 하나씩 증가시키거나 감소시킬 때 사용하는 연산자입니다.

| 연산자  | 기호                      | 정의                     |
|--------|---------------------------|--------------------------|
| prefix | --variable & ++variable | 변수의 값을 증감시킨 후에 연산을 수행합니다. |

```
#include <stdio.h>

void main()
{
   	int protine= 0;
	
	int calorie = ++protine;
	
	printf("The value of the protein variable after pre-increment : %d\n", protine);
	printf("Value of calorie Variable: : %d\n", calorie);
	
	calorie = --protine;
	
	printf("The value of the protein variable after pre-decrement : %d\n", protine);
	printf("Value of calorie Variable: : %d\n", calorie);
}
```

| 연산자  | 기호                      | 정의                     |
|-------- |---------------------------|--------------------------|
| postfix | variable-- & variable++ | 연산을 수행한 다음 변수의 값을 증감시킵니다.  |

```
#include <stdio.h>

void main()
{
   	int moisture= 0;
	
	int weight = moisture++;
	
	printf("The value of the moisture variable after post-increment : %d\n", moisture);
	printf("Value of weight Variable: : %d\n", weight);
	
	weight = --moisture;
	
	printf("The value of the moisture variable after post-decrement : %d\n", moisture);
	printf("Value of weight Variable: : %d\n", weight);
}
```

#### for statement
* 초기식을 연산하여 조건식의 결과에 따라 특정한 수만큼 반복하는 반복문입니다.

```
#include <stdio.h>

void main()
{
        for(int i = 0; i < 5; i++)
        {
           printf("Process");
        }
}
```

* 반복문이 동작되는 순서는 초기화 → 조건 검사 → 실행 → 증감의 구조로 동작합니다.

#### while statement
* 특정 조건을 만족할 때까지 계속해서 주어진 명령문을 실행하는 반복문입니다.

```
#include <stdio.h>

void main()
{
        int count = 5;
   
        while(count < 5)
        {
           printf("Execute");

           count--;
        }
}
```

* 반복문은 순차적으로 실행하면서 조건 분기(Branch)를 만나게 되면, 어느 쪽으로 실행 흐름이 갈지 미리 예측(branch prediction)합니다.

#### do while statement
* 조건과 상관없이 한 번의 작업을 수행한 다음 조건에 따라 명령문을 실행하는 반복문입니다.

```
#include <stdio.h>

void main()
{
        int connect = 0;
   
        do
        {
           printf("Access");          
        } while(connect > 3);
}
```

* 반복문의 경우 미리 예측해서 실행하는 구조를 가지며, 예측이 틀렸다면 현재 반복 내의 조건 분기만 다시 검사하여 처리합니다.