## 1. Part A 풀이: 문제별로 사용한 명령어와 그렇게 조합한 이유

### A01. access.log 로그 개수 분석

#### 1. access.log 전체 줄 수

```bash
wc -l < data/access.log > results/a01.txt
```

- `wc -l`: 로그 파일의 전체 줄 수를 계산
- `< data/access.log`: access.log 파일의 내용을 입력으로 전달
- `> results/a01.txt`: 계산한 결과를 results 폴더의 a01.txt 파일에 저장

#### 2. srv4 줄 수

```bash
grep "srv4" data/access.log | wc -l >> results/a01.txt
```

- `grep "srv4"`: 특정 서버인 srv4의 요청만 추출
- `|`: 추출한 결과를 다음 명령어로 전달
- `wc -l`: 전달받은 결과의 줄 수를 계산
- `>> results/a01.txt`: 기존 결과를 유지하면서 계산한 결과를 추가로 저장

#### 3. srv4 중 POST 요청 수

```bash
grep "srv4" data/access.log | grep "POST" | wc -l >> results/a01.txt
```

- `grep "srv4"`: access.log에서 srv4 문자열이 포함된 로그를 검색
- `grep "POST"`: 검색된 로그 중 POST 요청만 추출
- `wc -l`: 최종적으로 추출된 POST 요청의 개수를 계산
- `>> results/a01.txt`: 기존 결과를 유지하면서 계산한 결과를 추가로 저장

#### 4. 실행 결과

```text
20000
2000
398
```

- 전체 로그 수: 20,000개
- srv4 로그 수: 2,000개
- srv4의 POST 요청 수: 398개 


## 2. Part B VIM 편집: 사용한 VIM 명령과 순서

## 3. Part C Docker 이미지: 이미지 이름과 만든 과정

## 4. Git 기록: 브랜치 구성, fast-forward 3-way 병합 커밋, cndeh

## 5. 라이센스 선택 근거

## 6. 막힌 문제와 해결: 3건 이상, 오류 메시지 원문과 해결 방법
