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