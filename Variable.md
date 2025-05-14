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

#### assignment operators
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