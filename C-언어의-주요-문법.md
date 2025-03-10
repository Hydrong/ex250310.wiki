C 언어는 주로 시스템 프로그래밍 언어로 사용됩니다.

### 1. **기본 문법**
- **주석**: 코드에 설명을 추가할 때 사용합니다.
  ```c
  // 한 줄 주석
  /* 여러 줄 주석 */
  ```

- **헤더 파일 포함**: 필요한 라이브러리를 포함할 때 사용합니다.
  ```c
  #include <stdio.h>  // 표준 입출력 라이브러리
  ```

- **메인 함수**: 프로그램의 시작점으로, 반드시 존재해야 합니다.
  ```c
  int main() {
      // 프로그램 실행 코드
      return 0;
  }
  ```

### 2. **변수 선언과 자료형**
C 언어에서 사용하는 주요 자료형:
- **정수형**: `int`, `short`, `long`, `long long`
- **실수형**: `float`, `double`
- **문자형**: `char`
- **기타**: `void`(반환값이 없는 함수나 포인터)

변수 선언 예:
```c
int age = 25;       // 정수형 변수
float weight = 60.5; // 실수형 변수
char grade = 'A';    // 문자형 변수
```

### 3. **연산자**
- **산술 연산자**: `+`, `-`, `*`, `/`, `%`
- **비교 연산자**: `==`, `!=`, `<`, `>`, `<=`, `>=`
- **논리 연산자**: `&&`, `||`, `!`
- **대입 연산자**: `=`, `+=`, `-=`, `*=`, `/=`
- **증감 연산자**: `++`, `--`

### 4. **제어문**
- **조건문**
  - `if`, `else if`, `else`
  ```c
  if (x > 0) {
      printf("x는 양수입니다.\n");
  } else {
      printf("x는 음수이거나 0입니다.\n");
  }
  ```

  - `switch`문 (다중 조건 분기)
  ```c
  switch (day) {
      case 1: printf("일요일\n"); break;
      case 2: printf("월요일\n"); break;
      default: printf("알 수 없는 요일\n"); break;
  }
  ```

- **반복문**
  - `for`문
  ```c
  for (int i = 0; i < 5; i++) {
      printf("%d\n", i);
  }
  ```

  - `while`문
  ```c
  int i = 0;
  while (i < 5) {
      printf("%d\n", i);
      i++;
  }
  ```

  - `do-while`문
  ```c
  int i = 0;
  do {
      printf("%d\n", i);
      i++;
  } while (i < 5);
  ```

### 5. **함수**
C 언어에서 함수는 코드를 구조화하는 데 사용됩니다. 함수 선언, 정의 및 호출 예:
```c
// 함수 선언
int add(int a, int b);

int main() {
    int sum = add(3, 4);  // 함수 호출
    printf("Sum: %d\n", sum);
    return 0;
}

// 함수 정의
int add(int a, int b) {
    return a + b;
}
```

### 6. **배열**
배열은 같은 자료형을 가진 여러 개의 값을 저장하는 변수입니다.
```c
int arr[5] = {1, 2, 3, 4, 5}; // 배열 선언 및 초기화
printf("%d", arr[0]);  // 배열의 첫 번째 요소 출력
```

### 7. **포인터**
포인터는 변수의 주소를 저장하는 변수입니다.
```c
int x = 10;
int *ptr = &x;  // x의 주소를 ptr에 저장
printf("%d", *ptr);  // 포인터가 가리키는 값 출력 (10)
```

### 8. **구조체 (struct)**
구조체는 서로 다른 자료형을 하나의 집합으로 묶는 사용자 정의 자료형입니다.
```c
struct Person {
    char name[50];
    int age;
};

struct Person p1 = {"Alice", 30};
printf("Name: %s, Age: %d", p1.name, p1.age);
```

### 9. **동적 메모리 할당**
`malloc`, `calloc`, `realloc`, `free`를 사용하여 동적으로 메모리를 할당하고 해제합니다.
```c
int *ptr = (int *)malloc(sizeof(int) * 5);  // 메모리 할당
free(ptr);  // 메모리 해제
```

### 10. **입출력 함수**
- **`printf()`**: 표준 출력
  ```c
  printf("Hello, World!\n");
  ```

- **`scanf()`**: 표준 입력
  ```c
  int num;
  scanf("%d", &num);
  ```

### 11. **파일 입출력**
파일을 열고 읽고 쓸 수 있습니다.
```c
FILE *fp;
fp = fopen("file.txt", "w");  // 파일 열기 (쓰기 모드)
fprintf(fp, "Hello, file!\n");  // 파일에 쓰기
fclose(fp);  // 파일 닫기
```

### 12. **매크로**
매크로는 코드 내에서 간단한 텍스트 치환을 할 때 사용됩니다.
```c
#define PI 3.14
printf("%f", PI);  // 3.14 출력
```

---

위의 내용은 C 언어의 주요 문법 요소들을 간단히 정리한 것입니다. C 언어는 고급 언어지만, 시스템 프로그래밍 및 하드웨어와의 상호작용에서 강력한 성능을 발휘합니다.