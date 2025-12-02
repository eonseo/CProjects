# pipex

> Unix 파이프와 리다이렉션을 구현하는 시스템 프로그래밍 프로젝트

![Language](https://img.shields.io/badge/Language-C-blue)
![System](https://img.shields.io/badge/System-Unix-orange)

## 📖 프로젝트 소개

쉘의 파이프 기능을 재구현한 프로그램입니다. 두 명령어를 파이프로 연결하고 파일 리다이렉션을 처리합니다.

## ✨ 주요 기능

- **파이프 연결**: 2개 명령어를 파이프로 연결
- **파일 리다이렉션**: 입력/출력 파일 처리
- **프로세스 관리**: fork, exec, wait
- **PATH 검색**: 환경변수에서 명령어 찾기
- **에러 처리**: 파일/명령어 없음, 권한 오류 등

## 🚀 실행 방법

```bash
make
./pipex file1 cmd1 cmd2 file2
```

다음 쉘 명령어와 동일:
```bash
< file1 cmd1 | cmd2 > file2
```

### 예시

```bash
./pipex infile "ls -l" "grep pipex" outfile
# 동일: < infile ls -l | grep pipex > outfile

./pipex input.txt "cat" "wc -l" output.txt
# 동일: < input.txt cat | wc -l > output.txt
```

## 🛠️ 기술 스택

- **언어**: C
- **시스템 콜**: pipe, fork, execve, dup2, wait
- **핵심 개념**: 프로세스 간 통신(IPC), 파일 디스크립터

## 📚 학습 내용

- Unix 파이프 동작 원리
- 프로세스 생성 및 관리 (fork, exec)
- 파일 디스크립터 리다이렉션 (dup2)
- PATH 환경변수 처리
- 프로세스 간 통신 (IPC)

## 🎬 데모 제안

1. **기본 동작**: 쉘 명령어와 출력 비교
2. **에러 처리**: 파일 없음, 명령어 없음, 권한 오류
3. **Valgrind**: 메모리 누수 및 fd 누수 체크

### 비교 테스트

```bash
# 쉘
< file.txt cat | wc -l
# 출력: 10

# pipex
./pipex file.txt "cat" "wc -l" out.txt
cat out.txt
# 출력: 10
```

## 💡 구현 특징

- 정확히 2개 명령어 처리 (argc == 5)
- 모든 파일 디스크립터 정리
- 자식 프로세스 좀비 방지 (wait)
- PATH에서 명령어 검색
- 적절한 에러 처리

---

**pipex - Unix Pipe Implementation**
