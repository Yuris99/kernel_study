# Bata: Find in /proc

- 문제 링크 · https://sadservers.com/scenario/bata
- 문제 유형 · SadServers
- 제공 구분 · 공통
- 상태 · 시작 전

### **문제 설명**

`/proc/sys` 파일안에 스파이가 비밀번호를 넣어두었다.

파일의 시작은 “secret:” 으로 시작한다. 

“secret:”뒤에 나오는 단어를 저장해서 `/home/admin/secret.txt`에 넣는다.

### **필요한 지식**

리눅스 기초 

### **풀이**

grep -r 을 활용해서 “secret:”문자열을 찾음

##### grep 명령어 옵션

- -i (ignore): 대소문자 구분없이
- -v (invert): 일치하지 않는 줄만
- -n (num): 줄번호와 함께
- -c (count): 줄의 개수만 출력
- -r (recursive): 모든 파일을 확인
- -w (word): 단어 단위로 정확한 경우에만
- -x (regexp): 라인 전체가 패턴과 일치할때만
- -s (no message): 오류메시지 숨김
- -l (files): 파일명만 출력
- -h (nofilename): 파일 이름 생략
