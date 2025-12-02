# libft

> C 표준 라이브러리를 직접 구현한 기초 라이브러리

![Language](https://img.shields.io/badge/Language-C-blue)

## 📖 프로젝트 소개

C 표준 라이브러리의 주요 함수들을 직접 구현한 프로젝트입니다. 이후 모든 프로젝트에서 사용할 수 있는 개인 라이브러리입니다.

## ✨ 구현 함수

### 문자 검사 (5개)
`isalpha`, `isdigit`, `isalnum`, `isascii`, `isprint`

### 문자열 처리 (11개)
`strlen`, `strlcpy`, `strlcat`, `strchr`, `strrchr`, `strncmp`, `strnstr`, `strdup`, `substr`, `strjoin`, `strtrim`, `split`

### 메모리 관리 (6개)
`memset`, `bzero`, `memcpy`, `memmove`, `memchr`, `memcmp`, `calloc`

### 변환 (4개)
`toupper`, `tolower`, `atoi`, `itoa`

### 출력 (4개)
`putchar_fd`, `putstr_fd`, `putendl_fd`, `putnbr_fd`

### 함수형 (2개)
`strmapi`, `striteri`

### 링크드 리스트 (9개)
`lstnew`, `lstadd_front`, `lstadd_back`, `lstsize`, `lstlast`, `lstdelone`, `lstclear`, `lstiter`, `lstmap`

## 🚀 사용 방법

```bash
make        # libft.a 생성
make bonus  # 보너스 포함
```

### 사용 예시

```c
#include "libft.h"

char *str = ft_strdup("Hello");
char **words = ft_split("a b c", ' ');
char *num = ft_itoa(42);
```

## 🛠️ 기술 스택

- **언어**: C
- **빌드**: Makefile
- **핵심 개념**: 메모리 관리, 문자열 처리, 자료구조

## 📚 학습 내용

- C 표준 라이브러리 함수의 동작 원리
- 동적 메모리 할당 및 관리
- 링크드 리스트 구현
- Makefile 작성

## 💡 특징

- 메모리 누수 0 (Valgrind 검증)
- 모든 함수 Norminette 준수
- NULL 예외 처리
- 버퍼 오버플로우 방지

---

**libft - C Standard Library Implementation**
