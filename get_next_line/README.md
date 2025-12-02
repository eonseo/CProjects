# get_next_line

> 파일에서 한 줄씩 읽어오는 함수 구현

![Language](https://img.shields.io/badge/Language-C-blue)

## 📖 프로젝트 소개

파일 디스크립터로부터 개행 문자(`\n`)까지 한 줄씩 읽어오는 함수를 구현한 프로젝트입니다. 정적 변수와 버퍼를 활용합니다.

## ✨ 주요 기능

- **한 줄씩 읽기**: 개행 문자까지 읽어서 반환
- **정적 변수**: 함수 호출 간 상태 유지
- **버퍼 관리**: `BUFFER_SIZE`만큼 읽어서 처리
- **다중 FD**: 여러 파일을 동시에 읽기 가능 (bonus)

## 🚀 사용 방법

```bash
# 컴파일 시 BUFFER_SIZE 지정
gcc -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c
```

### 사용 예시

```c
#include "get_next_line.h"

int fd = open("file.txt", O_RDONLY);
char *line;

while ((line = get_next_line(fd)) != NULL)
{
    printf("%s", line);
    free(line);  // 메모리 해제 필수
}
close(fd);
```

## 🛠️ 기술 스택

- **언어**: C
- **시스템 콜**: `read`
- **핵심 개념**: 정적 변수, 버퍼 관리, 파일 I/O

## 📚 학습 내용

- 정적 변수(static variable)의 활용
- 버퍼를 이용한 효율적인 파일 읽기
- 파일 디스크립터 관리
- 동적 메모리 관리

## 💡 특징

### Mandatory
- 단일 파일 디스크립터 지원
- 정적 변수 `backup`에 남은 데이터 저장

### Bonus
- 다중 파일 디스크립터 지원
- 각 fd마다 독립적인 static 변수

---

**get_next_line - File Reading Function**
