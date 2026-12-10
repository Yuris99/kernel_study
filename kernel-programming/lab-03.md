# Lab 03. 문자 장치 드라이버

- 제공 구분 · 공통

> 💡
> 이번 실습에서는 사용자 프로그램과 커널 모듈을 이어 주는 **문자 장치 드라이버**를 직접 만듭니다. `cat`, `echo` 같은 평범한 명령이 내가 작성한 커널 함수로 들어오는 경로를 따라가 보세요. 사전 지식을 먼저 읽고, 모르는 내용은 AI를 활용하거나 스터디원과 공유하며 하나씩 익혀 가세요!
> 우리 실습 환경에서 kernel_study 디렉토리까지 이동 후에, 반드시 `git pull`을 먼저 실행하고 아래 내용을 진행해주세요!

### **사전 지식**

### **A. 지난 실습 돌아보기: Lab 01·02**

> 💡
> Lab 03은 앞의 두 실습에서 배운 것을 거의 다 다시 씁니다. 기억이 흐릿하다면 이 부분부터 읽고, 자신 있다면 B부터 읽어도 됩니다.

#### **커널은 무엇이고, 왜 필요할까**

컴퓨터에는 CPU, 메모리, 디스크, 키보드 같은 자원이 한정되어 있는데, 그 위에서 브라우저, 터미널, 음악 플레이어 같은 프로그램 수십 개가 동시에 돌아갑니다. 만약 모든 프로그램이 하드웨어를 직접 마음대로 만진다면 어떻게 될까요?

- 두 프로그램이 동시에 디스크의 같은 위치에 쓰면 데이터가 깨집니다.
- 한 프로그램이 다른 프로그램의 메모리를 몰래 읽거나 덮어쓸 수 있습니다.
- 모든 프로그램이 디스크·키보드·네트워크 카드를 제조사별로 다루는 방법을 전부 알고 있어야 합니다.

그래서 운영체제는 **하드웨어를 직접 만지는 일은 커널만 하고, 다른 프로그램은 커널에 부탁하는** 구조를 씁니다. 아파트에 비유하면 입주민(프로그램)이 보일러실(하드웨어)에 직접 들어가지 않고 관리사무소(커널)에 요청하는 것과 같습니다.

| 커널이 맡는 일 | 예 |
| --- | --- |
| 프로세스 관리 | 어떤 프로그램을 언제 CPU에서 실행할지 정함 |
| 메모리 관리 | 프로그램마다 메모리를 나눠 주고 서로 침범하지 못하게 막음 |
| 장치 관리 | 디스크·키보드·네트워크 카드 같은 장치를 대신 다뤄 줌 ← **이번 실습** |
| 파일시스템 | 디스크의 블록들을 "파일"과 "디렉토리"로 보여 줌 |

#### **사용자 공간, 커널 공간, 시스템 콜**

```
[사용자 공간]  bash, cat, echo, 내가 만든 프로그램
               - 권한이 제한됨. 실수하면 그 프로그램만 죽음
                    │
                    │  시스템 콜: open, read, write, close, ioctl ...
                    ▼
[커널 공간]    커널 + 커널 모듈
               - 모든 권한. 실수하면 시스템 전체가 위험
                    │
                    ▼
[하드웨어]     CPU, 메모리, 디스크, 키보드 ...
```

사용자 프로그램이 파일을 읽거나 화면에 글자를 쓰는 것처럼 권한이 필요한 일을 할 때는 **시스템 콜**로 커널에 요청합니다. `cat`이 파일 내용을 보여 줄 수 있는 것도 내부에서 `open`, `read`, `write` 시스템 콜을 부르기 때문입니다. **이번 실습은 바로 이 시스템 콜이 내가 만든 커널 코드에 도착하게 만드는 실습**입니다.

#### **Lab 01에서 배운 것: 커널 모듈**

- Linux는 커널 전체가 하나의 큰 프로그램으로 동작하는 **모놀리식 커널**입니다. 기능을 추가할 때마다 커널을 다시 빌드하고 재부팅하기는 불편하므로, 실행 중에 코드를 넣고 뺄 수 있는 **커널 모듈**을 지원합니다.
- 모듈은 적재되는 순간 **커널의 일부**가 됩니다. 그래서 모듈의 버그는 곧 커널의 버그입니다(oops).
- 모듈에는 `main`이 없습니다. 적재할 때 init 함수, 제거할 때 exit 함수가 불리고, init이 끝나도 모듈은 커널에 남아 있습니다.
- init 함수가 `0`을 반환하면 적재 성공, 음수를 반환하면 적재 실패입니다.
- `insmod`로 넣고, `lsmod`로 확인하고, `rmmod`로 뺍니다. 모듈이 남긴 메시지(`pr_info` 등)는 `dmesg`로 봅니다.

#### **Lab 02에서 배운 것: 커널 API**

- 커널에서는 libc를 쓸 수 없어서 `kmalloc`/`kfree` 같은 커널 함수를 씁니다. 커널 함수는 성공하면 `0`, 실패하면 `-ENOMEM` 같은 **음수 오류 번호**를 돌려줍니다.
- 커널 코드에는 **잠들 수 있는 상황(프로세스 컨텍스트)**과 **잠들면 안 되는 상황(원자 컨텍스트)**이 있습니다.
- 커널 연결 리스트는 내 구조체 안에 `list_head`를 넣고, `container_of`로 바깥 구조체를 찾아갑니다.
- 여러 실행 흐름이 같은 데이터를 건드리면 락이나 `atomic_t`로 보호합니다.

#### **지금까지 한 내용의 한계**

Lab 01·02의 모듈은 커널 안에서 **혼자** 일하고, 결과를 `dmesg`에 남기는 것이 전부였습니다. 사용자 프로그램이 모듈에게 "데이터 좀 줘", "이 값 저장해 줘"라고 말을 걸 방법이 없었습니다. 모듈 매개변수도 적재하는 순간 한 번 값을 넘길 수 있을 뿐입니다.

```
Lab 01·02:  사용자 프로그램       ✕ (통로 없음)       커널 모듈
Lab 03:     사용자 프로그램  ⇄  /dev/so2_cdev  ⇄  커널 모듈 (드라이버)
```

이번 실습에서 만드는 것이 바로 이 **통로**이고, 그 통로가 **장치 드라이버**와 **장치 파일**입니다.

### **B. 장치 드라이버란 무엇인가**

#### **장치마다 다루는 방법이 다르다**

키보드, 마우스, 디스크, 사운드카드, 시리얼 포트... 장치는 종류도 많고, 같은 종류라도 제조사마다 제어 방법이 다릅니다. 예를 들어 "소리를 내라"는 같은 요청이라도 A사 사운드카드와 B사 사운드카드에 보내야 하는 명령(어느 레지스터에 어떤 값을 언제 쓰는지)은 완전히 다릅니다. 세상의 모든 프로그램이 이런 차이를 다 알 수는 없습니다.

#### **드라이버는 커널 안의 통역사**

**장치 드라이버**는 특정 장치를 다루는 방법을 알고 있는 커널 코드입니다. 위쪽(커널과 사용자 프로그램)과는 **모두가 약속한 표준 방식**으로 대화하고, 아래쪽(장치)과는 **그 장치만의 방식**으로 대화합니다.

```
cat (사용자 프로그램)    "읽어 줘"   ← 상대가 어떤 장치인지 몰라도 됨
   ↓ read() 시스템 콜
커널 (VFS)               "이 파일은 어느 드라이버 담당이지?"
   ↓
드라이버 (커널 모듈)     "이 장치는 이 포트에서 1바이트씩 읽으면 돼"
   ↓
하드웨어 (예: 시리얼 포트)
```

- **VFS**(Virtual File System)는 파일에 대한 시스템 콜을 받아 알맞은 곳(파일시스템이나 드라이버)으로 넘겨 주는 커널의 공통 계층입니다.
- 새 프린터를 사면 "드라이버를 설치"하는 이유가 이것입니다. 그 장치용 통역사를 커널에 추가하는 것입니다.
- 리눅스 드라이버는 대부분 Lab 01에서 만든 **커널 모듈** 형태입니다. 즉 `insmod`로 모듈을 넣는 것이 곧 드라이버를 설치하는 것입니다.
- 드라이버 덕분에 `cat`은 자기가 읽는 것이 디스크의 파일인지, 시리얼 포트인지, 우리가 만든 장치인지 몰라도 됩니다.

#### **하드웨어가 없는 드라이버도 있다**

드라이버가 꼭 실제 장치를 다룰 필요는 없습니다. 커널 코드가 "장치인 척" 동작하기만 하면 됩니다.

| 장치 파일 | 하는 일 |
| --- | --- |
| `/dev/null` | 쓴 내용을 모두 버림. 읽으면 바로 끝(EOF) |
| `/dev/zero` | 읽으면 0 바이트를 끝없이 돌려줌 |
| `/dev/urandom` | 읽으면 난수를 돌려줌 |

이번 실습의 `so2_cdev`도 이런 장치입니다. 실제 하드웨어 대신 **커널 메모리의 버퍼**를 장치처럼 다룹니다. `write`하면 버퍼에 저장하고, `read`하면 버퍼 내용을 돌려줍니다. 실제 하드웨어 드라이버도 뼈대(등록, open, read, write, ioctl)는 똑같고, read·write 안쪽에서 "버퍼 복사" 대신 "장치 레지스터 읽고 쓰기"를 할 뿐입니다. 그래서 드라이버의 구조를 익히기에 알맞습니다.

### **C. 왜 장치를 파일로 다룰까**

#### **유닉스의 생각: "모든 것은 파일이다"**

리눅스(와 그 뿌리인 유닉스)는 장치를 `/dev` 아래의 **파일**로 보여 줍니다. 장치를 쓰고 싶은 프로그램은 일반 파일을 다룰 때와 똑같이 `open` → `read`/`write` → `close`를 호출합니다.

```
일반 파일:  open("/home/a.txt")     → read() → close()
장치:       open("/dev/so2_cdev")   → read() → close()   ← 똑같은 방법
```

#### **파일로 다루면 좋은 점**

| 장점 | 설명 | 예 |
| --- | --- | --- |
| 시스템 콜이 늘지 않음 | 장치마다 `read_keyboard()`, `write_printer()` 같은 새 시스템 콜을 만들 필요 없이, 이미 있는 몇 개로 모든 장치를 다룸 | 키보드도 디스크도 `read()` |
| 기존 도구를 그대로 씀 | 파일을 다루는 `cat`, `echo`, 리다이렉션(`>`)이 장치에도 그대로 동작 | `echo hi > /dev/null` |
| 권한 관리가 따라옴 | 파일 권한(소유자, 그룹, rwx)으로 누가 장치를 쓸 수 있는지 정함 | 시리얼 포트는 `dialout` 그룹만 사용 |
| 이름으로 찾음 | 경로만 알면 어떤 프로그램이든 장치에 접근 | `/dev/so2_cdev` |

이번 실습에서 테스트 프로그램을 따로 만들지 않고 `cat`과 `echo`만으로 드라이버를 시험할 수 있는 것도 이 덕분입니다.

#### **그런데 장치 파일에는 데이터가 없다**

일반 파일은 내용이 디스크에 저장되어 있습니다. 장치 파일은 다릅니다. 내용은 없고 **"이 파일을 열면 어느 드라이버에게 연결하라"는 정보**만 있습니다. 그 정보가 장치 종류(문자 `c` / 블록 `b`)와 두 개의 번호(major, minor)입니다. 그래서 `ls -l`에서 파일 크기 자리에 숫자 두 개가 나옵니다(2절).

> 💡
> 장치 파일은 **내선 번호가 적힌 전화기**라고 생각하면 쉽습니다. 수화기를 들면(`open`) 적힌 번호의 담당자(드라이버)에게 연결되고, 그다음 주고받는 말(`read`/`write`)은 담당자가 처리합니다. 전화기 자체에는 아무 내용도 없고, 담당자가 자리에 없으면(드라이버가 등록되지 않았으면) 연결이 실패합니다.

#### **파일로 표현하기 어려운 것은?**

볼륨 조절, 화면 해상도 변경, CD 꺼내기처럼 "데이터를 읽고 쓰는" 일이 아닌 **장치 제어**도 있습니다. 이런 요청은 `ioctl`이라는 시스템 콜로 따로 보냅니다. 대부분의 작업이 복잡하기 때문에, 실제로는 ioctl을 더 많이 쓰게 됩니다.

#### **직접 확인해 보기**

게스트에서 실행해 봅니다.

```
ls -l /dev | head -n 20       # 맨 앞 글자가 c 또는 b인 줄이 장치 파일
echo "hello" > /dev/null      # 써도 아무 일 없음: null 드라이버가 버림
head -c 16 /dev/zero | od -c  # 0 바이트 16개가 나옴
cat /proc/devices             # 지금 등록된 드라이버 이름과 major 번호
```

### **1. 이번 실습의 목표**

Lab 02까지는 모듈 안에서만 일했습니다. 이번 실습에서는 **사용자 프로그램이 **`/dev/so2_cdev`** 파일을 열고·읽고·쓰면 커널 모듈의 함수가 호출되는 구조**를 만듭니다.

| 주제 | 다루는 API·구조체 | 문제 |
| --- | --- | --- |
| 장치 번호 | `dev_t`, `MKDEV`, `register_chrdev_region` | 1, 2 |
| 장치 등록 | `struct cdev`, `cdev_init`, `cdev_add`, `cdev_del` | 3 |
| 파일 연산 | `struct file_operations`, `struct file`, `struct inode` | 3 ~ 7 |
| 동시 접근 제한 | `atomic_t`, `atomic_cmpxchg` | 4 |
| 사용자 메모리 | `copy_to_user`, `copy_from_user` | 5, 6 |
| ioctl | `unlocked_ioctl`, `_IOC` | 7 |
| 대기 큐 | `wait_event_interruptible`, `wake_up_interruptible` | 추가 |

Lab 02와 달리 이번에는 **모듈이 하나**입니다. `kernel/so2_cdev.c` 한 파일에 기능을 단계적으로 붙여 갑니다.

```
1. 장치 번호를 등록한다
2. 이미 쓰는 번호로 등록해 본다
3. 장치를 커널에 알리고 open/release를 연결한다
4. 한 번에 한 프로세스만 열 수 있게 한다
5. read를 붙인다 → cat이 동작한다
6. write를 붙인다 → echo가 동작한다
7. ioctl을 붙인다 → 테스트 프로그램이 동작한다
```

#### **다 만들고 나면: 전체 흐름 한눈에 보기**

아래는 이번 실습을 모두 끝냈을 때 일어나는 일입니다. 지금은 모르는 이름이 많아도 괜찮습니다. 각 절을 읽은 뒤 다시 돌아와 보면 한 줄씩 의미가 보일 것입니다.

```
insmod kernel/so2_cdev.ko
  └ so2_cdev_init()      장치 번호 (42, 0) 등록 → cdev 초기화 → cdev_add   (3, 4절)
                         ※ 이 순간부터 (42, 0)번 장치를 열 수 있음

mknod /dev/so2_cdev c 42 0
  └ "이 이름을 열면 (42, 0)번 장치로 연결하라"는 장치 파일 생성   (2절)

cat /dev/so2_cdev
  ├ open()  → so2_cdev_open()     내 장치 구조체 찾기, 이미 열려 있는지 확인   (5절)
  ├ read()  → so2_cdev_read()     장치 버퍼 → 사용자에게 복사, "hello" 출력   (6, 7절)
  ├ read()  → so2_cdev_read()     더 줄 것이 없으므로 0 반환 → cat 종료
  └ close() → so2_cdev_release()  "사용 중" 표시 해제

echo "arpeggio" > /dev/so2_cdev
  └ write() → so2_cdev_write()    사용자 데이터 → 장치 버퍼에 복사   (6, 7절)

user/so2_cdev_test p
  └ ioctl() → so2_cdev_ioctl()    명령 번호에 따라 동작   (8절)

rmmod so2_cdev
  └ so2_cdev_exit()      cdev_del → 장치 번호 해제
```

### **2. 장치 파일과 장치 번호**

#### **리눅스에서 장치는 파일이다**

리눅스는 하드웨어 장치도 `/dev` 아래의 파일로 보여 줍니다. 사용자 프로그램은 일반 파일과 똑같이 `open`, `read`, `write`로 장치를 다루고, 그 호출이 커널 안의 **장치 드라이버** 함수로 연결됩니다.

```
$ ls -l /dev/null /dev/tty
crw-rw-rw- 1 root root 1, 3 ... /dev/null
crw-rw-rw- 1 root tty  5, 0 ... /dev/tty
```

- 맨 앞 글자 `c`는 **문자 장치**, `b`는 **블록 장치**입니다.
- 파일 크기 자리에 있는 `1, 3` 같은 두 숫자가 **major**, **minor** 번호입니다. 위 예시는 형태만 보여 주는 것이니 게스트에서 직접 확인해 보세요.

|  | 문자 장치 | 블록 장치 |
| --- | --- | --- |
| 데이터 단위 | 바이트 흐름 | 고정 크기 블록 |
| 예 | 키보드, 시리얼 포트, `/dev/null` | 디스크, SSD |
| 접근 | 시스템 콜이 드라이버로 바로 연결 | 파일시스템·블록 계층을 거침 |

#### **블록 장치는 왜 드라이버로 바로 가지 않을까**

디스크 같은 블록 장치 위에는 보통 **파일시스템**(ext4 등)이 올라갑니다. 우리는 디스크를 직접 읽기보다 `/home/a.txt` 같은 파일을 읽습니다. 그러면 파일시스템이 "a.txt는 디스크의 몇 번 블록에 있다"로 바꾸고, 블록 계층이 요청을 모으고 정렬하고 캐시한 뒤에야 블록 장치 드라이버에 넘깁니다. 큰 데이터를 빠르게 다루기 위한 중간 단계들입니다.

문자 장치에는 이런 중간 단계가 없습니다. 시스템 콜이 거의 그대로 드라이버의 함수로 들어옵니다. 그래서 커널은 두 종류에 서로 다른 API를 제공하고, 처음 드라이버를 배울 때는 구조가 단순한 문자 장치가 알맞습니다.

```
문자 장치:  read() → VFS → 문자 장치 드라이버의 .read
블록 장치:  read() → VFS → 파일시스템 → 페이지 캐시·블록 계층 → 블록 장치 드라이버
```

#### **major와 minor**

- **major**: 어떤 **드라이버**가 이 장치를 담당하는지 나타냅니다.
- **minor**: 같은 드라이버가 관리하는 장치 중 **몇 번째**인지 나타냅니다.
- 커널은 두 번호를 합쳐 `dev_t` 하나로 다룹니다. `MKDEV(major, minor)`로 만들고, `MAJOR(dev)`, `MINOR(dev)`로 다시 꺼냅니다.
- 지금 등록된 문자·블록 장치의 major는 `/proc/devices`에서 볼 수 있습니다.

#### **번호를 직접 읽어 보기**

아래는 일반적인 리눅스에서 디스크와 시리얼 포트를 본 예시입니다. 게스트에서는 장치 이름이나 숫자가 다를 수 있으니 형태만 보세요.

```
$ ls -l /dev/sda /dev/ttyS*
brw-rw---- 1 root disk    8,  0 ... /dev/sda
crw------- 1 root tty     4, 64 ... /dev/ttyS0
crw-rw---- 1 root dialout 4, 65 ... /dev/ttyS1
crw-rw---- 1 root dialout 4, 66 ... /dev/ttyS2
```

- `/dev/sda`는 `b`로 시작하는 블록 장치(디스크)이고, major 8번 드라이버가 담당합니다.
- `ttyS0`~`ttyS2`는 major가 모두 4입니다. **같은 드라이버**(시리얼 드라이버)가 여러 포트를 맡고, minor 64, 65, 66으로 몇 번째 포트인지 구분합니다.
- 권한과 그룹(`tty`, `dialout`)은 일반 파일과 똑같이 동작합니다. C절에서 말한 "권한 관리가 따라온다"는 것이 이것입니다.

#### **번호는 누가 정할까**

| 방식 | 설명 |
| --- | --- |
| 정적 할당 | 개발자가 번호를 직접 정함. 오래전부터 쓰인 번호는 커널 소스의 `Documentation/admin-guide/devices.txt`에 정리되어 있음 (예: 1번 = 메모리 장치, 4번 = tty) |
| 동적 할당 | 드라이버를 등록할 때 커널이 비어 있는 번호를 골라 줌. 충돌 걱정이 없어서 요즘 드라이버는 대부분 이 방식 |

이번 실습은 정적 할당으로 major 42를 씁니다. `linux-5.15.2/Documentation/admin-guide/devices.txt`에서 42번을 찾아보면 어떤 용도로 남겨 둔 번호인지 알 수 있습니다.

#### **장치 파일 만들기: mknod**

드라이버를 적재한다고 `/dev`에 파일이 저절로 생기지는 않습니다. 이번 실습에서는 직접 만듭니다.

```
mknod /dev/so2_cdev c 42 0   # 이름, 종류(c=문자), major, minor
```

`mknod`는 "이 이름을 열면 major 42, minor 0 장치로 연결하라"는 표지판만 만듭니다. 그 번호를 실제로 담당할 드라이버가 없으면 열 때 오류가 납니다.

#### **실제 시스템에서는 누가 장치 파일을 만들까**

평소 쓰는 리눅스에서는 드라이버가 장치를 등록하면 **udev**(또는 커널의 devtmpfs)가 `/dev`에 장치 파일을 자동으로 만들어 줍니다. 그러려면 드라이버가 추가 API로 "장치가 생겼다"고 알려야 하는데, 이번 실습의 드라이버에는 그 부분이 없으므로 `mknod`로 직접 만듭니다.

- 장치 파일은 표지판일 뿐이라 `rm /dev/so2_cdev`로 지워도 드라이버에는 아무 영향이 없습니다. 그렇다면 반대로 드라이버를 내리면 장치 파일은 어떻게 될까요? 문제 1에서 확인합니다.
- 블록 장치 파일도 같은 방식으로 만듭니다. 예: `mknod /dev/mybdev b 240 0`

### **3. 장치 번호 등록**

드라이버는 먼저 자기가 쓸 장치 번호 범위를 커널에 등록합니다.

| API | 하는 일 |
| --- | --- |
| `register_chrdev_region(first, count, name)` | `first`부터 `count`개의 번호를 `name`으로 등록 (번호를 직접 정함) |
| `alloc_chrdev_region(&dev, firstminor, count, name)` | 비어 있는 major를 커널이 골라 줌. 고른 번호는 `dev`에 저장 |
| `unregister_chrdev_region(first, count)` | 등록한 범위 해제 |

- 이번 실습은 major 42를 직접 정하는 `register_chrdev_region`을 씁니다. 실제 드라이버는 번호 충돌을 피하려고 `alloc_chrdev_region`을 주로 씁니다.
- 등록 함수도 Lab 02의 규칙대로 성공하면 `0`, 실패하면 음수 오류 번호를 반환합니다. init 함수에서 실패를 그대로 반환하면 적재가 실패합니다.
- init에서 등록한 것은 exit에서 **반드시** 해제합니다. 해제하지 않고 모듈을 내리면 번호가 계속 점유된 채 남습니다.

### **4. 장치를 커널에 알리기: cdev와 file_operations**

번호만 등록해서는 아무 일도 일어나지 않습니다. "이 번호의 장치를 열면 **어떤 함수들**을 부를지"를 커널에 알려야 합니다.

#### **struct file_operations**

장치 파일에 대한 각 동작을 어떤 함수가 처리할지 적어 두는 **함수 포인터 표**입니다.

```
static const struct file_operations my_fops = {
	.owner          = THIS_MODULE,
	.open           = my_open,
	.release        = my_release,
	.read           = my_read,
	.write          = my_write,
	.unlocked_ioctl = my_ioctl,
};
```

- `.이름 = 값`은 C의 지정 초기화 문법입니다. 적지 않은 항목은 `NULL`이 됩니다.
- 항목이 `NULL`이면 커널이 기본 동작을 하거나 오류를 돌려줍니다. 예를 들어 `.read`가 없으면 `read()`가 실패합니다.
- `.owner = THIS_MODULE` 덕분에 누군가 장치를 열고 있는 동안에는 모듈을 내릴 수 없습니다.

#### **왜 함수 포인터 표일까**

커널의 `read()` 시스템 콜 코드는 하나뿐인데, 장치마다 실제 동작은 달라야 합니다. 그래서 커널은 장치를 직접 처리하지 않고 **"이 파일에 연결된 표에 적힌 함수를 불러라"**만 합니다.

```
read(fd, ...) → 커널: file->f_op->read(...) → /dev/null     이면 null 드라이버의 read
                                              /dev/ttyS0    이면 시리얼 드라이버의 read
                                              /dev/so2_cdev 이면 내가 만든 so2_cdev_read
```

드라이버를 만든다는 것은 결국 **이 표를 채워서 커널에 넘기는 것**입니다. 객체지향 언어의 인터페이스(같은 메서드 이름, 클래스마다 다른 구현)를 C의 함수 포인터로 흉내 낸 것이라고 보면 됩니다.

#### **struct cdev**

커널 안에서 문자 장치 하나를 나타내는 구조체입니다. `file_operations`와 장치 번호를 묶어 커널에 등록합니다.

| API | 하는 일 |
| --- | --- |
| `cdev_init(&cdev, &fops)` | `cdev`를 초기화하고 `fops`를 연결 |
| `cdev_add(&cdev, dev, count)` | 장치 번호 `dev`부터 `count`개에 이 `cdev`를 연결해 커널에 등록. 이 순간부터 장치를 열 수 있음 |
| `cdev_del(&cdev)` | 커널에서 제거 |

#### **등록 순서와 해제 순서**

init과 exit에서 하는 일을 순서대로 정리하면 다음과 같습니다.

```
init:  ① 장치 번호 등록   register_chrdev_region    "42번은 내가 쓴다"
       ② cdev 준비        cdev_init                 "이 장치는 이 fops 표를 쓴다"
       ③ 커널에 공개      cdev_add                  "이제 (42, 0)을 열면 나한테 보내라"

exit:  ③ 공개 취소        cdev_del
       ① 번호 반납        unregister_chrdev_region  ← 등록의 역순
```

- `cdev_add`는 **장치가 요청을 받을 준비를 모두 마친 뒤** 마지막에 부릅니다. 호출하는 순간부터 누군가 `open`·`read`를 할 수 있기 때문입니다. 버퍼 초기화 같은 준비는 그 전에 끝내야 합니다.
- 장치가 여러 개(minor 0번부터 여러 개)라면 ②, ③을 장치마다 반복합니다. 이번 실습의 `NUM_MINORS`가 그 개수입니다.
- 등록 함수는 Lab 02의 규칙대로 성공 여부를 반환값으로 알려 주므로 항상 확인합니다.

```
err = register_chrdev_region(MKDEV(my_major, 0), my_count, "my_driver");
if (err != 0) {
	pr_err("register failed: %d\n", err);
	return err;          /* init이 실패하면 insmod도 실패 */
}
```

#### **open() 한 번이 드라이버에 도착하기까지**

```
사용자: open("/dev/so2_cdev", ...)
  ↓ 시스템 콜
VFS: 경로를 따라가 inode를 찾음 → 문자 장치이고 번호는 (42, 0)
  ↓ 번호로 등록된 cdev를 찾아 inode->i_cdev에 기록
  ↓ cdev의 file_operations를 struct file에 연결
드라이버: my_open(inode, file) 호출
```

문제 0에서 `vfs_read()`를 따라가 보면 `read()`도 같은 방식으로 `file->f_op->read`를 부르는 것을 확인할 수 있습니다.

### **5. struct file과 struct inode**

드라이버 함수는 이 두 구조체를 인자로 받습니다. 이름이 비슷하지만 역할이 다릅니다.

|  | struct inode | struct file |
| --- | --- | --- |
| 무엇인가 | 디스크 위의 **파일 자체** (장치 파일이면 장치 번호 등) | **열려 있는 파일 하나** (open 할 때마다 새로 생김) |
| 개수 | 장치 파일 하나당 하나 | `open` 횟수만큼 |
| 이번 실습에서 쓰는 멤버 | `i_cdev`: 연결된 `struct cdev`의 주소 | `private_data`, `f_flags`, `f_pos` |

#### **비유로 이해하기**

같은 책을 두 사람이 동시에 읽는 상황을 떠올려 보세요. **책은 한 권**이지만, 각자 **어디까지 읽었는지(책갈피)**는 따로입니다.

- `struct inode` = 책 자체. 크기, 권한, 장치 번호처럼 파일에 고정된 정보 (정적인 모습)
- `struct file` = 누군가 그 책을 펼쳐 읽고 있는 상태. 어디까지 읽었는지, 어떤 모드로 펼쳤는지 (동적인 모습)

```
프로세스 A: open("/dev/so2_cdev") → struct file ① (f_pos = 0) ┐
                                                                ├→ 같은 struct inode → i_cdev → 내 장치
프로세스 B: open("/dev/so2_cdev") → struct file ② (f_pos = 0) ┘
```

#### **struct file에서 자주 보는 멤버**

| 멤버 | 의미 |
| --- | --- |
| `f_mode` | 읽기용(`FMODE_READ`)인지 쓰기용(`FMODE_WRITE`)인지 |
| `f_flags` | `open`할 때 넘긴 플래그 (`O_RDONLY`, `O_NONBLOCK`, `O_APPEND` 등) |
| `f_op` | 이 파일에 연결된 `file_operations` 표 |
| `f_pos` | 지금 읽고 쓰는 위치. read·write가 받는 `offset`과의 관계는 문제 0에서 확인 |
| `private_data` | 드라이버가 자유롭게 쓰는 칸. 보통 내 장치 구조체의 주소를 넣어 둠 |

#### **내 장치 구조체 찾아가기**

드라이버는 보통 `struct cdev`를 **자기 장치 구조체 안에** 넣어 둡니다.

```
struct my_device_data {
	struct cdev cdev;
	/* 장치마다 필요한 데이터 */
};
```

`open`에서 받는 것은 `inode->i_cdev`, 즉 **안쪽 멤버의 주소**입니다. 여기서 바깥 구조체의 주소를 구하는 방법은 Lab 02 문제 0에서 이미 봤습니다. 바로 `container_of`입니다.

> 💡
> Lab 02에서 `list_head`로 `task_info`를 찾던 것과 똑같은 테크닉입니다. 찾은 주소를 `file->private_data`에 저장해 두면, 이후 `read`·`write`·`ioctl`에서는 `file`만 보고 내 장치 데이터를 바로 꺼낼 수 있습니다.

#### **open과 release에서 하는 일**

| 함수 | 언제 불리나 | 보통 하는 일 |
| --- | --- | --- |
| open | 사용자가 장치 파일을 `open()`할 때 | 내 장치 구조체를 찾아 `private_data`에 저장, 처음 열릴 때 장치 초기화, 지금 열어도 되는지 확인 |
| release | 열린 파일이 마지막으로 닫힐 때 | open에서 준비한 것 정리, "사용 중" 표시 해제 |

사용자 프로그램 쪽에서 보면 아래 코드가 각각 드라이버의 open과 release를 부릅니다.

```
int fd = open("/dev/so2_cdev", O_RDONLY);   /* → 드라이버의 open */
if (fd < 0) {
	perror("open");                          /* 드라이버의 open이 음수를 반환하면 여기로 옴 */
	return 1;
}
/* read, write, ioctl ... */
close(fd);                                   /* → 드라이버의 release */
```

- 드라이버의 open이 음수 오류 번호를 반환하면 사용자의 `open()`은 `-1`을 받고, `errno`에 그 오류가 들어갑니다. `cat`이 보여 주는 오류 메시지는 이 값을 글로 바꾼 것입니다.
- release는 `close()`를 부를 때마다가 아니라, 그 `struct file`을 쓰는 곳이 모두 닫혔을 때 한 번 불립니다. `fork`나 `dup`으로 열린 파일 하나를 여럿이 공유할 수 있기 때문입니다.

#### **한 번에 한 명만 쓰게 하려면**

장치를 한 번에 한 프로세스만 쓰게 하고 싶다면 장치 구조체에 "사용 중" 표시를 두고, open에서 확인하고 release에서 지우면 됩니다. 그런데 이 확인을 평범한 변수로 하면 문제가 생깁니다.

```
프로세스 A: "사용 중?" 확인 → 아니오
프로세스 B: "사용 중?" 확인 → 아니오     ← A가 표시하기 전에 B도 확인
프로세스 A: "사용 중" 표시  → 열림
프로세스 B: "사용 중" 표시  → 열림       ← 둘 다 열려 버림
```

"확인"과 "표시"가 따로 일어나서 그 사이에 다른 프로세스가 끼어들 수 있기 때문입니다. Lab 02의 `atomic_t`에는 이 둘을 **한 번에** 처리하는 함수가 있습니다. 문제 4에서 직접 사용합니다.

### **6. 사용자 메모리 접근**

`read`·`write`가 받는 버퍼 포인터에는 `__user`가 붙어 있습니다. **사용자 공간의 주소**라는 뜻이고, 커널이 이 포인터를 직접 읽고 쓰면 안 됩니다.

→ 왜 그럴까요? 사용자가 잘못된 주소나 커널 메모리 주소를 넘길 수도 있고, 그 주소의 페이지가 아직 메모리에 없을 수도 있습니다. 한번 생각해 보세요.

| API | 하는 일 |
| --- | --- |
| `copy_to_user(to, from, n)` | 커널 버퍼 → 사용자 버퍼로 `n`바이트 복사 |
| `copy_from_user(to, from, n)` | 사용자 버퍼 → 커널 버퍼로 `n`바이트 복사 |
| `put_user(x, ptr)`, `get_user(x, ptr)` | 값 하나(정수 등)를 쓰거나 읽음 |

- 헤더는 `<linux/uaccess.h>`입니다.
- `copy_to_user`와 `copy_from_user`는 **복사하지 못한 바이트 수**를 반환합니다. 0이면 성공이고, 0이 아니면 보통 `-EFAULT`를 반환합니다.

#### **방향 헷갈리지 않기**

함수 이름은 **커널 입장**에서 붙어 있습니다.

```
사용자가 read()  : 장치 → 사용자    커널 버퍼   ──copy_to_user──→    사용자 버퍼
사용자가 write() : 사용자 → 장치    사용자 버퍼 ──copy_from_user──→  커널 버퍼
```

- 사용자가 **읽으면** 커널은 사용자**에게**(to user) 줍니다.
- 사용자가 **쓰면** 커널은 사용자**로부터**(from user) 받습니다.
- 인자 순서는 `memcpy`와 같이 **(받는 곳, 보내는 곳, 크기)**입니다.

### **7. read와 write의 규칙**

```
ssize_t my_read(struct file *file, char __user *buf, size_t size, loff_t *offset);
ssize_t my_write(struct file *file, const char __user *buf, size_t size, loff_t *offset);
```

| 인자·반환값 | 의미 |
| --- | --- |
| `size` | 사용자가 요청한 바이트 수. 이보다 적게 처리해도 됨 |
| `*offset` | 지금 파일의 몇 번째 바이트를 읽고 쓰는 중인지. 처리한 만큼 **드라이버가 직접 늘려야** 함 |
| 양수 반환 | 실제로 처리한 바이트 수 |
| `0` 반환 (read) | 더 읽을 것이 없음 (**파일 끝, EOF**) |
| 음수 반환 | 오류 번호 (`-EFAULT` 등) |

`cat`은 `read()`가 **0을 돌려줄 때까지** 반복해서 읽습니다.

```
read(fd, buf, 4096) → 6   "hello\n" 출력, offset 0 → 6
read(fd, buf, 4096) → 0   EOF, cat 종료
```

드라이버가 `*offset`을 무시하고 매번 처음부터 6바이트를 돌려주면 `cat`은 끝나지 않습니다. 문제 5에서 직접 확인합니다.

#### **사용자 프로그램 쪽에서 보면**

사용자 프로그램의 호출과 드라이버가 받는 인자는 이렇게 이어집니다.

```
char buf[4096];
ssize_t n = read(fd, buf, sizeof(buf));
/* → 드라이버: my_read(file, buf, 4096, &현재 위치)
 *     buf  → 드라이버의 buf (사용자 주소이므로 copy_to_user로만 씀)
 *     4096 → size
 *     n    ← 드라이버의 반환값                                      */
```

#### **요청한 양과 남은 양**

드라이버는 사용자가 요청한 만큼 다 줄 필요가 없습니다. **줄 수 있는 만큼만 주고, 준 양을 반환**하면 됩니다. 버퍼에 `hello\n`(6바이트)이 있을 때를 예로 들어 봅니다.

```
장치 버퍼:  h  e  l  l  o  \n     (데이터 크기 6)
위치:       0  1  2  3  4  5

경우 1. 남은 데이터가 요청보다 많을 때   offset = 0, size = 4
        → "hell" 4바이트 복사, offset 0 → 4, 4 반환

경우 2. 요청이 남은 데이터보다 클 때     offset = 4, size = 4096
        → "o\n" 2바이트만 복사, offset 4 → 6, 2 반환

경우 3. 다 읽었을 때                     offset = 6
        → 복사할 것 없음, 0 반환 (EOF)
```

`cat`은 보통 큰 크기로 요청하므로 처음부터 남은 데이터를 한 번에 받고(경우 2와 같은 상황), 다음 호출에서 0을 받아 끝납니다(경우 3). 사용자 쪽은 여러 번 나눠 받은 것을 이어 붙여 쓰면 되므로, 드라이버는 매번 "지금 위치에서 줄 수 있는 만큼"만 생각하면 됩니다.

#### **write도 같은 모양**

write는 방향만 반대입니다. 사용자가 보낸 데이터를 `offset` 위치부터 장치 버퍼에 받아 적고, 받은 바이트 수를 반환합니다. 장치 버퍼보다 많이 보내면 들어갈 만큼만 받습니다. 반환값이 요청보다 작으면 사용자 쪽은 어떻게 할까요? 문제 6에서 생각해 봅니다.

### **8. ioctl**

`read`·`write`로 표현하기 어려운 **장치 제어 명령**(설정 변경, 상태 조회 등)은 `ioctl`로 보냅니다.

```
long my_ioctl(struct file *file, unsigned int cmd, unsigned long arg);
```

- `cmd`: 명령 번호. 드라이버는 `switch (cmd)`로 나눠 처리합니다.
- `arg`: 명령에 딸린 값. 정수일 수도 있고 사용자 버퍼의 주소일 수도 있습니다. 주소라면 6절의 함수로 복사합니다.
- 모르는 명령이면 `-ENOTTY`를 반환하는 것이 관례입니다.

#### **명령 번호 만들기: _IOC**

명령 번호는 아무 숫자나 쓰지 않고 `_IOC(dir, type, nr, size)` 매크로로 만듭니다.

| 부분 | 의미 |
| --- | --- |
| `dir` | 데이터 방향. `_IOC_NONE`, `_IOC_READ`, `_IOC_WRITE` |
| `type` | 드라이버를 구분하는 **magic number** (한 글자). 이번 실습은 `'k'` |
| `nr` | 이 드라이버 안에서의 명령 번호 |
| `size` | 주고받는 데이터의 크기 |

- 커널과 사용자 프로그램이 **같은 번호**를 알아야 하므로, 명령 번호는 두 쪽이 함께 include하는 헤더(`include/so2_cdev.h`)에 정의합니다.
- 이미 쓰이는 magic number 목록은 커널 소스의 `Documentation/userspace-api/ioctl/ioctl-number.rst`에 있습니다.

#### **ioctl은 언제 쓸까**

이외에도 대부분의 통신 프로토콜이 단순 read/write로는 사실상 어려워서 ioctl을 사용합니다.

| 예 | 하는 일 |
| --- | --- |
| 터미널 창 크기 알아내기 | 터미널 장치에 "지금 몇 줄 몇 칸이야?"라고 물음 |
| CD 꺼내기 | CD-ROM 장치에 "트레이를 열어"라고 명령 |
| 이번 실습 | `so2_cdev`에 "메시지를 출력해", "버퍼를 바꿔"라고 명령 |

#### **사용자 프로그램 쪽에서 보면**

아래는 형태를 보여 주기 위한 예시입니다. 실제 호출은 `user/so2_cdev_test.c`에서 확인하세요.

```
#include <sys/ioctl.h>
#include "so2_cdev.h"              /* 드라이버와 같은 명령 번호를 가져옴 */

ioctl(fd, MY_IOCTL_PRINT, 0);      /* → 드라이버: cmd = MY_IOCTL_PRINT, arg = 0 */
ioctl(fd, MY_IOCTL_SET_BUFFER, buf);
                                   /* → 드라이버: arg = buf의 주소 (사용자 주소!) */
```

#### **왜 이름이 unlocked_ioctl일까**

예전의 `.ioctl`은 호출될 때마다 **커널 전체에 하나뿐인 큰 락(Big Kernel Lock, BKL)**을 잡은 채 실행되었습니다. 덕분에 드라이버가 동기화를 신경 쓰지 않아도 됐지만, 시스템 전체에서 한 번에 하나의 ioctl만 실행될 수 있어 CPU가 많을수록 손해가 컸습니다. 그래서 BKL 없이 부르는 `unlocked_ioctl`이 추가되었고, 옛 `.ioctl`은 2.6.36에서 사라졌습니다. BKL 자체도 2.6.39에서 제거되었습니다.

즉 `unlocked_ioctl` 안에서 공유 데이터를 건드린다면 **동기화는 드라이버가 직접** 책임져야 합니다. Lab 02에서 배운 락이 여기서 쓰입니다.

### **9. 대기 큐 (추가 문제)**

데이터가 아직 없을 때 드라이버가 프로세스를 **재워 두었다가**, 데이터가 생기면 **깨우는** 장치입니다. Lab 02에서 배운 "잠든다"를 조건과 함께 쓰는 방법입니다.

| API | 하는 일 |
| --- | --- |
| `wait_queue_head_t wq`, `init_waitqueue_head(&wq)` | 대기 큐 선언과 초기화 (`DECLARE_WAIT_QUEUE_HEAD`로 한 번에 가능) |
| `wait_event_interruptible(wq, 조건)` | 조건이 참이 될 때까지 잠듦. 시그널(`Ctrl+C` 등)로 깨면 0이 아닌 값 반환 |
| `wake_up_interruptible(&wq)` | 잠든 프로세스를 깨움. 깨어난 쪽이 조건을 다시 확인함 |

```
/* 기다리는 쪽 */
wait_event_interruptible(wq, flag != 0);

/* 깨우는 쪽 */
flag = 1;
wake_up_interruptible(&wq);
```

- 깨우기 전에 **조건을 먼저 바꿔야** 합니다. 깨어난 프로세스는 조건이 여전히 거짓이면 다시 잠듭니다.
- 파일을 `O_NONBLOCK`으로 열었다면 기다리지 말고 바로 `-EAGAIN`을 반환하는 것이 규칙입니다. `file->f_flags`로 확인합니다.

### **10. 자가 점검 질문**

- 커널은 왜 필요한가? 사용자 프로그램이 하드웨어를 직접 다루면 어떤 문제가 생기는가?
- 장치 드라이버는 무엇이고, 리눅스에서는 보통 어떤 형태로 만들어지는가?
- 리눅스가 장치를 파일로 보여 주면 어떤 점이 좋은가? 장치 파일에는 무엇이 저장되어 있는가?
- 이번 실습의 `so2_cdev`는 실제 하드웨어 대신 무엇을 장치처럼 다루는가?
- `cdev_add`를 init의 마지막에 부르는 이유는 무엇인가?
- 두 프로세스가 동시에 open할 때, 평범한 변수로 "사용 중"을 확인하면 왜 위험한가?
- 문자 장치와 블록 장치는 어떻게 다른가? `ls -l`에서 어떻게 구분하는가?
- major와 minor는 각각 무엇을 나타내는가?
- 모듈을 적재해도 `/dev/so2_cdev`가 생기지 않는 이유는 무엇인가?
- `register_chrdev_region`과 `cdev_add`는 각각 무엇을 등록하는가? 둘 중 하나만 하면 어떻게 되는가?
- `struct inode`와 `struct file`의 차이는 무엇인가? 같은 장치를 두 번 열면 각각 몇 개가 되는가?
- 커널이 사용자 포인터를 직접 읽으면 안 되는 이유는 무엇인가?
- `read`가 0을 반환하는 것은 무슨 뜻인가? `*offset`을 갱신하지 않으면 `cat`은 어떻게 되는가?
- ioctl 명령 번호를 커널과 사용자 프로그램이 같은 헤더에서 가져와야 하는 이유는 무엇인가?

### **실습 진행 가이드**

Lab 03도 Lab 02처럼 `make skels`로 스켈레톤을 만들고 `make lab`으로 빌드합니다. 다만 구성이 조금 다르니 바뀐 점을 먼저 확인하세요.

#### **Lab 02와 달라지는 점**

|  | Lab 02 | Lab 03 |
| --- | --- | --- |
| 모듈 | 문제마다 디렉토리와 `.ko`가 따로 있음 | **모듈 하나**(`kernel/so2_cdev.c`)에 TODO 1→6을 차례로 채움 |
| 사용자 프로그램 | 없음 | `user/so2_cdev_test.c` (ioctl 테스트용 완성본, 고칠 필요 없음) |
| 공용 헤더 | 없음 | `include/so2_cdev.h` (ioctl 명령 번호) |
| 장치 파일 | 해당 없음 | 게스트에서 `mknod`로 직접 만듦 |

```
labs/lab03-device-drivers/
├── Makefile            이 디렉토리에서 make로 모듈만 빌드할 때 사용
├── include/so2_cdev.h  ioctl 명령 번호와 BUFFER_SIZE
├── kernel/
│   ├── Kbuild
│   └── so2_cdev.c      풀이할 드라이버
└── user/
    ├── Makefile
    └── so2_cdev_test.c ioctl 테스트 프로그램
```

#### **테스트 프로그램은 직접 빌드합니다**

게스트에는 gcc가 없어서 사용자 프로그램을 게스트에서 컴파일할 수 없습니다. Ubuntu VM의 `kernel-utils/`에서 한 번 빌드해 두면 `make lab`이 디렉토리를 통째로 넘길 때 함께 전달됩니다.

- 먼저 이걸 진행하고 나서 make lab을 진행하면 됩니다 

```
make -C labs/lab03-device-drivers/user
ls labs/lab03-device-drivers/user/so2_cdev_test   # 실행 파일이 생겼는지 확인
```

- `-static`으로 빌드하므로 게스트의 라이브러리 버전과 상관없이 실행됩니다.
- 테스트 프로그램은 고칠 일이 없으므로 이 단계는 처음 한 번만 하면 됩니다.

#### **전체 흐름**

```
[Ubuntu VM] make skels LAB=lab03-device-drivers      (처음 한 번: 스켈레톤 생성)
     ↓ make -C labs/lab03-device-drivers/user       (처음 한 번: 테스트 프로그램 빌드)
     ↓ labs/lab03-device-drivers/kernel/so2_cdev.c 수정
     ↓ make lab LAB=lab03-device-drivers            (모듈 빌드 + 전달할 파일 준비)
     ↓ make update-image                            (게스트 디스크에 반영)
     ↓ make boot                                    (게스트 부팅)
[게스트]   mknod /dev/so2_cdev c 42 0                  (부팅할 때마다)
     ↓ cd /root/labs/lab03-device-drivers
     ↓ insmod kernel/so2_cdev.ko → 테스트 → rmmod so2_cdev
     ↓ poweroff                                     (게스트 종료)
[Ubuntu VM] 다시 소스 수정
```

#### **TODO가 한 파일에 쌓입니다**

Lab 02는 문제마다 파일이 달랐지만, Lab 03은 `so2_cdev.c` 한 파일에 TODO 1~7이 모두 들어 있습니다. 앞 문제를 풀어야 뒤 문제를 테스트할 수 있습니다.

#### **장치 파일은 부팅할 때마다 만듭니다**

`/dev`는 부팅할 때마다 새로 만들어지므로, 게스트를 켤 때마다 한 번씩 실행합니다.

```
mknod /dev/so2_cdev c 42 0
ls -l /dev/so2_cdev
```

#### **open이 10초씩 걸립니다**

원본 `so2_cdev_open()`에는 처음부터 아래 두 줄이 들어 있습니다.

```
set_current_state(TASK_INTERRUPTIBLE);
schedule_timeout(10 * HZ);
```

문제 4에서 두 프로세스가 동시에 장치를 여는 상황을 만들기 위한 코드입니다. 그래서 `cat /dev/so2_cdev`가 10초 뒤에야 끝나는 것은 정상입니다. 문제 4를 확인한 뒤에는 지우거나 주석 처리해도 됩니다.

#### **콘솔이 하나뿐일 때**

원문은 두 번째 콘솔이나 SSH를 쓰라고 하지만, 우리 게스트는 시리얼 콘솔 하나뿐입니다. 동시에 두 프로세스가 필요하면 셸의 `&`로 하나를 백그라운드에서 실행합니다.

```
cat /dev/so2_cdev &    # 백그라운드 실행, 바로 프롬프트가 돌아옴
jobs                   # 백그라운드 작업 목록
kill %1                # 1번 작업 종료
```

#### **모듈이 안 내려갈 때**

장치를 열고 있는 프로세스가 남아 있으면 `rmmod`가 `Module so2_cdev is in use`로 실패합니다. 4절의 `.owner = THIS_MODULE` 때문입니다. `jobs`로 남은 작업을 확인하고 종료한 뒤 다시 시도합니다.

#### **게스트에서 로그 보는 법**

```
dmesg -C                   # 이전 로그 지우기
insmod kernel/so2_cdev.ko
cat /dev/so2_cdev
dmesg                      # 드라이버가 남긴 메시지 확인
cat /proc/devices          # 등록된 장치 번호 확인
```

#### **게스트가 멈췄을 때**

QEMU를 실행한 터미널에서 `Ctrl-A`를 누르고 손을 뗀 뒤 `X`를 누르면 QEMU가 종료됩니다. 그다음 `make boot`로 다시 부팅합니다.

### **문제 진행 안내**

#### **문제 설명 요약**

각 문제가 무엇을 하는지와 목표를 정리했습니다. 실행 명령은 저장소의 `templates/lab03-device-drivers/README.md`를 참고하세요.

**문제 0. 코드 탐색** · 코드 작성 없음

- **무엇을 하나요:** 커널 소스에서 파일 연산과 관련된 정의를 직접 찾아 읽습니다.
- **목표:** 사용자의 `read()`가 드라이버의 `.read`까지 어떻게 전달되는지 설명할 수 있어야 합니다.
- **해야 할 일:**
    1. `linux-5.15.2/`에서 `struct file`, `struct file_operations`, `generic_ro_fops`, `vfs_read()`의 정의를 찾습니다.
    2. `vfs_read()`가 `file->f_op`를 어떻게 쓰는지 따라갑니다.
    3. 찾은 내용을 자기 말로 정리합니다.

**문제 1. 장치 번호 등록** · TODO 1 · 코드 작성

- **무엇을 하나요:** major 42, minor 0 장치 번호를 `so2_cdev`라는 이름으로 등록하고 해제합니다.
- **목표:** 장치 번호를 등록한 것만으로는 장치를 열 수 없다는 것을 확인합니다.
- **해야 할 일:**
    1. TODO 1: init에서 번호를 등록하고 exit에서 해제합니다.
    2. 적재 후 `/proc/devices`에서 등록을 확인합니다.
    3. `mknod`로 장치 파일을 만들고 열어 봅니다.

**문제 2. 이미 쓰이는 번호로 등록하기** · 코드 수정·관찰

- **무엇을 하나요:** `MY_MAJOR`를 다른 드라이버가 쓰는 major로 바꿔 적재합니다.
- **목표:** 번호가 충돌하면 어떤 오류가 나는지 확인하고, 오류 번호를 해석합니다.
- **해야 할 일:**
    1. `/proc/devices`에서 이미 쓰이는 major를 고릅니다.
    2. `MY_MAJOR`를 바꿔 빌드하고 적재합니다.
    3. 오류 메시지를 확인한 뒤 `MY_MAJOR`를 42로 되돌립니다.

**문제 3. open과 release** · TODO 2 · 코드 작성

- **무엇을 하나요:** 장치 구조체에 `struct cdev`를 넣고 커널에 등록해, 장치를 열고 닫을 때 드라이버 함수가 불리게 합니다.
- **목표:** `cdev_add` 이후에야 장치를 열 수 있다는 것과, `file_operations`가 어떻게 연결되는지 이해합니다.
- **해야 할 일:**
    1. TODO 2: 장치 구조체에 `cdev` 멤버를 추가합니다.
    2. TODO 2: open·release에서 메시지를 출력하고 `so2_fops`에 연결합니다.
    3. TODO 2: init에서 `cdev`를 초기화·등록하고 exit에서 제거합니다.
    4. 장치를 열고 `dmesg`로 메시지를 확인합니다.

**문제 4. 동시 접근 제한** · TODO 3 · 코드 작성

- **무엇을 하나요:** 장치를 한 번에 한 프로세스만 열 수 있게 합니다.
- **목표:** `container_of`로 내 장치 구조체를 찾고, `atomic_cmpxchg`로 경쟁 없이 "열림" 상태를 표시합니다.
- **해야 할 일:**
    1. TODO 3: 장치 구조체에 `atomic_t access`를 추가하고 0으로 초기화합니다.
    2. TODO 3: open에서 장치 구조체를 찾아 `private_data`에 저장합니다.
    3. TODO 3: 이미 열려 있으면 `-EBUSY`를 반환합니다.
    4. TODO 3: release에서 `access`를 0으로 되돌립니다.
    5. 두 프로세스가 동시에 열도록 해서 결과를 확인합니다.

**문제 5. read** · TODO 4 · 코드 작성

- **무엇을 하나요:** 장치 버퍼의 내용을 사용자에게 복사해 `cat /dev/so2_cdev`가 `hello`를 출력하게 합니다.
- **목표:** `copy_to_user`를 쓰고, `size`·`*offset`·반환값 규칙을 지켜 `cat`이 끝나게 만듭니다.
- **해야 할 일:**
    1. TODO 4: 장치 구조체에 버퍼를 추가하고 init에서 `MESSAGE`로 채웁니다.
    2. TODO 4: read에서 남은 만큼만 복사하고 `*offset`을 갱신합니다.
    3. TODO 4: `so2_fops`에 `.read`를 연결합니다.
    4. `cat`이 끝나는지 확인합니다.

**문제 6. write** · TODO 5 · 코드 작성

- **무엇을 하나요:** 사용자가 쓴 내용으로 장치 버퍼를 바꿉니다.
- **목표:** `copy_from_user`를 쓰고, 버퍼 크기를 넘지 않게 처리합니다.
- **해야 할 일:**
    1. TODO 5: write에서 사용자 데이터를 버퍼에 복사하고 크기를 갱신합니다.
    2. TODO 5: `so2_fops`에 `.write`를 연결합니다.
    3. `echo`로 쓰고 `cat`으로 읽어 확인합니다.

**문제 7. ioctl** · TODO 6 · 코드 작성

- **무엇을 하나요:** `MY_IOCTL_PRINT` 명령을 받으면 `IOCTL_MESSAGE`를 출력합니다.
- **목표:** ioctl 명령 번호가 만들어지는 방식과, 사용자 프로그램의 `ioctl()`이 드라이버에 도착하는 경로를 이해합니다.
- **해야 할 일:**
    1. `include/so2_cdev.h`에서 명령 번호 정의를 읽습니다.
    2. TODO 6: ioctl에서 `MY_IOCTL_PRINT`를 처리하고 `so2_fops`에 연결합니다.
    3. 테스트 프로그램으로 호출하고 `dmesg`로 확인합니다.

**추가 문제** · TODO 7 · 선택

- **7-1. ioctl로 버퍼 읽고 쓰기:** `MY_IOCTL_SET_BUFFER`, `MY_IOCTL_GET_BUFFER`를 구현합니다.
- **7-2. ioctl과 대기 큐:** `MY_IOCTL_DOWN`으로 잠들고 `MY_IOCTL_UP`으로 깨우게 합니다.
- **7-3. O_NONBLOCK 읽기:** 데이터가 없을 때 `O_NONBLOCK`이면 `-EAGAIN`, 아니면 데이터가 써질 때까지 잠들게 합니다.

#### **문제 진행 과정**

##### **들어가기 전 - 코드 탐색**

> 💡
> 메인 페이지에 소개드린 ctags나 cscope를 이용해봐도 좋고, 혹은 [elixir.bootlin.com](http://elixir.bootlin.com/) 에서 직접 확인해보셔도 됩니다!
> `include/linux/fs.h`는 파일과 관련된 거의 모든 구조체가 모여 있는 헤더입니다. 크기가 크니 필요한 구조체만 검색해서 보시면 됩니다.

**1단계. 파일 연산 구조체를 찾습니다.** Ubuntu VM의 `kernel-utils/linux-5.15.2/`에서 실행합니다.

```
grep -n "^struct file_operations {" include/linux/fs.h
grep -n "^struct file {" include/linux/fs.h
```

`struct file_operations`의 멤버 중 이번 실습에서 채울 `open`, `release`, `read`, `write`, `unlocked_ioctl`을 찾고 각 함수의 인자를 확인합니다. `struct file`에서는 `f_op`, `f_flags`, `f_pos`, `private_data`를 찾습니다.

**2단계. 읽기 전용 파일의 예를 봅니다.**

```
grep -rn "generic_ro_fops" fs/read_write.c include/linux/fs.h
```

`generic_ro_fops`에는 어떤 항목만 채워져 있는지, `.write`가 없으면 어떻게 될지 생각해 봅니다.

**3단계. **`vfs_read()`**를 따라갑니다.**

```
grep -n "^ssize_t vfs_read(" fs/read_write.c
```

함수 본문에서 `file->f_op->read`를 부르는 곳을 찾습니다. 그 전에 어떤 검사를 하는지, `.read`가 없으면 무엇을 반환하는지 확인합니다. [No access](https://www.notion.so/40cf3fd7f7cd8039bb50cbf620045494#40cf3fd7f7cd8039bb50cbf620045494)나 [No access](https://www.notion.so/40cf3fd7f7cd800390e6f5eab0430bd3#40cf3fd7f7cd800390e6f5eab0430bd3)를 쓰면 정의 사이를 쉽게 이동할 수 있습니다.

**4단계. 답을 적어 봅니다.** 아래 질문에 각각 한두 문장으로 답합니다.

- 사용자가 `read()`를 호출하면 드라이버의 `.read`까지 어떤 함수를 거치는가?
- 드라이버가 `.read`를 채우지 않으면 사용자는 어떤 오류를 받는가?
- `struct file`의 `f_pos`와 드라이버가 받는 `loff_t *offset`은 어떤 관계인가?

##### **문제 1. 장치 번호 등록**

**1단계. 스켈레톤을 만들고 빌드합니다.** Ubuntu VM의 `kernel-utils/`에서 실행합니다. 앞의 두 줄은 처음 한 번만 하면 됩니다.

```
make skels LAB=lab03-device-drivers
make -C labs/lab03-device-drivers/user
make lab LAB=lab03-device-drivers
make update-image
make boot
```

`make lab`의 출력에 `so2_cdev.ko`가 만들어졌다는 줄과 `Staged`로 시작하는 줄이 있으면 성공입니다.

**2단계. 소스를 읽습니다.** `labs/lab03-device-drivers/kernel/so2_cdev.c` 위쪽의 매크로를 확인합니다.

| 매크로 | 의미 |
| --- | --- |
| `MY_MAJOR`, `MY_MINOR` | 이번 실습의 장치 번호 (42, 0) |
| `NUM_MINORS` | 관리할 장치 개수 |
| `MODULE_NAME` | `/proc/devices`에 나올 이름 |

**3단계. TODO 1을 작성합니다.** init에는 3절의 표에서 번호를 직접 정하는 등록 함수를, exit에는 해제 함수를 씁니다. 장치 번호는 `MKDEV`로 만들고, 등록이 실패하면 오류를 그대로 반환합니다.

**4단계. 적재하고 확인합니다.** 게스트에서 실행합니다.

```
cd /root/labs/lab03-device-drivers
insmod kernel/so2_cdev.ko
grep so2_cdev /proc/devices
mknod /dev/so2_cdev c 42 0
ls -l /dev/so2_cdev
cat /dev/so2_cdev
rmmod so2_cdev
grep so2_cdev /proc/devices
```

**5단계. 결과를 해석합니다.**

- `/proc/devices`의 어느 부분(`Character devices` / `Block devices`)에 나오는가?
- 번호는 등록했는데 `cat /dev/so2_cdev`는 어떤 오류를 내는가? 4절의 `cdev_add` 설명과 연결합니다.
- `rmmod` 후에도 `/dev/so2_cdev` 파일은 남아 있는가? 2절의 `mknod` 설명과 연결합니다.

##### **문제 2. 이미 쓰이는 번호로 등록하기**

**1단계. 쓰이는 번호를 고릅니다.** 게스트에서 실행합니다.

```
cat /proc/devices
```

`Character devices` 목록에서 하나를 고릅니다. 예를 들어 `4 tty`나 `1 mem`이 있습니다.

**2단계. 번호를 바꿔 빌드합니다.** Ubuntu VM에서 `MY_MAJOR`를 고른 값으로 바꾸고 `make lab`, `make update-image`, `make boot`를 실행합니다.

**3단계. 적재해 봅니다.**

```
insmod kernel/so2_cdev.ko
dmesg | tail
```

**4단계. 오류를 해석합니다.**

- `insmod`는 어떤 메시지를 내는가?
- 그 메시지에 해당하는 오류 번호를 `linux-5.15.2/include/uapi/asm-generic/errno-base.h`에서 찾습니다.
- 등록 함수의 반환값이 어떻게 `insmod`의 메시지까지 전달되었는지 Lab 01의 init 반환값 규칙과 연결합니다.

**5단계. 되돌립니다.** `MY_MAJOR`를 **42로 되돌리고** 다시 빌드합니다. 이후 문제는 모두 42를 기준으로 진행합니다.

**생각해 볼 것:** 실제 드라이버라면 이런 충돌을 어떻게 피할까요? 3절의 `alloc_chrdev_region`을 떠올려 봅니다.

##### **문제 3. open과 release**

**1단계. 구조와 TODO를 확인합니다.** `so2_cdev.c`에서 `struct so2_device_data`, 전역 배열 `devs`, `so2_fops`를 찾습니다. TODO 2가 있는 위치를 위에서부터 읽고, 각 위치에 필요한 내용을 작성하세요.

| TODO 위치 | 필요한 내용 |
| --- | --- |
| TODO 2 (`struct so2_device_data`) | `struct cdev` 멤버 추가 |
| TODO 2 (`so2_cdev_open`) | 열릴 때 메시지 출력 |
| TODO 2 (`so2_cdev_release`) | 닫힐 때 메시지 출력 |
| TODO 2 (`so2_fops`) | `.open`, `.release` 연결 |
| TODO 2 (`so2_cdev_init`) | 장치마다 `cdev` 초기화 후 커널에 등록 |
| TODO 2 (`so2_cdev_exit`) | 장치마다 `cdev` 제거 |

`cdev`를 초기화하고 등록하는 API는 4절의 표에 있습니다. 등록할 때의 장치 번호는 루프 변수를 minor로 써서 만듭니다.

**2단계. 실행합니다.** 게스트에서 실행합니다. 장치 파일이 없다면 먼저 `mknod`를 합니다.

```
dmesg -C
insmod kernel/so2_cdev.ko
cat /dev/so2_cdev
dmesg
rmmod so2_cdev
```

`open` 안의 10초 대기 때문에 `cat`이 10초 뒤에 끝납니다.

**3단계. 결과를 확인합니다.**

- `dmesg`에 열기·닫기 메시지가 각각 나오는가?
- `cat`은 어떤 오류를 내는가? 아직 `.read`가 없기 때문입니다. 문제 0에서 본 `vfs_read()`의 동작과 맞는지 확인합니다.
- 문제 1과 비교해서, 같은 `cat`의 오류가 왜 달라졌는가?

**막히면:** 열기 메시지가 나오지 않으면 `so2_fops`에 `.open`을 연결했는지, `cdev_init`에 `so2_fops`를 넘겼는지 확인합니다.

##### **문제 4. 동시 접근 제한**

**1단계. 내 장치 구조체를 찾습니다.** `so2_cdev_open`은 `inode`와 `file`을 받습니다. 5절에서 본 것처럼 `inode->i_cdev`는 `struct so2_device_data` 안에 있는 `cdev` 멤버의 주소입니다. 여기서 바깥 구조체의 주소를 구해 `data`에 저장하세요. Lab 02의 `list_entry`와 같은 원리입니다.

**2단계. TODO 3을 작성합니다.**

| TODO 위치 | 필요한 내용 |
| --- | --- |
| TODO 3 (`struct so2_device_data`) | 열림 여부를 담을 `atomic_t access` 추가 |
| TODO 3 (`so2_cdev_init`) | `access`를 0으로 초기화 |
| TODO 3 (`so2_cdev_open`) | 1단계의 장치 구조체 구하기, 이미 열려 있으면 `-EBUSY` 반환 |
| TODO 3 (`so2_cdev_release`) | `access`를 0으로 되돌리기 |

"0이면 1로 바꾸고, 원래 값이 무엇이었는지 알려 주는" 동작을 한 번에 하는 함수가 `atomic_cmpxchg(&v, old, new)`입니다. 반환값은 바꾸기 **전의 값**입니다.

**3단계. 실행합니다.** 첫 번째 `cat`이 `open` 안에서 10초 동안 잠들어 있는 사이에 두 번째를 실행합니다.

```
insmod kernel/so2_cdev.ko
cat /dev/so2_cdev &
cat /dev/so2_cdev
```

**4단계. 결과를 확인합니다.**

- 두 번째 `cat`은 어떤 메시지를 내는가? 그 메시지는 어떤 오류 번호인가?
- 첫 번째 `cat`이 끝난 뒤 다시 열면 열리는가?

**5단계. 생각해 봅니다.** `atomic_read`로 0인지 확인한 다음 `atomic_set`으로 1을 쓰면 왜 안 될까요? 두 프로세스가 동시에 확인하는 순간을 떠올려 봅니다. Lab 02 7절의 `count++` 예시와 같은 문제입니다.

**막히면:** `rmmod`가 `in use`로 실패하면 백그라운드 `cat`이 아직 장치를 열고 있는 것입니다. `jobs`로 확인하고 끝날 때까지 기다립니다.

##### **문제 5. read**

**1단계. TODO 4를 확인합니다.**

| TODO 위치 | 필요한 내용 |
| --- | --- |
| TODO 4 (`struct so2_device_data`) | `BUFSIZ` 크기의 `buffer`와, 그 안에 담긴 데이터 크기 `size` |
| TODO 4 (`so2_cdev_init`) | `buffer`를 `MESSAGE`로 채우고 `size` 설정 |
| TODO 4 (`so2_cdev_read`) | 남은 데이터만큼 사용자에게 복사하고 `*offset` 갱신 |
| TODO 4 (`so2_fops`) | `.read` 연결 |

**2단계. 복사할 양을 정합니다.** read에서 먼저 정할 것은 "이번에 몇 바이트를 줄 것인가"입니다.

- 사용자가 요청한 양: `size`
- 아직 안 읽은 양: 버퍼의 데이터 크기 - `*offset`

둘 중 작은 값만큼 `buffer + *offset`에서 복사합니다. 복사에는 6절의 함수를 쓰고, 실패하면 `-EFAULT`를 반환합니다. 복사한 만큼 `*offset`을 늘리고 그 양을 반환합니다.

**3단계. 실행합니다.**

```
insmod kernel/so2_cdev.ko
cat /dev/so2_cdev
```

`hello`가 출력되고 `cat`이 끝나면 성공입니다. 끝나지 않고 계속 출력되면 `Ctrl+C`로 멈춥니다.

**4단계. read 호출을 관찰합니다.** read 함수 맨 앞에 아래 줄을 잠시 넣고 다시 실행해 봅니다.

```
pr_info("read: size=%zu offset=%lld\n", size, *offset);
```

- `cat` 한 번에 read가 몇 번 불리는가? 각 호출의 `offset`은 얼마인가?
- 마지막 호출에서 무엇을 반환해야 `cat`이 끝나는가? 7절의 표와 연결합니다.

**5단계. 출력된 바이트를 자세히 봅니다.**

```
cat /dev/so2_cdev | od -c
```

`hello\n` 뒤에 다른 바이트가 더 있는가? init에서 `size`를 정할 때 `sizeof(MESSAGE)`를 썼다면 무엇이 포함되는지 생각해 봅니다.

**막히면:** `cat`이 끝나지 않으면 `*offset`을 갱신했는지, 남은 양을 계산할 때 `*offset`을 뺐는지 확인합니다.

##### **문제 6. write**

**1단계. TODO 5를 작성합니다.**

| TODO 위치 | 필요한 내용 |
| --- | --- |
| TODO 5 (`so2_cdev_write`) | 사용자 데이터를 `buffer`에 복사하고 `size` 갱신 |
| TODO 5 (`so2_fops`) | `.write` 연결 |

read와 방향만 반대입니다. 이번에는 6절의 `copy_from_user`를 씁니다. 버퍼는 `BUFSIZ`보다 크지 않으므로 그보다 많이 쓰려고 하면 들어갈 만큼만 복사합니다. 복사가 끝나면 `*offset`과 버퍼의 데이터 크기를 갱신하고, 복사한 양을 반환합니다.

**2단계. 실행합니다.**

```
insmod kernel/so2_cdev.ko
cat /dev/so2_cdev
echo "arpeggio" > /dev/so2_cdev
cat /dev/so2_cdev
```

**3단계. 결과를 확인합니다.**

- 두 번째 `cat`이 `arpeggio`를 출력하는가?
- `echo`는 몇 바이트를 썼는가? 줄바꿈 문자도 포함되는가? (`echo -n`과 비교해 봅니다.)
- 짧은 문자열을 쓴 뒤 읽으면, 이전에 있던 긴 문자열의 뒷부분이 남아 보이는가? 버퍼의 데이터 크기를 어떻게 갱신했는지와 연결합니다.

**생각해 볼 것:** write가 요청보다 적은 바이트 수를 반환하면 `echo`는 어떻게 동작할까요? 7절의 반환값 규칙을 떠올려 봅니다.

### **참고 자료**

##### **문제 7. ioctl**

**1단계. 명령 번호를 읽습니다.** `include/so2_cdev.h`를 열고 `MY_IOCTL_PRINT`의 정의를 8절의 `_IOC` 표와 비교합니다.

- 방향, magic number, 번호, 크기는 각각 무엇인가?
- `MY_IOCTL_SET_BUFFER`와 비교하면 무엇이 다른가?

**2단계. 테스트 프로그램을 읽습니다.** `user/so2_cdev_test.c`에서 `p` 옵션이 어떤 인자로 `ioctl()`을 부르는지 확인합니다. 이 파일도 같은 헤더를 include합니다.

**3단계. 수정 전에 호출해 봅니다.** 아직 `.unlocked_ioctl`을 연결하지 않은 상태에서 실행합니다.

```
insmod kernel/so2_cdev.ko
user/so2_cdev_test p
```

어떤 오류가 나오는지 적어 둡니다.

**4단계. TODO 6을 작성합니다.**

| TODO 위치 | 필요한 내용 |
| --- | --- |
| TODO 6 (`so2_cdev_ioctl`) | `cmd`가 `MY_IOCTL_PRINT`이면 `IOCTL_MESSAGE` 출력 |
| TODO 6 (`so2_fops`) | `.unlocked_ioctl` 연결 |

**5단계. 다시 실행합니다.**

```
dmesg -C
user/so2_cdev_test p
dmesg
```

`Hello ioctl`이 나오면 성공입니다.

**6단계. 결과를 해석합니다.**

- 3단계의 오류는 왜 나왔는가? `.unlocked_ioctl`이 없을 때 커널이 돌려주는 값을 생각해 봅니다.
- 모르는 명령이 들어오면 이 드라이버는 무엇을 반환하는가? 8절의 관례(`-ENOTTY`)와 같은가?

##### **추가 문제 - ioctl 확장과 대기 큐**

> 💡
> 추가 문제는 선택입니다. `EXTRA` 매크로를 켜야 관련 코드가 동작합니다. `kernel/Kbuild`에 `ccflags-y += -DEXTRA`를 추가하거나, `so2_cdev.c` 맨 위에 `#define EXTRA`를 넣으세요. `EXTRA`를 켜면 문제 4의 접근 제한이 빠지고, 장치 버퍼는 빈 상태로 시작합니다.

**7-1. ioctl로 버퍼 읽고 쓰기**

`MY_IOCTL_SET_BUFFER`는 사용자 버퍼를 장치 버퍼에 쓰고, `MY_IOCTL_GET_BUFFER`는 장치 버퍼를 사용자 버퍼로 읽어 옵니다. 크기는 헤더의 `BUFFER_SIZE`로 고정입니다. `arg`는 사용자 버퍼의 주소이므로 6절의 함수로 복사합니다.

```
user/so2_cdev_test s "hello ioctl"
user/so2_cdev_test g
cat /dev/so2_cdev
```

- ioctl로 쓴 내용을 `cat`으로도 읽을 수 있는가? 같은 버퍼를 쓰기 때문입니다.

**7-2. ioctl과 대기 큐**

장치 구조체에 대기 큐와 `flag`를 추가하고 init에서 초기화합니다. `MY_IOCTL_DOWN`은 `flag`가 0이 아닐 때까지 잠들고, `MY_IOCTL_UP`은 `flag`를 바꾸고 깨웁니다. 9절의 예시를 참고합니다.

```
user/so2_cdev_test d &   # 잠든 상태로 남음
ps                       # so2_cdev_test가 남아 있는지 확인
user/so2_cdev_test u     # 깨우면 위 프로세스가 끝남
jobs
```

- `d`로 잠든 프로세스를 `kill %1`로 끝내면 어떻게 되는가? `wait_event_interruptible`의 반환값과 연결합니다.

**7-3. O_NONBLOCK 읽기**

버퍼가 비어 있을 때 read는 두 가지로 동작해야 합니다. 파일이 `O_NONBLOCK`으로 열렸으면 바로 `-EAGAIN`을 반환하고, 아니면 데이터가 써질 때까지 대기 큐에서 잠듭니다. write는 데이터를 쓴 뒤 잠든 프로세스를 깨웁니다.

```
user/so2_cdev_test n                # 버퍼가 비었으므로 read 실패
cat /dev/so2_cdev &                 # 데이터가 올 때까지 잠듦
echo "data" > /dev/so2_cdev         # 위 cat이 깨어나 출력
user/so2_cdev_test n
```

- `cat`은 어떤 플래그로 장치를 여는가? `strace -e trace=openat cat /dev/so2_cdev`로 확인해 봅니다.
- `n` 옵션이 받은 오류 메시지는 어떤 오류 번호인가?
- [UPB SO2 Lab 03 - Character device drivers](https://linux-kernel-labs.github.io/refs/heads/master/so2/lab3-device-drivers.html)
- [Linux Device Drivers, 3rd Edition - Chapter 3. Char Drivers](https://lwn.net/Kernel/LDD3/)
- [QEMU — 개념과 동작 원리](https://www.notion.so/401f3fd7f7cd80c391e4e51768afb7ca)

---

### **나의 풀이·정리**
