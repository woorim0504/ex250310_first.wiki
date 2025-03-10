C 언어는 다양한 프로그램을 작성하기 위한 기본적인 문법을 제공합니다. 주요 문법을 아래에 정리해 보았습니다.

### 1. **주석 (Comments)**
- **한 줄 주석:**  
  ```c
  // 이것은 한 줄 주석입니다.
  ```
- **여러 줄 주석:**  
  ```c
  /* 
     이것은 여러 줄 주석입니다.
     여러 줄을 주석 처리할 수 있습니다.
  */
  ```

### 2. **변수 선언**
- 변수는 사용하기 전에 선언해야 하며, 데이터 타입을 지정합니다.
  ```c
  int x;        // 정수형 변수 x 선언
  float y;      // 실수형 변수 y 선언
  char ch;      // 문자형 변수 ch 선언
  ```

### 3. **입력과 출력**
- **출력 (printf):**
  ```c
  printf("Hello, World!\n");
  ```
- **입력 (scanf):**
  ```c
  int x;
  scanf("%d", &x);  // 사용자로부터 정수 입력받기
  ```

### 4. **데이터 타입**
- **기본 타입:**
  - `int`: 정수형
  - `float`: 실수형
  - `char`: 문자형
  - `double`: 더블 정밀 실수형
- **기타 타입:**
  - `long`, `short`: 정수형 크기 변형
  - `unsigned`: 부호 없는 정수형

### 5. **연산자 (Operators)**
- **산술 연산자:** `+`, `-`, `*`, `/`, `%`
- **비교 연산자:** `==`, `!=`, `>`, `<`, `>=`, `<=`
- **논리 연산자:** `&&` (AND), `||` (OR), `!` (NOT)
- **대입 연산자:** `=`, `+=`, `-=`, `*=`, `/=`, `%=` 등
- **증감 연산자:** `++`, `--`

### 6. **제어문 (Control Statements)**
- **조건문 (if, else):**
  ```c
  if (x > 0) {
      printf("Positive number\n");
  } else {
      printf("Non-positive number\n");
  }
  ```
- **if-else if-else:**
  ```c
  if (x > 0) {
      printf("Positive\n");
  } else if (x == 0) {
      printf("Zero\n");
  } else {
      printf("Negative\n");
  }
  ```
- **switch문:**
  ```c
  switch (x) {
      case 1:
          printf("One\n");
          break;
      case 2:
          printf("Two\n");
          break;
      default:
          printf("Other\n");
  }
  ```
- **반복문 (for, while, do-while):**
  - `for`:
    ```c
    for (int i = 0; i < 5; i++) {
        printf("%d\n", i);
    }
    ```
  - `while`:
    ```c
    int i = 0;
    while (i < 5) {
        printf("%d\n", i);
        i++;
    }
    ```
  - `do-while`:
    ```c
    int i = 0;
    do {
        printf("%d\n", i);
        i++;
    } while (i < 5);
    ```

### 7. **배열 (Arrays)**
- 배열은 같은 데이터 타입의 요소들이 연속적으로 저장되는 구조입니다.
  ```c
  int arr[5] = {1, 2, 3, 4, 5}; // 크기 5인 배열 선언 및 초기화
  printf("%d\n", arr[0]);       // 첫 번째 요소 출력
  ```

### 8. **포인터 (Pointers)**
- 포인터는 변수의 메모리 주소를 저장하는 변수입니다.
  ```c
  int x = 10;
  int *p = &x;  // x의 주소를 p에 저장
  printf("%d\n", *p);  // p가 가리키는 값 출력 (x의 값)
  ```

### 9. **함수 (Functions)**
- 함수는 특정 작업을 수행하는 코드 블록입니다.
  ```c
  int add(int a, int b) {
      return a + b;
  }

  int main() {
      int result = add(3, 4);
      printf("Result: %d\n", result);
      return 0;
  }
  ```

### 10. **구조체 (Structures)**
- 구조체는 서로 다른 데이터 타입을 묶어서 하나의 단위로 처리하는 자료형입니다.
  ```c
  struct Person {
      char name[50];
      int age;
  };

  struct Person p1 = {"Alice", 30};
  printf("Name: %s, Age: %d\n", p1.name, p1.age);
  ```

### 11. **파일 입출력 (File I/O)**
- 파일을 열고 데이터를 읽거나 쓸 수 있습니다.
  ```c
  FILE *f = fopen("example.txt", "w");
  fprintf(f, "Hello, file!\n");
  fclose(f);

  FILE *f2 = fopen("example.txt", "r");
  char buffer[100];
  fgets(buffer, 100, f2);
  printf("%s", buffer);
  fclose(f2);
  ```

### 12. **동적 메모리 할당 (Dynamic Memory Allocation)**
- `malloc()`, `calloc()`, `realloc()`, `free()` 등을 사용하여 동적으로 메모리를 할당하고 해제합니다.
  ```c
  int *arr = (int *)malloc(5 * sizeof(int));  // 5개의 int 크기만큼 메모리 할당
  arr[0] = 10;
  free(arr);  // 메모리 해제
  ```

이 외에도 많은 기능과 문법들이 있지만, 위의 내용은 C 언어에서 가장 기본적이고 중요한 부분입니다. C 언어를 잘 활용하려면 이러한 문법을 익히고, 다양한 예제를 풀어보는 것이 중요합니다!