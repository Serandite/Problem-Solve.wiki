**변수란?**

* 데이터를 저장할 수 있는 메모리 공간을 생성하는 것입니다.

```
void main()
{
    int data;
}
```
* 변수는 컴퓨터 메모리 RAM에 저장되며, CPU에게 값을 전달하는 목적으로 사용됩니다.

![ram-683250_640](https://github.com/user-attachments/assets/9bc3afe6-95e8-46a1-aa2b-5abd84a3d877)

* 변수의 메모리 공간은 프로그램이 실행될 때마다 바뀌며, 변수의 메모리 접근은 이름으로 할 수 있습니다.

* 변수를 생성할 때 값을 넣지 않고 생성하게 되면 쓰레기 값이 메모리에 저장됩니다.

#### variable naming conventions
1. 변수의 이름으로 예약어를 사용할 수 있습니다.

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