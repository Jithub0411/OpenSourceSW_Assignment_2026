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


## 4. Git 기록: 브랜치 구성, fast-forward 3-way 병합 커밋, cndeh

## 5. 라이센스 선택 근거

## 6. 막힌 문제와 해결: 3건 이상, 오류 메시지 원문과 해결 방법
