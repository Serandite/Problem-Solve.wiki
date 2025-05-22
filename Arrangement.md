* 같은 자료형을 가진 여러 개의 값이 연속적으로 저장되어 있는 메모리 공간입니다.

![제목_없음-removebg-preview](https://github.com/user-attachments/assets/8a7cca2f-0e2b-4ff0-8732-4f8cf35c1e28)

* 배열의 경우 첫 번째 원소는 0부터 시작합니다.

```
#include <stdio.h>

void main()
{
     int array[5];

     array[0] = 10;
     array[1] = 20;
     array[2] = 30;
}
```

* 배열은 원하는 원소에 원하는 값을 저장할 수 있으며, 배열의 크기는 컴파일이 되는 시점부터 고정된 메모리 공간을 가지게 됩니다.

```
#include <stdio.h>

void main()
{
     int array[ ] = { 10, 20, 30 };
}
```

* 배열의 크기는 생략할 수 있으며, 초기화 목록에서 설정한 요소에 따라 배열의 크기가 결정됩니다.

```
#include <stdio.h>

void main()
{
     int array[3] = { 10, 20, 30 };

     printf("The address of the array is : %p", array);
}
```

* 배열은 연속적인 메모리 공간을 가지며, 배열의 이름은 배열의 시작 주소를 의미합니다.

#### String
* 연속적인 메모리 공간에 저장된 문자 변수의 집합입니다.


* 문자열의 경우 포인터를 이용하여 문자열 상수를 가리키도록 할 수 있으며, 문자열 상수는 데이터 영역의 읽기 전용 공간에 저장되기 때문에 문자열의 값을 변경할 수 없습니다.