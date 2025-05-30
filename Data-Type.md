**자료형이란?**
* 데이터를 저장하기 위해 데이터의 형태를 정해주는 것입니다.

<table>
  <thead>
    <tr>
      <th>자료형</th>
      <th>크기 (바이트)</th>
      <th>표현 범위</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>char</code></td>
      <td>1</td>
      <td>-128 ~ 127</td>
    </tr>
    <tr>
      <td><code>short</code></td>
      <td>2</td>
      <td>-32,768 ~ 32,767</td>
    </tr>
    <tr>
      <td><code>int</code></td>
      <td>4</td>
      <td>-2,147,483,648 ~ 2,147,483,647</td>
    </tr>
    <tr>
      <td><code>long</code></td>
      <td>4
      <td>-2,147,483,648 ~ 2,147,483,647
</td>
    </tr>
    <tr>
      <td><code>long long</code></td>
      <td>8</td>
      <td>-9,223,372,036,854,775,808 ~ 9,223,372,036,854,775,807</td>
    </tr>
    <tr>
      <td><code>float</code></td>
      <td>4</td>
      <td>1.2E-38 ~ 3.4E+38</td>
    </tr>
    <tr>
      <td><code>double</code></td>
      <td>8</td>
      <td>2.3E-308 ~ 1.7E+308</td>
    </tr>
  </tbody>
</table>


* 자료형은 각각의 자료형마다 크기가 정해져 있으며, 자료형의 크기는 바이트 단위로 이루어져 있습니다.

* 자료형의 경우 자료형에 따라 저장할 수 있는 값의 종류와 범위가 결정되어 있습니다.

#### Unsigned Data Type
* 정수 값을 저장할 수 있는 자료형 중에서, 부호 비트 없이 양의 정수와 0만을 표현하는 자료형입니다.

| 자료형               | 크기     | 표현 범위                         |
|----------------------|----------|----------------------------------|
| `unsigned char`      | 1 바이트 | 0 ~ 255                          |
| `unsigned short`     | 2 바이트 | 0 ~ 65,535                       |
| `unsigned int`       | 4 바이트 | 0 ~ 4,294,967,295                |
| `unsigned long`      | 4 바이트 (Windows 기준) | 0 ~ 4,294,967,295      |
| `unsigned long long` | 8 바이트 | 0 ~ 18,446,744,073,709,551,615

* 실수는 IEEE 754 구조가 부호 비트를 포함하고 있으므로, 부호 없이 사용할 수 없습니다.

#### Implicit Type Conversion
* 자동으로 하나의 자료형을 다른 자료형으로 변환하는 과정입니다. 

```
#include <stdio.h>

void main()
{
    int integer = 10;
    float decimal = 7.5f;

    printf("The result of the calculation between an integer variable and a decimal variable : %d", integer + decimal);
}
```

* 서로 다른 자료형으로 연산이 이루어질 때 자료형의 크기가 큰 자료형으로 변환됩니다.

#### Explicit Type Conversion
* 연산이 이루어지기 전에 사용자 직접 자료형을 변환하는 과정입니다.

```
#include <stdio.h>

void main()
{
    int math = 85;
    int science = 70;
 
    float average = ((float)math +  science) / 2;

    printf("The value of the variable : %f", average);
}
```