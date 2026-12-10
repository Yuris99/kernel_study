# 파일 권한과 소유권

- 문제 유형 · 리눅스마스터

> 💡
> 리눅스마스터 1급 실기를 기준으로 한 주제입니다. 배울 명령어를 먼저 익히고, 연습 자료로 손에 익힌 뒤, 마지막에 SadServers 문제로 실제 상황에 적용해 봅니다.

### **1. 주제**

**파일 권한과 소유권** · 리눅스 시스템 관리 > 일반 운영 관리 > 파일 시스템 관리

지난 주제에서 만든 계정과 그룹이 실제로 쓰이는 곳이 **파일 권한**입니다. 리눅스의 모든 파일과 디렉토리는 **소유자**, **그룹**, **권한**을 가지고 있고, 커널은 파일에 접근할 때마다 이 세 가지로 허용 여부를 판단합니다. 이번 주제에서는 권한을 읽고, 바꾸고, 기본값을 정하는 법과 특수 권한을 익힙니다.

**목표**

- `ls -l`의 권한 문자열을 읽고 숫자 표기와 서로 바꿀 수 있다.
- `chmod`, `chown`, `chgrp`로 조건에 맞는 권한과 소유권을 설정할 수 있다.
- `umask` 값으로 새 파일·디렉토리의 기본 권한을 계산할 수 있다.
- SetUID, SetGID, Sticky Bit의 의미를 설명하고 설정할 수 있다.

### **2. 배울 명령어**

#### **먼저 알아야 할 개념**

**권한 문자열 읽기**

```
$ ls -l report.sh
-rwxr-x--- 1 kaits study 120 Nov 23 10:00 report.sh
│└┬┘└┬┘└┬┘   └─┬─┘ └─┬─┘
│ │  │  │      │     그룹 소유자
│ │  │  │      소유자
│ │  │  기타 사용자(other) 권한
│ │  그룹(group) 권한
│ 소유자(user) 권한
파일 종류
```

| 첫 글자 | 종류 |
| --- | --- |
| `-` | 일반 파일 |
| `d` | 디렉토리 |
| `l` | 심볼릭 링크 |
| `c`, `b` | 문자 장치, 블록 장치 (`/dev` 아래) |
| `p`, `s` | 파이프, 소켓 |

**r, w, x는 파일과 디렉토리에서 뜻이 다르다**

|  | 파일 | 디렉토리 |
| --- | --- | --- |
| r (읽기) | 내용 읽기 | 안의 파일 이름 목록 보기 (`ls`) |
| w (쓰기) | 내용 수정 | 안에 파일 **만들기·지우기·이름 바꾸기** |
| x (실행) | 프로그램으로 실행 | 안으로 들어가기(`cd`), 안의 파일에 접근하기 |

- 파일을 지우는 것은 파일이 아니라 **디렉토리를 고치는 일**입니다. 그래서 파일에 w 권한이 없어도 디렉토리에 w·x 권한이 있으면 지울 수 있습니다.
- 디렉토리에 x가 없으면 안의 파일에 r 권한이 있어도 읽을 수 없습니다.

**숫자 표기**

r = 4, w = 2, x = 1을 더해 소유자·그룹·기타 순서로 세 자리를 씁니다.

| 문자 | 계산 | 숫자 |
| --- | --- | --- |
| `rwxr-x---` | (4+2+1)(4+1)(0) | 750 |
| `rw-r--r--` | (4+2)(4)(4) | 644 |
| `rw-------` | (4+2)(0)(0) | 600 |

**권한을 확인하는 순서**

커널은 **소유자 → 그룹 → 기타** 순서로 보고, 처음 해당하는 **한 칸만** 적용합니다. 내가 소유자라면 그룹에 더 많은 권한이 있어도 소유자 칸의 권한만 받습니다. root는 이 검사를 대부분 건너뜁니다.

**특수 권한**

| 이름 | 숫자 | 표시 위치 | 효과 | 대표 예 |
| --- | --- | --- | --- | --- |
| SetUID | 4000 | 소유자의 x 자리에 `s` | 실행하는 동안 **파일 소유자의 권한**으로 동작 | `/usr/bin/passwd` (일반 사용자가 `/etc/shadow`를 고칠 수 있는 이유) |
| SetGID | 2000 | 그룹의 x 자리에 `s` | 파일: 그룹 권한으로 실행. 디렉토리: 안에 만든 파일이 **디렉토리의 그룹**을 물려받음 | 팀 공유 디렉토리 |
| Sticky Bit | 1000 | 기타의 x 자리에 `t` | 디렉토리 안의 파일을 **소유자만** 지울 수 있음 | `/tmp` |

- 그 자리에 원래 x 권한이 없으면 대문자 `S`, `T`로 표시됩니다. 예: `chmod 3770` → `drwxrws--T`
- SetUID 파일은 권한 상승에 악용될 수 있어서 보안 점검에서 항상 확인합니다.

**umask: 새로 만드는 파일의 기본 권한**

새 파일은 666, 새 디렉토리는 777에서 시작하고, `umask`에 있는 비트를 **뺀** 값으로 만들어집니다.

| umask | 새 파일 | 새 디렉토리 |
| --- | --- | --- |
| 022 (흔한 기본값) | 644 `rw-r--r--` | 755 `rwxr-xr-x` |
| 027 | 640 `rw-r-----` | 750 `rwxr-x---` |
| 077 | 600 `rw-------` | 700 `rwx------` |

- 파일은 666에서 시작하므로 umask로는 실행 권한이 생기지 않습니다. 실행 권한은 `chmod`로 따로 줍니다.
- 산수로 빼는 것이 아니라 비트를 끄는 것입니다. umask 033이면 파일은 644(666에서 033을 뺀 633이 아님)가 됩니다.

#### **권한 변경**

| 명령어 | 자주 쓰는 옵션 | 설명 |
| --- | --- | --- |
| `chmod` | 숫자(`chmod 750 f`), 문자(`u+x`, `g-w`, `o=r`, `a+r`), `-R` 하위까지 | 권한 변경 |
| `chmod` (특수 권한) | `u+s`, `g+s`, `+t`, 또는 네 자리 숫자 `4755`, `2770`, `1777` | SetUID·SetGID·Sticky 설정 |
| `umask` | 값 없이 실행하면 현재 값, `-S` 문자로 표시, `umask 027` 변경 | 기본 권한 마스크 |

#### **소유권 변경**

| 명령어 | 자주 쓰는 옵션 | 설명 |
| --- | --- | --- |
| `chown` | `chown 사용자 f`, `chown 사용자:그룹 f`, `chown :그룹 f`, `-R` | 소유자(와 그룹) 변경. 소유자 변경은 root만 가능 |
| `chgrp` | `chgrp 그룹 f`, `-R` | 그룹만 변경. 소유자는 자기가 속한 그룹으로만 바꿀 수 있음 |

#### **확인·검색**

| 명령어 | 설명 |
| --- | --- |
| `ls -l`, `ls -ld 디렉토리` | 권한·소유자 확인. 디렉토리 자체를 볼 때는 `-d` |
| `stat`, `stat -c '%a %U:%G %n' f` | 숫자 권한과 소유자를 정확히 확인 |
| `find / -perm -4000 -type f` | SetUID가 설정된 파일 찾기 (`-perm /6000`은 SetUID 또는 SetGID) |
| `find 경로 -user 이름`, `-group 이름`, `-nouser` | 소유자·그룹 기준으로 파일 찾기 |

#### **더 알아두면 좋은 것 (참고)**

| 명령어 | 설명 |
| --- | --- |
| `getfacl`, `setfacl -m u:alice:r f` | ACL: 소유자·그룹·기타 세 칸으로 부족할 때 특정 사용자·그룹에 권한을 따로 줌 |
| `lsattr`, `chattr +i f`, `chattr +a f` | 파일 속성: `i`는 root도 수정·삭제 불가, `a`는 내용 덧붙이기만 가능 |

#### **관련 파일·위치**

| 위치 | 내용 |
| --- | --- |
| `/etc/login.defs`의 `UMASK` | 시스템 기본 umask |
| `/etc/profile`, `~/.bashrc`, `~/.profile` | 로그인할 때 umask를 설정하는 곳. 영구히 바꾸려면 여기에 적음 |
| `/tmp` | Sticky Bit의 대표 예 (`drwxrwxrwt`, 1777) |
| `/usr/bin/passwd` | SetUID의 대표 예 (`-rwsr-xr-x`, 4755) |

### **3. 연습 자료**

#### **읽을 것**

- `man chmod`, `man chown`, `man find` (`-perm` 부분), `help umask`
- [LinuxCommand.org - Permissions](https://linuxcommand.org/lc3_lts0090.php): 권한 문자열, `chmod`, `umask`, 소유권 개념

#### **직접 실습 (실기형)**

루트 권한이 있는 리눅스 환경에서 실행합니다. 먼저 명령을 적어 본 뒤 정답을 확인하세요.

**준비.** 실습에 쓸 계정과 그룹을 만듭니다. (지난 주제 문제 7에서 `kaits`를 지웠다면 다시 만듭니다.)

```
groupadd study; groupadd dev
useradd -m -g study kaits
useradd -m -G dev alice
useradd -m -G dev bob
```

**문제 1.** 다음 두 권한을 네 자리 숫자로 쓰고, 각 특수 권한이 무슨 일을 하는지 설명하세요.

```
-rwsr-xr-x 1 root root ... /usr/bin/passwd
drwxrwxrwt 1 root root ... /tmp
```

##### 정답

- `/usr/bin/passwd`: **4755**. SetUID가 있어서 일반 사용자가 실행해도 소유자인 root 권한으로 동작합니다. 그래서 root만 쓸 수 있는 `/etc/shadow`에 자기 패스워드를 저장할 수 있습니다.
- `/tmp`: **1777**. 누구나 파일을 만들 수 있지만, Sticky Bit 때문에 남이 만든 파일은 지울 수 없습니다.

**문제 2.** `/srv/report.txt`를 만들고 소유자 `kaits`, 그룹 `study`, 권한은 소유자 읽기·쓰기, 그룹 읽기, 기타 없음으로 설정하세요. 숫자 방식과 문자 방식 두 가지로 써 보세요.

##### 정답

```
touch /srv/report.txt
chown kaits:study /srv/report.txt
chmod 640 /srv/report.txt              # 숫자 방식
chmod u=rw,g=r,o= /srv/report.txt      # 문자 방식 (같은 결과)
stat -c '%a %U:%G %n' /srv/report.txt  # 640 kaits:study /srv/report.txt
```

**문제 3.** 아래처럼 설정하면 `kaits`는 이 파일을 읽을 수 있을까요? 직접 확인하고 이유를 설명하세요.

```
chmod 070 /srv/report.txt     # ----rwx---, 소유자 kaits, 그룹 study
su - kaits -c 'cat /srv/report.txt'
```

##### 정답

**읽을 수 없습니다** (`Permission denied`). `kaits`는 그룹 `study`에도 속하지만 먼저 **소유자**에 해당하므로 소유자 칸(`---`)만 적용됩니다. 권한은 소유자 → 그룹 → 기타 중 처음 해당하는 한 칸만 봅니다. 확인 후 `chmod 640 /srv/report.txt`로 되돌립니다.

**문제 4.** `dev` 그룹이 함께 쓰는 공유 디렉토리 `/srv/share`를 만드세요. 조건은 다음과 같습니다.

- `dev` 그룹 구성원은 파일을 만들 수 있고, 기타 사용자는 접근할 수 없다.
- 누가 만들어도 새 파일의 그룹은 `dev`가 된다.
- 남이 만든 파일은 지울 수 없다.

##### 정답

```
mkdir /srv/share
chgrp dev /srv/share
chmod 3770 /srv/share          # 2000(SetGID) + 1000(Sticky) + 770
ls -ld /srv/share              # drwxrws--T ... root dev ... /srv/share

su - alice -c 'touch /srv/share/a.txt'
ls -l /srv/share/a.txt         # 그룹이 dev
su - bob -c 'rm /srv/share/a.txt'   # Operation not permitted (Sticky Bit)
```

기타 칸에 x가 없으므로 Sticky Bit가 대문자 `T`로 보입니다. 문자 방식으로는 `chmod 770 /srv/share; chmod g+s,+t /srv/share`입니다.

**문제 5.** umask가 `027`일 때 새로 만든 파일과 디렉토리의 권한을 계산하고, 실제로 확인하세요.

##### 정답

파일 666 → **640** (`rw-r-----`), 디렉토리 777 → **750** (`rwxr-x---`)

```
umask 027
touch f1; mkdir d1
ls -ld f1 d1
umask 022                      # 되돌리기 (이 셸에서만 바뀐 값)
```

로그인할 때마다 적용하려면 `~/.bashrc`(또는 `/etc/profile`)에 `umask 027`을 적습니다.

**문제 6.** 시스템 전체에서 SetUID가 설정된 일반 파일을 찾으세요. SetUID 또는 SetGID 중 하나라도 있는 파일은 어떻게 찾나요?

##### 정답

```
find / -perm -4000 -type f 2>/dev/null     # SetUID
find / -perm /6000 -type f 2>/dev/null     # SetUID 또는 SetGID
```

`-perm -4000`은 "이 비트가 모두 켜져 있음", `-perm /6000`은 "이 비트 중 하나라도 켜져 있음"입니다.

**문제 7.** `/srv/share` 안에서 `alice`의 파일 `b.txt` 권한이 `444`(`r--r--r--`)인데도 `alice`가 이 파일을 지울 수 있습니다. 왜 그럴까요?

##### 정답

파일을 지우는 것은 파일 내용이 아니라 **디렉토리의 목록을 고치는 일**이기 때문입니다. 필요한 권한은 파일의 w가 아니라 **디렉토리의 w와 x**입니다. `alice`는 `dev` 그룹으로 `/srv/share`에 `rwx` 권한이 있고 파일 소유자이므로 Sticky Bit에도 걸리지 않습니다. (`rm`이 "write-protected 파일을 지울까요?"라고 묻는 것은 확인용일 뿐입니다.)

**문제 8.** `/srv/share`와 그 안의 모든 파일의 소유자를 `alice`, 그룹을 `dev`로 한 번에 바꾸세요.

##### 정답

```
chown -R alice:dev /srv/share
ls -lR /srv/share
```

### **4. SadServers 응용 문제**

#### **["Tokyo": can't serve web file](https://sadservers.com/scenario/tokyo)**

- **난이도:** Medium · **유형:** Fix · **제한 시간:** 15분 · **sudo:** 있음 · **접근:** 이메일 가입(무료)
- **문제:** 웹 서버가 `/var/www/html/index.html`(내용 `hello sadserver`)을 보여 줘야 하는데, `curl 127.0.0.1:80`을 하면 아무것도 돌아오지 않습니다. 웹 서버 설정 자체를 묻는 문제는 아니고, 웹 서버가 어떻게 동작하는지에 대한 일반 지식이면 충분합니다.
- **확인 조건:** `curl 127.0.0.1:80`이 `hello sadserver`를 반환해야 합니다.
- **요약:** 웹 서버는 root가 아니라 **전용 계정으로 실행**됩니다. 그 계정이 파일을 읽을 수 있는지가 이번 주제와 연결되는 핵심입니다. 원인이 하나가 아닐 수 있으니 네트워크 쪽도 함께 확인해 보세요.
- **키워드:** `ls -l /var/www/html`, `ps aux`로 웹 서버 실행 계정 확인, `chmod`, `chown`, `namei -l` 경로상의 권한 확인, 서버 로그, `ss -tlnp`, `iptables -L`

#### **더 풀어 볼 문제 (유료 · Pro)**

| 문제 | 난이도 | 내용 | 연결되는 개념 |
| --- | --- | --- | --- |
| ["Yokohama": Linux Users Working Together](https://sadservers.com/scenario/yokohama) | Easy · Fix | 사용자 네 명이 `/home/admin/shared`에서 서로의 파일을 읽을 수는 있지만 고칠 수는 없게 하고, `shared/ALL`은 덧붙이기만 가능하게 만듦 | 그룹, SetGID, `chattr +a` |
| ["Kortenberg": Can't touch this!](https://sadservers.com/scenario/kortenberg) | Easy · Fix | 권한이 꼬여 `admin`이 새 디렉토리를 볼 수 없고 새 파일을 쓸 수 없음. 새 로그인 셸에서도 유지되게 영구히 고쳐야 함 | `umask`, 로그인 설정 파일 |
