* 데이터가 저장되는 물리적인 위치이며, 데이터의 주소 값은 해당 데이터가 저장된 메모리의 시작 주소입니다.

```
#include <stdio.h>

void main()
{
    int data = 10;

    printf("Address of data variable : %p", &data);
}
```

* 메모리의 주소 16 진수로 표현되며, 컴퓨터가 데이터에 접근할 때 이 주소를 통해 접근합니다.

#### pointer
* 메모리의 주소 값을 저장할 수 있는 변수입니다.

![제목_없음-removebg-preview](https://github.com/user-attachments/assets/538d8153-f97f-4b7c-a2be-fff0f941374c)

* 포인터 변수도 자신의 메모리 공간을 가지고 있으며, 포인터 변수에 변수의 주소를 저장하게 되면 해당 변수의 시작 주소를 가리키게 됩니다.

```
#include <stdio.h>

void main()
{
    int x = 10;

    int * pointer = &x;
}
```

* 포인터의 경우 가리키는 메모리 공간의 자료형은 알 수 없으므로 포인터가 가리키는 메모리 공간의 자료형을 선언해주어야 합니다.

```
#include <stdio.h>

void main()
{
    int room = 10;

    int * address = &room;

    *address = 20;

    printf("The value of the room variable : %d", room);
}
```

* 포인터 변수의 크기는 중앙 처리 장치가 한 번에 처리할 수 있는 크기로 정해지며, 한 번에 처리할 수 있는 크기는 운영체제에 따라 크기가 결정됩니다.

#### generic pointer
* 자료형이 정해지지 않은 상태로 모든 자료형을 저장할 수 있는 포인터입니다.

```
#include <stdio.h>

void main()
{
    int experience = 100;

    float accuracy = 75.5f;   

    void * pointer = &experience ;

    printf("The value pointed to by the void pointer : %d", * (int *) pointer);

    pointer = &accuracy 

    printf("The value pointed to by the void pointer : %d", * (float *) pointer);
}
```
* 범용 포인터는 메모리 주소에 접근해서 값을 변경할 수 없으므로, 변수의 메모리에 접근하려면 범용 포인터가 가리키는 변수의 자료형으로 변환을 해주어야 합니다.
