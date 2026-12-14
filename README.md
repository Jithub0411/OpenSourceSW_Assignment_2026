# 오픈소스SW개론 출석특례 대체과제

## 1. 과제 소개

출석특례 학생들을 대상으로 강의에서 배운 내용을 바탕으로 공통 데이터를 처리하고,
그 과정 전체를 GitHub 저장소 하나에 기록해야 함.

기간: 공지일로부터 2026년 12월 14일(월)까지, 마일스톤 5회

Part A:  리눅스 데이터 처리
Part B:  VIM 편집 
Part C:  Docker 이미지
Part D:  Git-GitHub 운영과 문서, 라이선스

주의사항: 하나의 GitHub 저장소에서 작업 과정과 결과를 관리해야 한다.


## 2. 내 파라미터 표

GitHub 숫자 ID: 33188584

| 기호 | 계산 | 결과 | 의미 |
|---|---|---|---|
| S | 33188584 % 10 = 4 | 4 | 서버: srv4, 폴더: d4 |
| H | 33188584 % 24 = 16 | 16 | 분석할 시각: 16시 |
| D | (33188584 % 28) + 1 = 17 | 17 | 분석할 날짜: 9월 17일 |
| E | 33188584 % 4 = 0 | 0 | 파일 확장자: txt |
| G | 33188584 % 5 = 4 | 4 | 분석할 학과: E학과 |
| L | 33188584 % 4 = 0 | 0 | 분석할 라이선스: GPL |
 

## 3. Part A 문제 목록 표: 문제 번호, 스크립트 파일, 결과파일 링크

| 문제 번호 | 스크립트 파일 | 결과 파일 |
|---|---|---|
| A01 | [a01.sh](scripts/a01.sh) | [a01.txt](results/a01.txt) |
| A02 | [a02.sh](scripts/a02.sh) | [a02.txt](results/a02.txt) |
| A03 | [a03.sh](scripts/a03.sh) | [a03.txt](results/a03.txt) |
| A04 | [a04.sh](scripts/a04.sh) | [a04.txt](results/a04.txt) |
| A05 | [a05.sh](scripts/a05.sh) | [a05.txt](results/a05.txt), [srv4_500.log](results/srv4_500.log) |
| A06 | [a06.sh](scripts/a06.sh) | [a06.txt](results/a06.txt) |
| A07 | [a07.sh](scripts/a07.sh) | [a07.txt](results/a07.txt) |
| A08 | [a08.sh](scripts/a08.sh) | [a08.txt](results/a08.txt) |
| A09 | [a09.sh](scripts/a09.sh) | [a09.txt](results/a09.txt) |
| A10 | [a10.sh](scripts/a10.sh) | [a10.txt](results/a10.txt) |
| A11 | [a11.sh](scripts/a11.sh) | [a11.txt](results/a11.txt), [a11.tar](results/a11.tar) |
| A12 | [a12.sh](scripts/a12.sh) | [a12.txt](results/a12.txt) |
| A13 | [a13.sh](scripts/a13.sh) | [a13.txt](results/a13.txt) |
| A14 | [a14.sh](scripts/a14.sh) | [a14.txt](results/a14.txt), [top_ip](top_ip) |

## 4. 실행방법 (코드 블록)

```bash
bash run_all.sh
```

## 5. Docker 이미지 이름

`aia1004/oss_alt:final`


## 6. 적용 라이선스

MIT License
