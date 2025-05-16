* 데이터가 저장되는 물리적인 위치이며, 데이터의 주소 값은 해당 데이터가 저장된 메모리의 시작 주소입니다.

![image](https://github.com/user-attachments/assets/70c357df-bb03-40e4-86b1-8f87bab570f0)

* 메모리의 주소 16 진수로 표현되며, 컴퓨터가 데이터에 접근할 때 이 주소를 통해 접근합니다.

```
#include <stdio.h>

void main()
{
    int data = 10;

    printf("Address of data variable : %p", &data);
}
```