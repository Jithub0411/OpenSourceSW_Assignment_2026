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


### A02. srv4 기록의 상태 코드별 건수 출력

#### 1. 사용한 명령어

```bash
grep "srv4" data/access.log | awk '{print $6}' | sort | uniq -c > results/a02.txt
```

- `grep "srv4"`: access.log에서 srv4가 포함된 로그만 추출
- `|`: 앞 명령어의 결과를 다음 명령어로 전달
- `awk '{print $6}'`: 추출된 로그에서 6번째 필드인 상태 코드만 출력
- `sort`: 같은 상태 코드끼리 모이도록 정렬
- `uniq -c`: 연속된 동일 상태 코드가 몇 번 등장하는지 계산
- `> results/a02.txt`: 최종 결과를 results 폴더의 a02.txt 파일에 저장

#### 2. 명령어 조합 이유

`grep`으로 srv4 서버의 로그만 추출한 후, `awk`를 사용하여 6번째 필드인 상태 코드만 출력했습니다.

이후 `sort`로 동일한 상태 코드를 정렬하고, `uniq -c`를 사용하여 각 상태 코드가 등장한 횟수를 계산했습니다.

마지막으로 `>`를 사용하여 계산한 결과를 a02.txt 파일에 저장했습니다.

#### 3. 실행 결과

```text
1482 200
173 301
255 404
90 500
```

- 상태 코드 200: 1,482건
- 상태 코드 301: 173건
- 상태 코드 404: 255건
- 상태 코드 500: 90건


### A03. srv4 서버에 가장 많이 접속한 IP 상위 5개 출력

#### 1. 사용한 명령어

```bash
grep "srv4" data/access.log | awk '{print $3}' | sort | uniq -c | sort -nr | head -n 5 > results/a03.txt
```

- `grep "srv4"`: access.log에서 srv4 서버의 기록만 추출
- `awk '{print $3}'`: 추출된 로그에서 3번째 필드인 IP 주소만 출력
- `sort`: 동일한 IP 주소끼리 모이도록 정렬
- `uniq -c`: 각 IP 주소가 등장한 횟수를 계산
- `sort -nr`: 요청 횟수를 기준으로 숫자가 큰 순서대로 내림차순 정렬
- `head -n 5`: 가장 많이 접속한 IP 주소 상위 5개만 출력
- `> results/a03.txt`: 최종 결과를 results 폴더의 a03.txt 파일에 저장

#### 2. 명령어 조합 이유

`grep`으로 srv4 서버의 기록만 추출한 후, `awk`를 사용하여 3번째 필드인 IP 주소만 출력했습니다.

이후 `sort`로 동일한 IP 주소끼리 정렬하고, `uniq -c`를 사용하여 각 IP 주소의 요청 횟수를 계산했습니다.

계산된 요청 횟수를 `sort -nr`로 내림차순 정렬한 후, `head -n 5`를 사용하여 가장 많이 접속한 IP 주소 상위 5개만 추출했습니다.

마지막으로 `>`를 사용하여 결과를 a03.txt 파일에 저장했습니다.

#### 3. 실행 결과

```text
120 10.14.51.215
99 10.33.36.187
98 10.25.107.10
89 10.33.28.13
77 10.20.190.61
```

- 1위: 10.14.51.215 (120건)
- 2위: 10.33.36.187 (99건)
- 3위: 10.25.107.10 (98건)
- 4위: 10.33.28.13 (89건)
- 5위: 10.20.190.61 (77건)


### A04. 2026년 9월 17일 16시 전체 서버의 요청 수 출력

#### 1. 사용한 명령어

```bash
grep "2026-09-17 16:" data/access.log | wc -l > results/a04.txt
```

- `grep "2026-09-17 16:"`: access.log에서 2026년 9월 17일 16시의 로그만 추출
- `|`: 추출한 결과를 다음 명령어로 전달
- `wc -l`: 추출된 로그의 전체 줄 수를 계산
- `> results/a04.txt`: 계산한 결과를 results 폴더의 a04.txt 파일에 저장

#### 2. 명령어 조합 이유

`grep`을 사용하여 2026년 9월 17일(D:17) 16시(H:16)에 해당하는 로그만 추출했습니다.

이후 `|`를 통해 추출된 결과를 `wc -l`에 전달하여 해당 시간에 전체 서버가 받은 요청 수를 계산했습니다.

마지막으로 `>`를 사용하여 계산한 결과를 a04.txt 파일에 저장했습니다.

#### 3. 실행 결과

```text
33
```

- 2026년 9월 17일 16시 전체 서버의 요청 수: 33건


### A05. srv4 서버의 상태 코드 500 오류 로그 추출

#### 1. 사용한 명령어

```bash
awk '$8 == "srv4" && $6 == 500' data/access.log > results/srv4_500.log

wc -l < results/srv4_500.log > results/a05.txt

tail -n 3 results/srv4_500.log >> results/a05.txt
```

- `awk '$8 == "srv4" && $6 == 500'`: 8번째 필드가 srv4이고, 6번째 필드인 상태 코드가 500인 로그만 추출
- `&&`: 두 조건을 모두 만족하는 로그만 검색
- `> results/srv4_500.log`: 추출한 오류 로그를 srv4_500.log 파일에 저장
- `wc -l`: 추출된 오류 로그의 전체 줄 수를 계산
- `< results/srv4_500.log`: 저장된 오류 로그 파일의 내용을 입력으로 전달
- `> results/a05.txt`: 계산한 오류 로그의 개수를 a05.txt 파일에 저장
- `tail -n 3`: 오류 로그 파일의 마지막 3줄을 출력
- `>> results/a05.txt`: 기존 결과를 유지하면서 마지막 3줄을 추가로 저장

#### 2. 명령어 조합 이유

`awk`를 사용하여 access.log에서 8번째 필드가 srv4이고, 6번째 필드인 상태 코드가 500인 로그만 추출했습니다.

이때 `&&`를 사용하여 두 조건을 모두 만족하는 로그만 검색하고, 추출된 결과를 srv4_500.log 파일에 저장했습니다.

이후 `wc -l`을 사용하여 저장된 오류 로그의 전체 줄 수를 계산하고, 그 결과를 a05.txt 파일에 저장했습니다.

마지막으로 `tail -n 3`을 사용하여 오류 로그의 마지막 3줄을 추출한 후, `>>`를 이용하여 기존 결과 아래에 추가로 저장했습니다.

#### 3. 실행 결과

```text
90
2026-09-27 13:05:18 10.13.123.201 GET /upload 500 727 srv4
2026-09-27 13:18:11 10.20.190.61 GET /board/write 500 865 srv4
2026-09-28 04:52:41 10.19.137.50 POST /index.html 500 234 srv4
```

- srv4 서버의 상태 코드 500 오류 로그: 90건
- 추출된 오류 로그의 마지막 3줄을 함께 출력


### A06. srv4 서버의 전송 바이트 합계와 평균 계산

#### 1. 사용한 명령어

```bash
awk '$8 == "srv4" {sum += $7; count++} END {printf "Total Bytes Transferred: %.0f\nAverage Bytes Transferred: %.2f\n", sum, sum/count}' data/access.log > results/a06.txt
```

- `awk '$8 == "srv4"'`: access.log에서 8번째 필드가 srv4인 로그만 선택
- `sum += $7`: 7번째 필드인 전송 바이트 값을 sum 변수에 계속 더하여 합계를 계산
- `count++`: 조건을 만족하는 로그가 나올 때마다 count 값을 1씩 증가
- `END`: 모든 로그를 처리한 후 최종 결과를 출력
- `printf`: 계산된 합계와 평균을 지정한 형식으로 출력
- `%.0f`: 소수점 없이 정수 형태로 합계를 출력
- `%.2f`: 평균을 소수점 둘째 자리까지 출력
- `\n`: 출력 결과를 줄바꿈
- `sum/count`: 전송 바이트의 합계를 로그 개수로 나누어 평균 계산
- `> results/a06.txt`: 계산한 결과를 results 폴더의 a06.txt 파일에 저장

#### 2. 명령어 조합 이유

`awk`를 사용하여 access.log에서 8번째 필드가 srv4인 로그만 선택했습니다.

이후 `sum += $7`을 사용하여 7번째 필드인 전송 바이트의 합계를 계산하고, `count++`를 통해 해당 로그의 개수를 계산했습니다.

모든 로그를 처리한 후 `END`에서 `sum/count`로 평균을 계산하고, `printf`를 사용하여 합계는 소수점 없이, 평균은 소수점 둘째 자리까지 출력했습니다.

마지막으로 `>`를 사용하여 계산한 결과를 a06.txt 파일에 저장했습니다.

#### 3. 실행 결과

```text
Total Bytes Transferred: 37009120
Average Bytes Transferred: 18504.56
```

- srv4 서버의 총 전송 바이트: 37,009,120바이트
- srv4 서버의 평균 전송 바이트: 18,504.56바이트


### A07. srv4 서버의 처음 10줄에서 서버 이름과 요청 메서드 변경

#### 1. 사용한 명령어

```bash
grep "srv4" data/access.log | head -n 10 | sed 's/srv4/SERVER-4/g; s/GET/get/g' > results/a07.txt
```

- `grep "srv4"`: access.log에서 srv4 서버의 기록만 추출
- `|`: 앞 명령어의 결과를 다음 명령어로 전달
- `head -n 10`: 추출된 로그 중 처음 10줄만 출력
- `sed`: 추출된 로그에서 특정 문자열을 다른 문자열로 변경
- `s/srv4/SERVER-4/g`: srv4 문자열을 SERVER-4로 변경
- `s/GET/get/g`: GET 문자열을 소문자 get으로 변경
- `g`: 한 줄에서 해당 문자열이 여러 번 나타나더라도 모두 변경
- `> results/a07.txt`: 변경된 결과를 results 폴더의 a07.txt 파일에 저장

#### 2. 명령어 조합 이유

`grep`을 사용하여 access.log에서 srv4 서버의 기록만 추출했습니다.

이후 `head -n 10`을 사용하여 추출된 로그 중 처음 10줄만 선택했습니다.

선택한 로그에 `sed`를 적용하여 서버 이름 srv4를 SERVER-4로 변경하고, 요청 메서드 GET을 소문자 get으로 변경했습니다.

이때 `g` 옵션을 사용하여 해당 문자열이 한 줄에 여러 번 나타나더라도 모두 변경되도록 했습니다.

마지막으로 `>`를 사용하여 변경된 결과를 a07.txt 파일에 저장했습니다.

#### 3. 실행 결과

```text
2026-09-01 00:23:26 10.33.36.187 get /api/users 200 35165 SERVER-4
2026-09-01 00:44:39 10.20.190.61 POST /favicon.ico 200 4761 SERVER-4
2026-09-01 00:45:20 10.21.89.153 POST /notice 200 42938 SERVER-4
2026-09-01 00:47:00 10.30.63.165 get /board 200 44744 SERVER-4
2026-09-01 01:33:28 10.31.137.71 POST /index.html 404 208 SERVER-4
2026-09-01 01:38:06 10.14.51.215 get /api/items 200 49711 SERVER-4
2026-09-01 01:43:52 10.29.149.209 get /api/users 301 163 SERVER-4
2026-09-01 01:45:32 10.21.111.145 get /board 200 8551 SERVER-4
2026-09-01 01:49:40 10.31.150.52 get /api/users 301 463 SERVER-4
2026-09-01 01:56:51 10.23.181.67 get /board 200 44118 SERVER-4
```

- srv4 서버의 로그 중 처음 10줄을 추출
- 서버 이름 `srv4`를 `SERVER-4`로 변경
- 요청 메서드 `GET`을 `get`으로 변경
- POST 요청은 변경하지 않고 그대로 유지


### A08. E학과 학생 수, 중간고사 평균 및 최고점 학생 출력

#### 1. 사용한 명령어

**(1) E학과 학생 수 계산**

```bash
grep ',E,' data/scores.csv | wc -l > results/a08.txt
```

- `grep ',E,'`: scores.csv에서 학과가 E인 학생의 기록만 추출
- `|`: 추출한 결과를 다음 명령어로 전달
- `wc -l`: 추출된 학생 기록의 줄 수를 계산
- `> results/a08.txt`: 계산한 결과를 results 폴더의 a08.txt 파일에 저장

**(2) E학과 중간고사 평균 계산**

```bash
grep ',E,' data/scores.csv | awk -F ',' '{sum += $4; count++} END {printf "%.2f\n", sum/count}' >> results/a08.txt
```

- `grep ',E,'`: E학과 학생의 기록만 추출
- `awk -F ','`: 쉼표(,)를 기준으로 각 필드를 구분
- `sum += $4`: 4번째 필드인 중간고사 점수를 모두 더하여 합계를 계산
- `count++`: 학생 기록이 나올 때마다 학생 수를 1씩 증가
- `END`: 모든 학생 기록을 처리한 후 최종 결과를 출력
- `sum/count`: 중간고사 점수의 합계를 학생 수로 나누어 평균 계산
- `printf "%.2f\n"`: 평균을 소수점 둘째 자리까지 출력하고 줄바꿈
- `>> results/a08.txt`: 기존 결과를 유지하면서 평균 점수를 추가로 저장

**(3) E학과 중간고사 최고점 학생 출력**

```bash
grep ',E,' data/scores.csv | sort -t ',' -k4,4nr | head -n 1 | awk -F ',' '{print $2, $4}' >> results/a08.txt
```

- `grep ',E,'`: E학과 학생의 기록만 추출
- `sort -t ','`: 쉼표(,)를 기준으로 필드를 구분하여 정렬
- `-k4,4nr`: 4번째 필드인 중간고사 점수를 숫자 기준 내림차순으로 정렬
- `head -n 1`: 정렬된 결과에서 가장 높은 점수를 받은 학생의 기록 1줄만 추출
- `awk -F ',' '{print $2, $4}'`: 2번째 필드인 학생 이름과 4번째 필드인 중간고사 점수를 출력
- `>> results/a08.txt`: 기존 결과를 유지하면서 학생 이름과 점수를 추가로 저장

#### 2. 명령어 조합 이유

먼저 `grep ',E,'`를 사용하여 scores.csv에서 E학과 학생의 기록만 추출하고, `wc -l`로 해당 학과의 학생 수를 계산했습니다.

중간고사 평균은 `awk -F ','`를 사용하여 쉼표로 구분된 4번째 필드의 점수를 모두 더하고, 학생 수로 나누어 계산했습니다. 이후 `printf`를 통해 평균을 소수점 둘째 자리까지 출력했습니다.

최고점 학생은 `sort -t ',' -k4,4nr`로 중간고사 점수를 높은 순서대로 정렬한 후, `head -n 1`로 첫 번째 기록만 추출했습니다. 마지막으로 `awk`를 사용하여 학생 이름과 점수만 출력했습니다.

각 결과는 `>`와 `>>`를 사용하여 a08.txt 파일에 순서대로 저장했습니다.

#### 3. 실행 결과

```text
105
59.84
woohyun 100
```

- E학과 학생 수: 105명
- E학과 중간고사 평균: 59.84점
- E학과 중간고사 최고점 학생: woohyun (100점)


### A09. E학과 학생 이름의 첫 글자를 대문자로 변경하여 출력

#### 1. 사용한 명령어

```bash
grep ',E,' data/scores.csv | sed 's/^[^,]*,//; s/,.*//; s/^[a-z]/\U&/' > results/a09.txt
```

- `grep ',E,'`: scores.csv에서 E학과 학생의 기록만 추출
- `|`: 추출한 결과를 다음 명령어로 전달
- `sed`: 추출된 기록에서 불필요한 부분을 제거하고 이름의 첫 글자를 대문자로 변경
- `s/^[^,]*,//`: 첫 번째 쉼표까지의 내용을 제거하여 학생 이름이 맨 앞에 오도록 변경
- `s/,.*//`: 이름 뒤에 있는 쉼표부터 나머지 내용을 제거하여 학생 이름만 남김
- `s/^[a-z]/\U&/`: 이름의 첫 번째 소문자를 대문자로 변경
- `> results/a09.txt`: 변경한 결과를 results 폴더의 a09.txt 파일에 저장

#### 2. 명령어 조합 이유

먼저 `grep ',E,'`를 사용하여 scores.csv에서 E학과 학생의 기록만 추출했습니다.

이후 `sed`를 사용하여 첫 번째 쉼표까지의 내용을 제거하고, 이름 뒤에 있는 나머지 필드도 제거하여 학생 이름만 남도록 했습니다.

마지막으로 `s/^[a-z]/\U&/`를 사용하여 이름의 첫 글자만 대문자로 변경했습니다.

이 과정에서 `sort`를 사용하지 않았기 때문에 기존 파일에 기록된 학생들의 순서는 그대로 유지됩니다.

최종 결과는 `>`를 사용하여 a09.txt 파일에 저장했습니다.


### A10. data/files/d4 아래의 .txt 파일 경로와 개수 출력

#### 1. 사용한 명령어

**(1) .txt 파일의 경로를 사전순으로 출력**

```bash
find data/files/d4 -type f -name '*.txt' | sort > results/a10.txt
```

- `find data/files/d4`: data/files/d4 디렉터리와 하위 디렉터리에서 파일을 검색
- `-type f`: 일반 파일만 검색
- `-name '*.txt'`: 확장자가 .txt인 파일만 검색
- `|`: 검색한 결과를 다음 명령어로 전달
- `sort`: 검색된 파일 경로를 사전순으로 정렬
- `> results/a10.txt`: 정렬된 파일 경로를 results 폴더의 a10.txt 파일에 저장

**(2) .txt 파일의 개수 계산**

```bash
find data/files/d4 -type f -name '*.txt' | sort | wc -l >> results/a10.txt
```

- `find data/files/d4 -type f -name '*.txt'`: data/files/d4와 하위 디렉터리에서 확장자가 .txt인 파일만 검색
- `sort`: 검색된 파일 경로를 사전순으로 정렬
- `wc -l`: 검색된 파일 경로의 줄 수를 계산하여 전체 파일 개수를 구함
- `>> results/a10.txt`: 기존 결과를 유지하면서 파일 개수를 추가로 저장

#### 2. 명령어 조합 이유

먼저 `find`를 사용하여 data/files/d4 디렉터리와 하위 디렉터리에서 확장자가 .txt인 파일만 검색했습니다.

이때 `-type f`로 일반 파일만 선택하고, `-name '*.txt'`를 사용하여 .txt 파일만 추출했습니다.

이후 `sort`를 사용하여 검색된 파일 경로를 사전순으로 정렬하고, 그 결과를 a10.txt 파일에 저장했습니다.

다음으로 동일한 조건의 `find` 명령어를 사용하여 .txt 파일을 다시 검색하고, `wc -l`로 검색된 파일 경로의 줄 수를 계산하여 전체 파일 개수를 구했습니다.

마지막으로 `>>`를 사용하여 기존 파일 경로 목록 아래에 전체 파일 개수를 추가로 저장했습니다.

#### 3. 실행 결과

```text
data/files/d4/b/f0070.txt
data/files/d4/b/y/f0075.txt
data/files/d4/f0079.txt
3
```

- 검색된 .txt 파일: 총 3개
- 하위 디렉터리에 위치한 파일까지 모두 검색
- 파일 경로를 사전순으로 정렬한 후 마지막 줄에 전체 개수를 출력


### A11. data/files/d4 디렉터리를 tar 파일로 묶고 목록 출력

#### 1. 사용한 명령어

```bash
tar -cvf results/a11.tar data/files/d4 > results/a11.txt
```

- `tar`: 여러 파일과 디렉터리를 하나의 아카이브 파일로 묶는 명령어
- `-c`: 새로운 tar 아카이브 파일을 생성
- `-v`: 아카이브에 포함되는 파일과 디렉터리의 목록을 출력
- `-f results/a11.tar`: 생성할 아카이브 파일의 이름과 저장 경로를 지정
- `data/files/d4`: 아카이브에 포함할 디렉터리 지정
- `> results/a11.txt`: 출력된 파일 목록을 results 폴더의 a11.txt 파일에 저장

#### 2. 명령어 조합 이유

`tar` 명령어를 사용하여 data/files/d4 디렉터리와 그 하위 파일 및 디렉터리를 하나의 아카이브 파일로 묶었습니다.

이때 `-c` 옵션으로 새로운 아카이브를 생성하고, `-f` 옵션으로 결과 파일의 이름을 results/a11.tar로 지정했습니다.

또한 `-v` 옵션을 사용하여 아카이브에 포함되는 파일과 디렉터리의 목록이 출력되도록 했습니다.

마지막으로 `>`를 사용하여 출력된 목록을 results/a11.txt 파일에 저장했습니다.

#### 3. 실행 결과

- `results/a11.tar`: data/files/d4 디렉터리와 하위 파일들을 묶은 아카이브 파일
- `results/a11.txt`: 아카이브에 포함된 파일과 디렉터리의 목록


### A12. GPL 라이선스 프로젝트 수와 Stars 상위 3개 출력

#### 1. 사용한 명령어

**(1) GPL 라이선스 프로젝트 수 계산**

```bash
grep -c ',GPL,' data/licenses.csv > results/a12.txt
```

- `grep -c ',GPL,'`: licenses.csv에서 GPL 라이선스가 포함된 행의 개수를 계산
- `-c`: 검색 조건과 일치하는 행의 개수만 출력
- `> results/a12.txt`: 계산한 결과를 results 폴더의 a12.txt 파일에 저장

**(2) GPL 라이선스 프로젝트 중 Stars 상위 3개 출력**

```bash
grep ',GPL,' data/licenses.csv | sort -t, -k3,3nr | head -n 3 >> results/a12.txt
```

- `grep ',GPL,'`: licenses.csv에서 GPL 라이선스 프로젝트만 추출
- `|`: 앞 명령어의 결과를 다음 명령어로 전달
- `sort -t,`: 쉼표(,)를 기준으로 필드를 구분하여 정렬
- `-k3,3nr`: 3번째 필드인 Stars를 숫자 기준 내림차순으로 정렬
- `head -n 3`: Stars가 가장 높은 프로젝트 상위 3개만 출력
- `>> results/a12.txt`: 기존 결과를 유지하면서 상위 3개 프로젝트를 추가로 저장

#### 2. 명령어 조합 이유

먼저 `grep -c ',GPL,'`를 사용하여 licenses.csv에서 GPL 라이선스를 사용하는 프로젝트의 전체 개수를 계산했습니다.

이후 `grep ',GPL,'`로 GPL 라이선스 프로젝트만 추출하고, `sort -t, -k3,3nr`를 사용하여 3번째 필드인 Stars를 숫자가 높은 순서대로 정렬했습니다.

정렬된 결과에서 `head -n 3`을 사용하여 Stars가 가장 높은 프로젝트 3개만 추출했습니다.

마지막으로 `>`와 `>>`를 사용하여 GPL 프로젝트 수와 Stars 상위 3개 프로젝트를 a12.txt 파일에 순서대로 저장했습니다.

#### 3. 실행 결과

```text
18
hyperkit,GPL,97353
hyperforge,GPL,87542
echocore,GPL,85442
```

- GPL 라이선스 프로젝트 수: 18개
- Stars 1위: hyperkit (97,353)
- Stars 2위: hyperforge (87,542)
- Stars 3위: echocore (85,442)


### A13. scripts 디렉터리의 모든 .sh 파일 권한 변경

#### 1. 사용한 명령어

**(1) 모든 .sh 파일의 권한을 750으로 변경**

```bash
chmod 750 scripts/*.sh
```

- `chmod`: 파일이나 디렉터리의 접근 권한을 변경
- `750`: 소유자, 그룹, 기타 사용자에게 부여할 권한을 숫자로 지정
  - `7 (rwx)`: 소유자에게 읽기(4), 쓰기(2), 실행(1) 권한 부여
  - `5 (r-x)`: 그룹에 읽기(4), 실행(1) 권한 부여
  - `0 (---)`: 기타 사용자에게 권한을 부여하지 않음
- `scripts/*.sh`: scripts 디렉터리에 있는 모든 .sh 파일을 대상으로 지정

**(2) 변경된 파일 권한 확인 및 결과 저장**

```bash
ls -l scripts > results/a13.txt
```

- `ls`: 디렉터리의 파일 목록을 출력
- `-l`: 파일의 접근 권한, 소유자, 그룹, 크기, 수정 날짜 등을 자세히 출력
- `scripts`: 파일 목록을 확인할 디렉터리 지정
- `> results/a13.txt`: 출력된 결과를 results 폴더의 a13.txt 파일에 저장

#### 2. 명령어 조합 이유

먼저 `chmod 750`을 사용하여 scripts 디렉터리에 있는 모든 .sh 파일의 접근 권한을 변경했습니다.

이때 소유자는 읽기, 쓰기, 실행 권한을 모두 가지도록 7로 설정하고, 그룹은 읽기와 실행만 가능하도록 5로 설정했습니다. 기타 사용자는 접근할 수 없도록 0으로 설정했습니다.

이후 `ls -l scripts`를 사용하여 파일들의 접근 권한이 정상적으로 변경되었는지 확인했습니다.

마지막으로 `>`를 사용하여 파일 목록과 권한 정보를 a13.txt 파일에 저장했습니다.

#### 3. 실행 결과

```text
-rwxr-x--- ... a01.sh
-rwxr-x--- ... a02.sh
-rwxr-x--- ... a03.sh
...
-rwxr-x--- ... a14.sh
```

- scripts 디렉터리의 .sh 파일 14개에 750 권한 적용
- 모든 .sh 파일의 접근 권한이 `-rwxr-x---`로 표시됨
- 권한 정보를 results/a13.txt 파일에 저장


### A14. results/a03.txt를 가리키는 심볼릭 링크 top_ip 생성

#### 1. 사용한 명령어

**(1) 심볼릭 링크 top_ip 생성**

```bash
ln -sfn results/a03.txt top_ip
```

- `ln`: 파일이나 디렉터리를 연결하는 링크를 생성
- `-s`: 원본 파일을 가리키는 심볼릭 링크를 생성
- `-f`: 동일한 이름의 기존 파일이나 링크가 있으면 교체
- `-n`: 대상이 디렉터리를 가리키는 심볼릭 링크일 경우, 디렉터리 내부에 생성하지 않도록 처리
- `results/a03.txt`: 심볼릭 링크가 가리킬 대상 파일
- `top_ip`: 저장소 최상위에 생성할 심볼릭 링크의 이름

**(2) 생성된 심볼릭 링크 확인 및 결과 저장**

```bash
ls -l top_ip > results/a14.txt
```

- `ls -l top_ip`: 생성된 심볼릭 링크의 정보와 연결된 대상 경로를 출력
- `>`: 출력된 결과를 지정한 파일에 저장
- `results/a14.txt`: 심볼릭 링크 정보를 저장할 결과 파일

#### 2. 명령어 조합 이유

먼저 `ln` 명령어의 `-s` 옵션을 사용하여 results/a03.txt 파일을 가리키는 심볼릭 링크 top_ip를 저장소 최상위에 생성했습니다.

처음에는 `ln -s`만 사용했지만, 스크립트를 반복 실행할 경우 이미 top_ip가 존재하여 `File exists` 오류가 발생했습니다.

이를 해결하기 위해 `-f` 옵션을 추가하여 기존 링크가 있으면 교체하도록 하고, `-n` 옵션으로 대상이 디렉터리를 가리키는 심볼릭 링크일 경우 해당 디렉터리 내부에 생성되지 않도록 했습니다.

이후 `ls -l top_ip`를 사용하여 심볼릭 링크가 정상적으로 생성되었는지 확인하고, `>`를 사용하여 결과를 a14.txt 파일에 저장했습니다.

#### 3. 실행 결과

```text
lrwxrwxrwx 1 rog_strix rog_strix 15 Nov 15 16:28 top_ip -> results/a03.txt
```

- `top_ip`: 생성된 심볼릭 링크의 이름
- `-> results/a03.txt`: 심볼릭 링크가 가리키는 대상 파일
- `l`: 파일 권한 표시의 첫 글자로, 심볼릭 링크임을 의미

최종적으로 저장소 최상위에 top_ip 심볼릭 링크가 생성되었으며, results/a03.txt 파일을 정상적으로 가리키는 것을 확인했습니다.


## 2. Part B VIM 편집: 사용한 VIM 명령과 순서

### 1. 원본 파일 복사 및 VIM 실행

```bash
cp data/config.txt results/config_edited.txt
vim results/config_edited.txt
```

- `cp`: 원본 config.txt 파일을 results/config_edited.txt로 복사
- `vim`: 복사한 파일을 VIM 편집기로 실행

**명령어를 사용한 이유**

원본 data/config.txt 파일을 수정하지 않기 위해 `cp` 명령어로 results 폴더에 복사했습니다.

이후 `vim` 명령어를 사용하여 복사한 파일을 열고 편집 작업을 진행했습니다.

편집 과정은 `asciinema`로 녹화하여 recordings/vim.cast 파일에 저장했습니다.

### 2. localhost 문자열 전체 변경

```vim
:%s/localhost/srv4.chosun.local/g
```

- `:%s`: 파일 전체를 대상으로 문자열을 치환
- `localhost`: 변경할 기존 문자열
- `srv4.chosun.local`: 새롭게 변경할 문자열
- `g`: 한 줄에 동일한 문자열이 여러 번 나타나더라도 모두 변경

**명령어를 사용한 이유**

설정 파일 전체에서 localhost 문자열을 srv4.chosun.local로 변경하기 위해 `:%s` 명령어를 사용했습니다.

이때 `g` 옵션을 추가하여 파일에 있는 localhost 문자열이 모두 변경되도록 했습니다.

### 3. 원본 기준 41~50번째 줄에 주석 추가

```vim
:set number
:41
V
9j
:'<,'>norm i#
```

- `:set number`: 파일의 줄 번호를 표시
- `:41`: 41번째 줄로 이동
- `V`: 줄 단위 비주얼 모드로 전환
- `9j`: 현재 줄에서 아래로 9줄 이동하여 총 10줄 선택
- `:'<,'>norm i#`: 선택한 각 줄의 맨 앞에 #을 추가

**명령어를 사용한 이유**

과제에서 지정한 원본 파일의 41번째 줄부터 50번째 줄까지 주석을 추가하기 위해 먼저 `:set number`로 줄 번호를 표시했습니다.

이후 `:41`로 41번째 줄에 이동하고, `V`를 사용하여 줄 단위 비주얼 모드로 전환했습니다.

`9j`를 입력하여 41번째 줄부터 50번째 줄까지 총 10줄을 선택한 후, `:'<,'>norm i#` 명령어를 사용하여 선택한 각 줄의 맨 앞에 공백 없이 #을 추가했습니다.

### 4. DEPRECATED가 포함된 줄 삭제

```vim
/DEPRECATED
dd
n
```

- `/DEPRECATED`: DEPRECATED 문자열이 포함된 줄을 검색
- `dd`: 현재 커서가 위치한 줄을 삭제
- `n`: 다음 검색 결과로 이동

**명령어를 사용한 이유**

설정 파일에서 DEPRECATED 문자열이 포함된 줄을 모두 삭제하기 위해 `/DEPRECATED` 명령어로 해당 문자열을 검색했습니다.

검색된 줄에서 `dd`를 사용하여 줄 전체를 삭제하고, `n`으로 다음 검색 결과를 찾아 같은 작업을 반복했습니다.

이 과정을 통해 DEPRECATED가 포함된 줄 6개를 삭제했습니다.

### 5. 편집 내용 저장 및 종료

```vim
:wq
```

- `:w`: 변경한 내용을 파일에 저장
- `:q`: VIM 편집기를 종료
- `:wq`: 변경한 내용을 저장한 후 VIM 종료

**명령어를 사용한 이유**

모든 편집 작업을 완료한 후 `:wq` 명령어를 사용하여 수정된 내용을 results/config_edited.txt에 저장하고 VIM을 종료했습니다.

### 6. 실행 결과

- 원본 파일: `data/config.txt`
- 수정된 파일: `results/config_edited.txt`
- 녹화 파일: `recordings/vim.cast`
- `localhost` 문자열 전체를 `srv4.chosun.local`로 변경
- 원본 기준 41~50번째 줄에 `#` 추가
- `DEPRECATED`가 포함된 줄 6개 삭제
- 원본 200줄에서 최종 194줄로 변경

**작업 순서**

문자열 전체 변경 → 41~50번째 줄 주석 추가 → DEPRECATED 줄 삭제 → 저장 및 종료

줄을 먼저 삭제하면 원본 기준 41~50번째 줄의 위치가 달라질 수 있으므로, 과제에서 지정한 순서대로 편집을 진행했습니다.


## 3. Part C Docker 이미지: 이미지 이름과 만든 과정

### 1. Docker 작업 과정 녹화 시작

```bash
asciinema rec --stdin recordings/docker.cast
```

- `asciinema rec`: 터미널에서 수행하는 작업 과정을 녹화
- `--stdin`: 명령어 입력 내용까지 함께 기록
- `recordings/docker.cast`: 녹화 내용을 저장할 파일

**명령어를 사용한 이유**

Docker 컨테이너 실행부터 이미지 생성 및 업로드까지의 작업 과정을 기록하기 위해 `asciinema`를 사용했습니다.

`--stdin` 옵션을 추가하여 터미널에 입력하는 명령어도 함께 기록하고, 녹화 결과를 recordings/docker.cast 파일에 저장했습니다.

### 2. Ubuntu 컨테이너 실행

```bash
docker run -it ubuntu:24.04 bash
```

- `docker run`: Docker 이미지를 이용하여 새로운 컨테이너를 생성하고 실행
- `-i`: 사용자의 입력을 받을 수 있도록 설정
- `-t`: 터미널을 할당하여 상호작용할 수 있도록 설정
- `ubuntu:24.04`: 컨테이너 생성에 사용할 Ubuntu 24.04 이미지
- `bash`: 컨테이너 내부에서 Bash 셸 실행

**명령어를 사용한 이유**

Ubuntu 24.04 환경에서 GitHub 저장소를 실행하기 위해 `docker run` 명령어로 새로운 컨테이너를 생성했습니다.

이때 `-it` 옵션을 사용하여 컨테이너 내부에서 직접 명령어를 입력하고 실행할 수 있도록 했습니다.

### 3. 컨테이너 내부 패키지 설치

```bash
apt update
apt install -y git tree
```

- `apt update`: Ubuntu의 패키지 목록을 업데이트
- `apt install`: 필요한 패키지를 설치
- `-y`: 설치 과정에서 나타나는 확인 질문에 자동으로 동의
- `git`: GitHub 저장소를 복제하기 위해 설치
- `tree`: 디렉터리와 파일 구조를 확인하기 위해 설치

**명령어를 사용한 이유**

컨테이너 내부에서 GitHub 저장소를 복제하고 실행 결과를 확인하기 위해 필요한 패키지를 설치했습니다.

먼저 `apt update`로 패키지 목록을 업데이트한 후, `apt install -y git tree`를 사용하여 git과 tree를 설치했습니다.

### 4. GitHub 저장소 복제 및 스크립트 실행

```bash
git clone https://github.com/Jithub0411/OpenSourceSW_Assignment_2026.git

cd OpenSourceSW_Assignment_2026

bash run_all.sh

tree results
```

- `git clone`: GitHub에 업로드한 본인의 저장소를 컨테이너 내부로 복제
- `cd`: 복제한 저장소 디렉터리로 이동
- `bash run_all.sh`: Part A에서 작성한 A01부터 A14까지의 스크립트를 실행
- `tree results`: results 디렉터리의 파일 및 디렉터리 구조를 출력

**명령어를 사용한 이유**

`git clone`을 사용하여 본인의 GitHub 저장소를 컨테이너 내부에 복제했습니다.

이후 `cd`로 저장소 디렉터리에 이동하고, `bash run_all.sh`를 실행하여 Part A의 A01부터 A14까지 작성한 스크립트를 실행했습니다.

마지막으로 `tree results`를 사용하여 실행 결과 파일들이 정상적으로 생성되었는지 확인했습니다.

### 5. 컨테이너 종료 및 이름 확인

```bash
exit

docker ps -a
```

- `exit`: 컨테이너 내부의 Bash 셸을 종료
- `docker ps`: Docker 컨테이너 목록을 출력
- `-a`: 실행 중인 컨테이너뿐 아니라 종료된 컨테이너도 함께 출력

**명령어를 사용한 이유**

컨테이너 내부에서 필요한 작업을 모두 마친 후 `exit`를 사용하여 종료했습니다.

이후 `docker ps -a`를 사용하여 생성했던 컨테이너의 이름을 확인했습니다.

확인된 컨테이너 이름은 `optimistic_goodall`이며, 기반 이미지는 `ubuntu:24.04`입니다.

### 6. Docker 이미지 생성

```bash
docker commit optimistic_goodall aia1004/oss_alt:final
```

- `docker commit`: 컨테이너의 파일 시스템 변경 내용을 새로운 Docker 이미지로 생성
- `optimistic_goodall`: Ubuntu 24.04를 기반으로 생성한 컨테이너 이름
- `aia1004`: Docker Hub 계정 이름
- `oss_alt`: 생성할 Docker 이미지 이름
- `final`: 이미지의 태그

**명령어를 사용한 이유**

GitHub 저장소를 복제하고 스크립트 실행을 완료한 컨테이너의 환경을 이미지로 저장하기 위해 `docker commit`을 사용했습니다.

이때 컨테이너 이름인 `optimistic_goodall`을 지정하고, 생성할 이미지의 이름을 `aia1004/oss_alt:final`로 설정했습니다.

Dockerfile을 작성하는 대신, 실제 작업한 컨테이너를 이미지로 만드는 `docker commit` 방식을 사용했습니다.

### 7. Docker Hub에 이미지 업로드

```bash
docker push aia1004/oss_alt:final
```

- `docker push`: 로컬에서 생성한 Docker 이미지를 Docker Hub에 업로드
- `aia1004/oss_alt:final`: 업로드할 이미지의 이름과 태그

**명령어를 사용한 이유**

생성한 Docker 이미지를 다른 환경에서도 사용할 수 있도록 Docker Hub에 업로드했습니다.

`docker push`를 사용하여 `aia1004/oss_alt:final` 이미지를 업로드하고, Docker Hub에서 이미지가 정상적으로 등록된 것을 확인했습니다.

### 8. 녹화 종료

```bash
exit
```

- `exit`: asciinema 녹화를 종료

**명령어를 사용한 이유**

Docker 이미지 생성 및 업로드까지의 모든 작업을 마친 후 녹화를 종료했습니다.

전체 작업 과정은 `recordings/docker.cast` 파일에 저장했습니다.

### 9. 실행 결과

- **기반 이미지:** `ubuntu:24.04`
- **컨테이너 이름:** `optimistic_goodall`
- **컨테이너 ID:** `ef19d7cd423c`
- **Docker Hub 계정:** `aia1004`
- **Docker 이미지:** `aia1004/oss_alt:final`
- **녹화 파일:** `recordings/docker.cast`
- **GitHub 저장소:** https://github.com/Jithub0411/OpenSourceSW_Assignment_2026
- **Docker Hub:** https://hub.docker.com/r/aia1004/oss_alt

컨테이너 내부에서 GitHub 저장소를 복제하고 `bash run_all.sh`를 실행한 후, `tree results`로 실행 결과를 확인했습니다.

이후 `docker commit`으로 컨테이너를 이미지로 생성하고, `docker push`를 통해 Docker Hub에 업로드했습니다.

최종 이미지 이름은 `aia1004/oss_alt:final`이며, README.md에도 해당 이미지 이름을 추가했습니다.


## 4. Git 기록: 브랜치 구성, fast-forward 3-way 병합 커밋, 충돌 해결 병합 커밋 해시, revert 커밋 해시

### 1. 브랜치 구성 및 Git 기록 확인

#### 사용한 명령어

```bash
git branch -a
git log --oneline --branches --graph
git rev-list --count main
```

- `git branch -a`: 로컬 및 원격 브랜치 목록을 확인
- `git log --oneline`: 커밋 해시와 메시지를 한 줄로 출력
- `--branches`: 브랜치들의 커밋 이력을 확인
- `--graph`: 브랜치의 분기 및 병합 과정을 그래프로 표시
- `git rev-list --count main`: main 브랜치에 포함된 전체 커밋 수를 계산

#### 브랜치 구성

| 브랜치 | 주요 작업 |
|---|---|
| `main` | 최종 결과를 관리하는 기본 브랜치 |
| `part-M2` | A05~A10 스크립트 작성 |
| `part-M3` | A11~A14 및 VIM 편집 작업 |
| `part-M4` | Docker 이미지 생성 및 Git 병합, revert 작업 |
| `part-D-conflict` | 3-way 병합 충돌 실습 |

#### 브랜치 구성 이유

각 마일스톤에서 수행한 작업을 구분하기 위해 별도의 브랜치를 생성했습니다.

main 브랜치를 제외하고 총 4개의 작업 브랜치를 생성했으며, 각 브랜치에서 수행한 작업을 커밋으로 기록했습니다.

### 2. Fast-forward 병합

#### 사용한 명령어

```bash
git switch main
git pull --ff-only origin main
git merge --ff-only part-M4
git push origin main
```

- `git switch main`: 현재 브랜치를 main으로 변경
- `git pull --ff-only origin main`: 원격 main의 최신 내용을 fast-forward 방식으로 반영
- `git merge --ff-only part-M4`: part-M4 브랜치를 main에 fast-forward 방식으로 병합
- `git push origin main`: 병합한 내용을 GitHub에 업로드

#### 명령어를 사용한 이유

M2와 M3 작업을 완료한 후 main 브랜치에 fast-forward 병합을 수행했습니다.

M4 작업을 마친 후에도 `git merge --ff-only part-M4`를 사용하여 작업 내용을 main 브랜치에 병합했습니다.

Fast-forward 병합은 두 브랜치의 이력이 분기되지 않은 경우 별도의 병합 커밋을 생성하지 않고, main 브랜치가 가리키는 커밋 위치를 이동시키는 방식입니다.

M4의 fast-forward 병합 결과, main 브랜치가 `260e32a` 커밋까지 이동한 것을 확인했습니다.

### 3. 3-way 병합을 위한 브랜치 작업

#### 작업 파일

`merge_practice.txt`

3-way 병합 충돌을 발생시키기 위해 part-M4와 part-D-conflict 브랜치에서 같은 파일의 같은 줄을 서로 다르게 수정했습니다.

**part-M4 브랜치의 내용**

```text
merge_target=main_version
```

**part-D-conflict 브랜치의 내용**

```text
merge_target=branch_version
```

#### 주요 커밋

- `c315de7`: merge_practice.txt 파일 생성
- `bea13f1`: part-D-conflict 브랜치에서 branch_version으로 수정
- `a220567`: part-M4 브랜치에서 main_version으로 수정

#### 작업한 이유

두 브랜치에서 같은 파일의 같은 줄을 다르게 수정하여 Git이 자동으로 병합할 수 없는 상황을 만들었습니다.

이후 3-way 병합을 수행하고, 발생한 충돌을 VIM으로 직접 해결하는 과정을 실습했습니다.

### 4. 3-way 병합 충돌 발생 및 VIM으로 해결

#### 녹화 시작

```bash
asciinema rec --stdin --cols 100 --rows 30 recordings/conflict.cast
```

- `asciinema rec`: 터미널에서 수행하는 작업을 녹화
- `--stdin`: 입력한 명령어까지 함께 기록
- `--cols 100`: 녹화 화면의 가로 크기를 100열로 설정
- `--rows 30`: 녹화 화면의 세로 크기를 30행으로 설정
- `recordings/conflict.cast`: 충돌 해결 과정을 저장할 녹화 파일

#### 병합 명령어

```bash
git merge part-D-conflict
git status
cat merge_practice.txt
```

- `git merge part-D-conflict`: part-D-conflict 브랜치를 현재 part-M4 브랜치에 병합
- `git status`: 충돌이 발생한 파일과 현재 Git 상태를 확인
- `cat merge_practice.txt`: 충돌이 발생한 파일의 내용을 출력

#### 발생한 충돌 메시지

```text
Auto-merging merge_practice.txt
CONFLICT (content): Merge conflict in merge_practice.txt
Automatic merge failed; fix conflicts and then commit the result.
```

#### 충돌이 발생한 파일 내용

```text
<<<<<<< HEAD
merge_target=main_version
=======
merge_target=branch_version
>>>>>>> part-D-conflict
```

- `<<<<<<< HEAD`: 현재 브랜치의 변경 내용
- `=======`: 두 브랜치의 변경 내용을 구분
- `>>>>>>> part-D-conflict`: 병합하려는 브랜치의 변경 내용

#### VIM으로 충돌 해결

```bash
vim -Nu NONE merge_practice.txt
```

- `vim`: 충돌이 발생한 파일을 VIM 편집기로 실행
- `-Nu NONE`: 사용자 VIM 설정을 불러오지 않고 실행

VIM을 사용하여 충돌 마커와 사용하지 않을 내용을 삭제한 후, 다음 내용만 남기도록 수정했습니다.

```text
merge_target=main_version
```

수정을 완료한 후 `:wq` 명령어를 사용하여 저장하고 VIM을 종료했습니다.

#### 충돌 해결 후 커밋

```bash
git add merge_practice.txt
git commit -m "feat: Part D 3-way 병합 충돌 해결"
git log --oneline --branches --graph
```

- `git add`: 충돌 해결이 완료된 파일을 스테이징
- `git commit`: 충돌 해결 내용을 병합 커밋으로 기록
- `git log --oneline --branches --graph`: 병합 결과를 그래프로 확인

#### 3-way 병합 및 충돌 해결 커밋 해시

```text
f059be6
```

`f059be6`은 두 개의 부모 커밋을 가지는 3-way 병합 커밋으로, VIM에서 충돌을 해결한 내용이 포함되어 있습니다.

전체 충돌 해결 과정은 `recordings/conflict.cast` 파일에 저장했습니다.

### 5. Git revert 작업

#### 사용한 명령어

```bash
printf '%s\n' 'revert practice' > revert-practice.txt

git add revert-practice.txt

git commit -m "feat: Part D revert 실습 파일 추가"

git revert --no-edit HEAD
```

- `printf`: revert 실습 파일에 문자열을 작성
- `> revert-practice.txt`: 출력한 문자열을 파일에 저장
- `git add`: 생성한 파일을 스테이징
- `git commit`: 파일 추가 내용을 커밋으로 기록
- `git revert`: 기존 커밋의 변경 사항을 취소하는 새로운 커밋을 생성
- `--no-edit`: 자동 생성된 revert 커밋 메시지를 그대로 사용
- `HEAD`: 현재 브랜치의 가장 최근 커밋

#### 명령어를 사용한 이유

Git의 revert 기능을 확인하기 위해 revert-practice.txt 파일을 생성하고 커밋했습니다.

이후 `git revert --no-edit HEAD`를 실행하여 직전에 생성한 커밋의 변경 사항을 되돌렸습니다.

`git revert`는 기존 커밋을 삭제하는 것이 아니라 변경 사항을 취소하는 새로운 커밋을 생성하므로 이전 작업 이력을 유지할 수 있습니다.

#### Revert 관련 커밋

- 파일 추가 커밋: `1695b1c`
- Revert 커밋: `260e32a`

#### 자동 생성된 Revert 커밋 메시지

```text
Revert "feat: Part D revert 실습 파일 추가"
```

revert 이후 실습 파일은 제거되었지만, 파일 추가 커밋과 revert 커밋은 Git 기록에 모두 남아 있습니다.

### 6. 최종 Git 기록 확인

#### 사용한 명령어

```bash
git switch main
git status
git rev-list --count main
git log -3 --oneline
```

- `git switch main`: 기본 브랜치인 main으로 이동
- `git status`: 현재 작업 상태를 확인
- `git rev-list --count main`: main 브랜치의 전체 커밋 수를 확인
- `git log -3 --oneline`: 최근 커밋 3개를 확인

#### 주요 커밋

| 구분 | 커밋 해시 |
|---|---|
| 3-way 병합 및 VIM 충돌 해결 | `f059be6` |
| Revert 실습 파일 추가 | `1695b1c` |
| Revert 실행 | `260e32a` |
| README 수정 | `3e17f4c` |

#### 확인 결과

- M4 작업 및 README 수정 완료 후 main 브랜치의 커밋 수: 33개
- 이후 REPORT.md 작성 및 수정 과정에서 추가 커밋 수행
- 최종 저장소의 커밋 수 30개 이상 조건 충족
- 생성한 작업 브랜치: 4개
- Fast-forward 병합 수행 완료
- 3-way 병합 및 VIM 충돌 해결 완료
- 3-way 병합 커밋 해시: `f059be6`
- Revert 커밋 해시: `260e32a`
- 충돌 해결 과정은 `recordings/conflict.cast`에 저장
- `git push --force`를 사용하지 않고 작업 완료

## 5. 라이센스 선택 근거

### 1. 라이선스 비교

| 라이선스 | 코드 공개 의무 | 동일 라이선스 적용 | 상업적 이용 |
|---|---|---|---|
| GPL | 있음 | 필요 | 가능 |
| BSD | 없음 | 필요 없음 | 가능 |
| MIT | 없음 | 필요 없음 | 가능 |
| Apache | 없음 | 필요 없음 | 가능 |

### 2. MIT 라이선스를 선택한 이유

이번 대체과제는 리눅스 셸 스크립트 작성과 Git, Docker 실습 과정을 GitHub 저장소에 기록하고 제출하는 것이 주요 목적입니다.

라이선스를 선택할 때 가장 중요하게 고려한 기준은 코드 공개 의무와 동일 라이선스 적용 여부였습니다.

GPL은 해당 라이선스가 적용되는 프로그램을 수정하거나 결합하여 배포할 경우 소스코드 제공과 동일 라이선스 유지 의무가 발생할 수 있습니다. 하지만 이번 프로젝트는 A01~A14의 셸 스크립트와 개인 실습 기록을 중심으로 구성되어 있어, 수정된 프로그램의 소스코드 공개나 동일 라이선스 적용까지 할 필요는 없다고 판단하여 GPL 라이선스는 제외하였습니다.

BSD와 Apache 역시 코드 공개 및 동일 라이선스 적용 의무가 없다는 점에서는 MIT와 비슷하여 선택하기가 힘들었습니다. 다만 조사해본 결과 BSD 3-Clause는 원저작자의 이름을 허락 없이 제품 홍보에 사용하는 것을 금지하며, Apache 2.0은 수정한 파일의 변경 사실 표시와 특허 사용 권한에 관한 규정을 포함하고 있었습니다.

반면 MIT는 기존 저작권 표시와 라이선스 고지를 유지하는 등 비교적 간단한 조건으로 적용할 수 있다는 차이가 있었습니다.

또한 네 가지 라이선스 모두 상업적 이용을 허용하지만, 이번 프로젝트는 상업적 활용이 아닌 과제 수행과 학습 과정의 기록이 목적이므로 상업적 이용 여부는 주요 선택 기준으로 고려하지 않았습니다.

따라서 **코드 공개 및 동일 라이선스 적용을 강제하지 않고, 라이선스 조건도 비교적 간단하다는 점**을 고려하여 MIT 라이선스를 선택했습니다.


## 6. 막힌 문제와 해결: 3건 이상, 오류 메시지 원문과 해결 방법

### 1. git add 후 파일을 다시 수정하는 방법

#### 발생한 문제

A10 스크립트와 결과 파일을 `git add`로 추가한 후, 파일을 다시 수정하려고 했습니다.

#### 사용한 명령어

```bash
git restore --staged scripts/a10.sh results/a10.txt
```

- `git restore --staged`: 파일을 스테이징 영역에서 제외
- 스테이징을 취소해도 실제 파일의 내용은 삭제되지 않음

#### 해결 방법 및 결과

`git restore --staged`를 사용하여 스테이징을 취소했습니다.

이후 파일을 수정하고 다시 `git add`를 실행하여 변경 내용을 추가했습니다.

파일은 스테이징된 상태에서도 수정할 수 있지만, 수정한 내용을 커밋에 포함하려면 다시 `git add`해야 한다는 점을 이해했습니다.

### 2. Fast-forward 병합 여부를 확인하는 방법

#### 막혔던 부분

M2 작업을 main 브랜치에 병합한 후, 실제로 Fast-forward 방식으로 병합되었는지 확인하는 방법을 몰랐습니다.

#### 사용한 명령어

```bash
git switch main
git merge --ff-only part-m2
```

- `git switch main`: main 브랜치로 이동
- `git merge --ff-only`: Fast-forward 방식으로만 병합하도록 지정

#### 당시 확인한 출력

```text
Updating 232281d..2e864e5
Fast-forward
```

#### 해결 방법 및 결과

병합 과정에서 출력된 `Fast-forward` 메시지와 Git 커밋 이력을 확인했습니다.

Fast-forward 병합은 별도의 병합 커밋을 생성하지 않고, main 브랜치가 가리키는 커밋 위치를 앞으로 이동시키는 방식이라는 것을 이해했습니다.

### 3. part-m2와 part-M2 브랜치가 함께 표시되는 문제

#### 발생한 문제

M2 작업을 진행하면서 기존 브랜치 이름인 `part-m2`를 `part-M2`로 변경하려고 했습니다.

하지만 변경된 브랜치를 GitHub에 Push한 후에도 기존 `part-m2`와 새로운 `part-M2` 브랜치가 함께 표시되는 문제가 발생했습니다.

#### 원인

변경된 이름으로 Push하더라도 GitHub에 남아 있는 기존 원격 브랜치는 자동으로 삭제되지 않는다는 것을 확인했습니다.

#### 해결 방법

브랜치 이름을 변경하고 기존 원격 브랜치를 정리하기 위해 다음 명령어를 확인했습니다.

```bash
git branch -m part-m2 part-M2
git push -u origin part-M2
git push origin --delete part-m2
```

- `git branch -m part-m2 part-M2`: 로컬 브랜치 이름을 part-m2에서 part-M2로 변경
- `git push -u origin part-M2`: 변경한 브랜치를 GitHub에 Push하고 원격 추적 브랜치를 설정
- `git push origin --delete part-m2`: GitHub에 남아 있는 기존 part-m2 원격 브랜치를 삭제

#### 확인 결과

브랜치의 대소문자 변경과 원격 브랜치 삭제는 별도의 작업이라는 것을 이해했습니다.

새로운 브랜치를 Push하는 것만으로 기존 브랜치가 삭제되지 않기 때문에, 기존 원격 브랜치를 삭제하려면 `git push origin --delete` 명령어를 사용해야 한다는 것을 확인했습니다.

### 4. GitHub Push 인증 문제

#### 발생한 문제

GitHub에 작업 내용을 Push하는 과정에서 인증 관련 오류가 발생했습니다.

#### 당시 확인한 오류 문구

```text
Invalid username or token
```

#### 원인 및 해결 과정

push를 할 때 username 부분은 괜찮았으나, token 입력부분에서 계속해서 오류가 발생

GitHub에 Push할 때 필요한 인증이 정상적으로 완료되지 않아 발생한 문제였습니다.

token을 입력할 때는 입력창에 값이 보이지 않아 새로 token을 발급받아 해결했습니다.

### 5. data/license.csv 파일을 찾을 수 없는 문제

#### 발생한 문제

과제 데이터 파일을 확인하는 과정에서 파일 이름을 잘못 입력하여 파일을 찾을 수 없었습니다.

#### 오류가 발생한 명령어

```bash
ls -l data/license.csv data/config.txt
```

#### 오류 메시지 핵심 부분

```text
cannot access 'data/license.csv': No such file or directory
```

#### 원인
오류의 원인을 잘못된 파일 입력이라는 것을 인지하지 못하고 다른 방향으로만 생각하다가

문제를 해결하는데 시간이 많이 걸렸습니다. 

실제 파일 이름은 `license.csv`가 아니라 `licenses.csv`였기 때문에 오류가 발생했습니다.

#### 해결 명령어

```bash
ls -l data/licenses.csv data/config.txt
```

#### 해결 결과

파일 이름을 `license`가 아닌 `licenses`로 수정했습니다.

수정한 명령어를 실행하여 파일 정보가 정상적으로 출력되는 것을 확인했습니다.

해당 오류를 경험한 이후로는 과제 수행마다 파일 이름 확인 및 명령어 및 결과값을 꼼꼼히 확인하였습니다. 

### 6. chmod 750의 숫자 개념 이해

#### 막혔던 부분

A13에서 사용한 `chmod 750`의 숫자가 실제 파일 권한과 어떻게 연결되는지 이해하는 데 어려움이 있었습니다.

#### 사용한 명령어

```bash
chmod 750 scripts/*.sh
```

#### 해결 방법

리눅스 파일 권한의 숫자는 다음과 같이 구성됨을 확인하였습니다.

- `4`: 읽기(r)
- `2`: 쓰기(w)
- `1`: 실행(x)

따라서 750을 다음과 같이 이해하였습니다.

- `7 (4+2+1)`: 소유자에게 읽기, 쓰기, 실행 권한 부여
- `5 (4+1)`: 그룹에 읽기, 실행 권한 부여
- `0`: 기타 사용자에게 권한을 부여하지 않음

#### 확인 결과

```text
-rwxr-x---
```
```text
- | rwx | r-x | ---
``` 
- `-`: 파일 종류
- `rwx`: 소유자
- `r-x`: 그룹
- `---`: 기타 사용자 

`chmod 750`을 적용한 후 `ls -l`에서 권한이 위와 같이 표시되는 것을 확인했습니다.

### 7. A14를 두 번 실행했을 때 File exists 오류 발생

#### 발생한 문제

A14에서 심볼릭 링크를 생성한 후 같은 스크립트를 다시 실행했을 때 오류가 발생했습니다.

#### 기존 명령어

```bash
ln -s results/a03.txt top_ip
```

#### 오류 메시지

```text
ln: failed to create symbolic link 'top_ip': File exists
```

#### 원인

첫 번째 실행에서 `top_ip` 심볼릭 링크가 이미 생성되었기 때문에 두 번째 실행에서 같은 이름의 링크를 다시 생성할 수 없었습니다.

#### 수정한 명령어

```bash
ln -sfn results/a03.txt top_ip
```

- `-s`: 심볼릭 링크 생성
- `-f`: 기존 파일이나 링크가 있으면 교체
- `-n`: 디렉터리를 가리키는 심볼릭 링크를 디렉터리 자체로 처리

#### 해결 방법 및 결과

기존 `ln -s` 명령어를 `ln -sfn`으로 수정했습니다.

이후 `bash scripts/a14.sh`를 연속 두 번 실행했으며, 두 번 모두 오류가 발생하지 않았습니다.

`ls -l top_ip`를 통해 심볼릭 링크가 `results/a03.txt`를 정상적으로 가리키는 것도 확인했습니다.

### 8. VIM에서 Pattern not found 메시지가 나타난 문제

#### 발생한 문제

Part B에서 `DEPRECATED`가 포함된 줄을 삭제하기 위해 검색과 삭제를 반복하던 중 `Pattern not found` 메시지가 표시되었습니다.

#### 사용한 VIM 명령어

```vim
/DEPRECATED
dd
n
```

- `/DEPRECATED`: 해당 문자열 검색
- `dd`: 현재 줄 삭제
- `n`: 다음 검색 결과로 이동

#### 표시된 메시지

```text
Pattern not found
```

#### 원인 및 해결 방법

삭제 작업을 진행하는 과정에서 검색하려는 문자열을 찾지 못해 해당 메시지가 표시되었습니다.

검색할 문자열이 모두 삭제된 것인지, 다른 줄을 실수로 삭제한 것은 아닌지 확인하기 위해 편집 결과를 다시 검증했습니다.

#### 검증 결과

- 최종 파일 줄 수: 194줄
- `DEPRECATED`가 포함된 줄: 0개
- `localhost` 문자열: 0개
- `srv4.chosun.local` 문자열: 22개
- 원본 41~50번째 줄에 주석 처리 완료

최종적으로 파일이 과제의 편집 조건을 만족하는 것을 확인하여 추가 수정 없이 작업을 마쳤습니다.

### 9. WSL에서 Docker 명령어가 인식되지 않는 문제

#### 발생한 문제

Ubuntu WSL 환경에서 Docker 명령어를 실행하려고 했으나, Docker 명령어를 찾을 수 없다는 메시지가 나타났습니다.

#### 오류 메시지

```text
The command 'docker' could not be found in this WSL 2 distro.
We recommend to activate the WSL integration in Docker Desktop settings.
```

#### 원인 및 해결 방법

명령어 입력 오류이거나 docker나 Ubuntu WSL 설정 문제로 인지해 문제를 해결을 못하고 있었는데

"We recommend to activate the WSL integration in Docker Desktop settings." 를 보고

Docker Desktop을 설치한 상태였지만, 당시 Docker 엔진이 실행되지 않은 상태였다는 것을 알았습니다.

WSL에서 Docker를 이용하려고 할 때 Docker Desktop을 실행하고 `Start` 버튼을 눌러 Docker 엔진을 시작해줘야 한다는 것을 이해했습니다

#### 확인 명령어

```bash
docker version
```

### 10. conflict.cast 재생 시 VIM 화면이 깨지는 문제

#### 발생한 문제

Part D에서 Git 3-way 병합 충돌을 VIM으로 해결하고 `asciinema`로 녹화했습니다.

하지만 `conflict.cast`를 재생했을 때 VIM의 글자와 상태 표시줄이 깨져 정상적으로 확인하기 어려운 문제가 발생했습니다.

#### 문제 확인 과정

```bash
asciinema play recordings/conflict.cast
```

처음 녹화한 파일의 터미널 크기는 약 211열 × 55행이었습니다.

터미널 창의 크기를 변경하거나 Windows Terminal에서 다시 재생해도 같은 문제가 발생했습니다.

#### 해결 방법

처음 생성한 3-way 병합 커밋은 아직 GitHub에 Push하지 않은 상태였으므로, 기존 병합 작업을 다시 수행하기로 했습니다.

먼저 다음 명령어를 사용하여 병합 이전 커밋인 `a220567`로 돌아갔습니다.

```bash
git reset --soft a220567
```

- `git reset`: 현재 브랜치가 가리키는 커밋 위치를 변경
- `--soft`: 작업 파일과 스테이징 영역을 유지하면서 HEAD 위치만 변경
- `a220567`: 처음 병합하기 이전의 part-M4 커밋

이후 병합을 다시 시도하는 과정에서 `unmerged files` 오류가 발생하여 `git merge --abort`로 미완료 병합을 취소했습니다.

작업 상태를 확인한 뒤, 녹화 화면 크기를 고정하고 VIM 설정을 불러오지 않는 방식으로 병합 작업을 다시 진행했습니다.

```bash
asciinema rec --stdin --cols 100 --rows 30 recordings/conflict.cast
```

```bash
git merge part-D-conflict
vim -Nu NONE merge_practice.txt
```

- `--cols 100`: 녹화 화면의 가로 크기를 100열로 지정
- `--rows 30`: 녹화 화면의 세로 크기를 30행으로 지정
- `vim -Nu NONE`: 사용자 VIM 설정을 불러오지 않고 실행

VIM에서 충돌을 해결한 후 파일을 저장하고 병합 커밋을 다시 생성했습니다.

#### 해결 결과

새로운 녹화 파일을 재생했을 때 VIM 편집 화면이 정상적으로 표시되는 것을 확인했습니다.

이후 최종 3-way 병합 및 충돌 해결 커밋인 `f059be6`을 생성하고 GitHub에 Push했습니다.

정확한 화면 깨짐 원인은 확정하지 못했지만, 병합 이전 커밋으로 돌아간 후 녹화 환경을 변경하고 전체 과정을 다시 수행하여 문제를 해결했습니다.

### 11. 3-way 병합 재시도 중 unmerged files 오류 발생

#### 발생한 문제

VIM 녹화 문제를 해결하기 위해 3-way 병합 작업을 다시 수행하던 중 Git 병합 오류가 발생했습니다.

#### 실행한 명령어

```bash
git merge part-D-conflict
```

#### 오류 메시지

```text
error: Merging is not possible because you have unmerged files.
fatal: Exiting because of an unresolved conflict.
```

#### 원인

이전 병합 작업의 충돌 미해결 상태가 남아 있어 Git이 새로운 병합을 진행할 수 없었습니다.

#### 해결 명령어

```bash
git merge --abort
git status
git log -1 --oneline
```

- `git merge --abort`: 진행 중인 병합을 취소
- `git status`: 현재 브랜치와 작업 상태 확인
- `git log -1 --oneline`: 현재 커밋 확인

#### 해결 결과

`git merge --abort`를 사용하여 진행 중이던 병합을 취소했습니다.

이후 `git status`에서 작업 상태가 깨끗한 것을 확인하고, `git log -1 --oneline`으로 병합 이전 커밋인 `a220567`로 돌아온 것을 확인했습니다.

그다음 3-way 병합을 다시 수행하고 VIM으로 충돌을 해결하여 최종 병합 커밋 `f059be6`을 생성했습니다.
