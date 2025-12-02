# ft_printf

> printf 함수를 재구현한 가변 인자 함수 프로젝트

![Language](https://img.shields.io/badge/Language-C-blue)

## 📖 프로젝트 소개

C 표준 라이브러리의 `printf` 함수를 재구현한 프로젝트입니다. 가변 인자를 처리하고 다양한 포맷을 파싱하여 출력합니다.

## ✨ 지원 포맷

| 포맷 | 설명 | 예시 |
|-----|------|------|
| `%c` | 문자 | `'A'` → `A` |
| `%s` | 문자열 | `"Hello"` → `Hello` |
| `%p` | 포인터 주소 | `0x7fff5fbff8ac` |
| `%d` / `%i` | 10진수 정수 | `42`, `-123` |
| `%u` | 부호 없는 정수 | `4294967295` |
| `%x` | 소문자 16진수 | `255` → `ff` |
| `%X` | 대문자 16진수 | `255` → `FF` |
| `%%` | % 문자 | `%` |

## 🚀 사용 방법

```bash
make
```

### 사용 예시

```c
#include "ft_printf.h"

ft_printf("String: %s\n", "Hello");
ft_printf("Number: %d\n", 42);
ft_printf("Hex: %x\n", 255);
ft_printf("Pointer: %p\n", &var);
```

## 🛠️ 기술 스택

- **언어**: C
- **함수**: `write` 시스템 콜만 사용
- **핵심 개념**: 가변 인자, 포맷 파싱, 진법 변환

## 📚 학습 내용

- 가변 인자 함수 (`va_list`, `va_start`, `va_arg`, `va_end`)
- 포맷 문자열 파싱
- 진법 변환 (10진수, 16진수)
- 재귀 활용

## 💡 특징

- `write()` 시스템 콜만 사용
- 출력된 문자 수 반환
- NULL 포인터 처리: `(null)`, `(nil)`
- 메모리 누수 0

---

**ft_printf - Custom Printf Implementation**
