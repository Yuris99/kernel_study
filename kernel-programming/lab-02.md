# Lab 02. Kernel API

- 제공 구분 · 공통

> 💡
> 이번 실습부터는 모듈 안에서 커널의 기능을 직접 사용합니다. 개념이 많으니 사전 지식을 먼저 천천히 읽고, 모르는 내용은 AI를 활용하거나 스터디원과 공유하며 하나씩 익혀 가세요!
> 우리 실습 환경에서 kernel_study 디렉토리까지 이동 후에,
> 반드시 git pull → make kernel 두 명령어를 실행 후에 아래 내용을 진행해주세요!

### **사전 지식**

### **1. 이번 실습의 목표**

Lab 01에서는 모듈을 **넣고 빼는 법**을 익혔습니다. 이번 실습에서는 모듈 안에서 **커널이 제공하는 함수(커널 API)로 실제 일을 하는 법**을 익힙니다.

| 주제 | 다루는 API | 문제 |
| --- | --- | --- |
| 메모리 할당 | `kmalloc`, `kfree` | 1, 3 |
| 실행 컨텍스트 | `schedule_timeout`, 스핀락 | 2 |
| 연결 리스트 | `struct list_head`, `list_add`, `list_for_each` | 4, 5 |
| 동기화 | spinlock, rwlock, `atomic_t` | 5, 6 |
| 모듈 간 함수 공유 | `EXPORT_SYMBOL` | 7 |

문제 3부터 7까지는 **프로세스 정보를 담는 리스트 하나를 단계적으로 키워 가는** 구조입니다.

```
3. 구조체 4개를 할당하고 해제한다
4. 그 구조체들을 연결 리스트로 묶는다
5. 리스트에 검색·중복 처리·만료를 붙인다
6. 리스트를 락으로 보호한다
7. 리스트 함수를 다른 모듈에 공개한다
```

### **2. 커널 코드는 무엇이 다른가**

커널은 혼자 b동작하는 프로그램이라 사용자 프로그램이 쓰는 C 라이브러리(libc)를 쓸 수 없습니다. 대신 커널이 같은 역할의 함수를 따로 제공합니다. 

→ 이유가 뭘까요? 알아두시면 좋습니다.

| 사용자 프로그램 | 커널 | 헤더 |
| --- | --- | --- |
| `printf` | `printk`, `pr_info` | `<linux/printk.h>` |
| `malloc`, `free` | `kmalloc`, `kfree` | `<linux/slab.h>` |
| `strcpy`, `memset` 등 | 같은 이름의 커널 버전 | `<linux/string.h>` |
| `sleep` | `schedule_timeout`, `msleep` | `<linux/sched.h>` |

#### **오류를 알리는 규칙**

커널 함수는 성공하면 `0`, 실패하면 **음수 오류 번호**를 반환합니다. 예를 들어 메모리가 부족하면 `-ENOMEM`, 인자가 잘못되면 `-EINVAL`입니다. Lab 01에서 init 함수가 음수를 반환하면 적재가 실패한다고 했던 것과 같은 규칙입니다.

#### **커널 스택은 작다**

함수의 지역 변수가 저장되는 스택이 x86-64에서 16KB 정도로 작습니다. 큰 배열을 지역 변수로 만들거나 재귀를 깊게 쓰면 안 되고, 큰 메모리는 `kmalloc`으로 할당합니다.

### **3. 실행 컨텍스트**

#### **잠든다는 것**

프로그램이 무언가를 기다리는 동안 CPU를 다른 프로세스에 넘겨주는 것을 **잠든다(sleep)**고 합니다. 커널 안에서도 마찬가지입니다.

```
set_current_state(TASK_INTERRUPTIBLE);  /* 나는 이제 잠들 것이다 */
schedule_timeout(5 * HZ);               /* 5초 동안 CPU를 다른 프로세스에 넘긴다 */
```

- `jiffies`: 부팅 이후 타이머가 몇 번 울렸는지 세는 전역 변수입니다. 커널의 시계 역할을 합니다.
- `HZ`: 1초 동안 타이머가 울리는 횟수입니다. 그래서 `5 * HZ`는 5초, `jiffies - 이전값 > 3 * HZ`는 "3초가 지났다"는 뜻입니다.

#### **두 가지 실행 컨텍스트**

커널 코드는 어떤 상황에서 실행되느냐에 따라 **잠들 수 있는지**가 달라집니다.

|  | 프로세스 컨텍스트 | 원자(atomic) 컨텍스트 |
| --- | --- | --- |
| 언제 | 시스템 콜, 모듈의 init·exit 함수, 커널 스레드 | 인터럽트 처리 중, **스핀락을 잡고 있는 동안** |
| 잠들기 | 가능 | **불가능** |
| 쓸 수 있는 것 | 대부분의 API | 잠들지 않는 API만 |

> ⚠️
> atomic 컨텍스트에서 잠들면 커널이 오류를 보고합니다. 어떤 API가 잠들 수 있는지 항상 확인하는 습관이 이번 실습의 핵심입니다.

잠들 수 있는 대표적인 API는 `schedule_timeout`, `msleep`, `mutex_lock`, 그리고 `GFP_KERNEL`로 호출한 `kmalloc`입니다. (엄청 많습니다)

### **4. 메모리 할당: kmalloc**

```
#include <linux/slab.h>

char *buf;

buf = kmalloc(4096, GFP_KERNEL);
if (buf == NULL)
	return -ENOMEM;
/* buf 사용 */
kfree(buf);
```

- 첫 번째 인자는 크기(바이트), 두 번째 인자는 **할당 방식(GFP 플래그)**입니다.
- 실패하면 `NULL`을 반환하므로 반드시 확인합니다.
- 할당한 메모리는 모듈이 제거되기 전에 `kfree`로 돌려줘야 합니다. 그러지 않으면 메모리가 새어 나갑니다.

| 함수·플래그 | 의미 |
| --- | --- |
| `GFP_KERNEL` | 메모리가 부족하면 확보될 때까지 **잠들 수 있음**. 프로세스 컨텍스트에서만 사용 |
| `GFP_ATOMIC` | **절대 잠들지 않음**. 원자 컨텍스트에서도 사용 가능하지만 실패할 가능성이 더 높음 |
| `kzalloc` | `kmalloc`과 같지만 할당한 메모리를 0으로 채움 |
| `kfree` | 메모리 해제. 어느 컨텍스트에서든 호출 가능 |

### **5. 커널 연결 리스트: list_head**

#### **일반 연결 리스트와의 차이**

보통 연결 리스트는 "노드가 데이터를 품는" 방식입니다. 커널은 반대로 **내 구조체 안에 연결 고리(**`struct list_head`**)를 넣는** 방식을 씁니다. 덕분에 어떤 구조체든 같은 리스트 함수로 다룰 수 있습니다.

```
#include <linux/list.h>

struct task_info {
	pid_t pid;
	unsigned long timestamp;
	struct list_head list;     /* 연결 고리 */
};

static struct list_head head;  /* 리스트의 시작점 */
```

```
head ⇄ [task_info: list] ⇄ [task_info: list] ⇄ [task_info: list] ⇄ (다시 head)
```

- `struct list_head`에는 앞(`prev`)과 뒤(`next`)를 가리키는 포인터 두 개만 있습니다. 데이터를 가리키지 않습니다.
- 리스트는 원형입니다. 마지막 원소의 `next`는 다시 `head`를 가리킵니다.
- `head`는 데이터 없이 시작점 역할만 하는 원소입니다.

#### **고리에서 구조체 찾기**

순회할 때 얻는 것은 `struct list_head *`, 즉 연결 고리의 주소입니다. 여기서 바깥 구조체(`task_info`)의 주소를 계산해 주는 것이 `list_entry`입니다. 내부적으로는 `container_of`와 `offsetof`를 사용하며, 문제 0에서 정의를 직접 찾아봅니다.

> 💡
> 구조체 안에 있는 내부 변수의 주소로 바깥 구조체의 주소를 계산하는 테크닉이 들어있습니다. 잘 확인해보시고 커널에서 어떻게 했는 지 파악해보시면 됩니다!

#### **주요 API**

| API | 하는 일 |
| --- | --- |
| `LIST_HEAD(name)` | 리스트 시작점을 선언하면서 초기화 |
| `INIT_LIST_HEAD(&head)` | 이미 선언된 시작점을 초기화 |
| `list_add(&new->list, &head)` | `head` 바로 뒤에 추가 (스택처럼 맨 앞에 쌓임) |
| `list_add_tail(&new->list, &head)` | `head` 바로 앞, 즉 맨 뒤에 추가 (큐처럼) |
| `list_del(&entry->list)` | 리스트에서 떼어 냄. 메모리 해제는 따로 해야 함 |
| `list_entry(ptr, type, member)` | 연결 고리 주소로 바깥 구조체 주소를 구함 |
| `list_for_each(p, &head)` | `p`를 커서로 리스트를 순회 |
| `list_for_each_safe(p, q, &head)` | 순회하면서 원소를 **지울 때** 사용. 커서 두 개 필요 |

```
struct list_head *p;
struct task_info *ti;

list_for_each(p, &head) {
	ti = list_entry(p, struct task_info, list);
	pr_info("pid=%d\n", ti->pid);
}
```

### **6. 프로세스 따라가기: current, parent, next_task**

Lab 01에서 본 `current`와 `struct task_struct`를 조금 더 씁니다.

| 표현 | 의미 |
| --- | --- |
| `current` | 지금 이 코드를 실행 중인 프로세스 |
| `current->pid` | 그 프로세스의 PID (`pid_t` 자료형) |
| `current->parent` | 부모 프로세스의 `task_struct` |
| `current->real_parent` | 실제로 이 프로세스를 만든 부모. 보통 `parent`와 같음 |
| `next_task(p)` | 커널의 전체 프로세스 리스트에서 `p` 다음 프로세스. `<linux/sched/signal.h>` |

커널은 모든 프로세스를 하나의 원형 리스트로 관리합니다. Lab 01 문제 7에서 전체 프로세스를 출력할 때 쓴 리스트와 같은 것입니다.

### **7. 동기화: 락**

#### **왜 필요한가**

- 여러 CPU가 동시에 커널 코드를 실행할 수 있습니다.
- 한 CPU에서도 커널 코드를 실행하던 중 다른 프로세스로 전환될 수 있습니다(커널 선점).

그래서 두 실행 흐름이 같은 리스트를 동시에 고치면 포인터가 꼬일 수 있습니다. 공유 데이터에 접근하는 구간(**임계 구역**)은 한 번에 하나만 들어가도록 **락**으로 보호합니다.

#### **락의 종류**

| 종류 | 기다리는 방식 | 쓸 수 있는 곳 | 주요 API |
| --- | --- | --- | --- |
| spinlock (`spinlock_t`) | 풀릴 때까지 CPU를 쓰며 계속 확인 | 어디서나 | `DEFINE_SPINLOCK`, `spin_lock`, `spin_unlock` |
| rwlock (`rwlock_t`) | spinlock과 같음 | 어디서나 | `DEFINE_RWLOCK`, `read_lock`/`read_unlock`, `write_lock`/`write_unlock` |
| mutex (`struct mutex`) | **잠들어서** 기다림 | 프로세스 컨텍스트만 | `DEFINE_MUTEX`, `mutex_lock`, `mutex_unlock` |

- **spinlock**은 짧게만 잡아야 하고, 잡고 있는 동안 **잠들면 안 됩니다.** 스핀락을 잡은 상태가 곧 atomic 컨텍스트입니다.
- **rwlock**은 읽기와 쓰기를 구분합니다. 읽기끼리는 동시에 들어갈 수 있고, 쓰기는 혼자만 들어갑니다. 데이터를 바꾸지 않고 보기만 하는 구간은 읽기, 바꾸는 구간은 쓰기입니다.
- 락을 잡았으면 **함수를 빠져나가는 모든 길**에서 풀어야 합니다. 중간에 `return`하는 경로도 포함됩니다.

#### **atomic_t**

정수 하나를 락 없이 안전하게 바꿀 수 있는 자료형입니다. 여러 CPU가 동시에 `count++`를 하면 값이 틀어질 수 있지만, `atomic_inc`는 한 번에 처리됩니다.

| API | 하는 일 |
| --- | --- |
| `atomic_set(&v, n)` | 값을 `n`으로 설정 |
| `atomic_read(&v)` | 값 읽기 |
| `atomic_inc(&v)`, `atomic_dec(&v)` | 1 증가, 1 감소 |
|  |  |

### **8. 모듈끼리 함수 공유: EXPORT_SYMBOL**

Lab 01 문제 4에서는 파일 두 개를 **한 모듈로** 묶어 함수를 공유했습니다. 이번에는 **서로 다른 모듈** 사이에서 함수를 공유합니다.

```
/* 제공하는 모듈 */
void my_func(void)
{
	...
}
EXPORT_SYMBOL(my_func);

/* 사용하는 모듈 */
extern void my_func(void);
```

- 커널은 함수·변수 이름과 주소를 **심볼 테이블**로 관리합니다. 게스트의 `/proc/kallsyms`에서 볼 수 있습니다.
- 다른 모듈이 쓸 수 있는 심볼은 `EXPORT_SYMBOL`로 공개한 것뿐입니다.
- `static` 함수는 그 파일 안에서만 보이므로 공개할 수 없습니다.
- 빌드 마지막 단계의 `modpost`가 사용하는 심볼이 어디서 공개되었는지 확인합니다. 찾지 못하면 `undefined` 오류가 납니다.
- 다른 모듈의 심볼을 쓰는 모듈은 그 모듈에 **의존**하게 됩니다. `lsmod`의 `Used by` 열에서 의존 관계가 보입니다.

### **9. 커널 오류 보고: BUG와 Call Trace**

Lab 01의 oops 외에도 커널은 규칙 위반을 발견하면 보고를 남깁니다. 아래는 형태를 보여 주기 위해 만든 예시입니다.

```
BUG: scheduling while atomic: insmod/123/0x00000002
Modules linked in: demo(O+)
CPU: 0 PID: 123 Comm: insmod Tainted: G           O      5.15.2-kernel-study
Call Trace:
 <TASK>
 dump_stack_lvl+0x45/0x5b
 __schedule_bug.cold+0x4b/0x5c
 __schedule+0x5a0/0x6f0
 schedule+0x4e/0xb0
 schedule_timeout+0x8a/0x150
 demo_init+0x3d/0x1000 [demo]
 do_one_initcall+0x44/0x1d0
 ...
```

| 부분 | 읽는 법 |
| --- | --- |
| `BUG: scheduling while atomic` | 원자 컨텍스트에서 잠들려고 했다 |
| `insmod/123/0x00000002` | 프로세스 이름 / PID / 선점 카운트(0이 아니면 원자 컨텍스트) |
| `Modules linked in` | 당시 적재된 모듈. `+`는 지금 적재 중이라는 뜻 |
| `Call Trace` | 위가 가장 최근 호출입니다. **아래에서 위로** 읽으면 호출 순서가 됩니다 |

`BUG: sleeping function called from invalid context`도 비슷한 보고입니다. 잠들 수 있는 함수를 원자 컨텍스트에서 **부르는 순간** 경고합니다.

### **10. 자가 점검 질문**

- 커널 모듈에서 `malloc` 대신 무엇을 쓰며, 두 번째 인자는 왜 필요한가?
- 프로세스 컨텍스트와 원자 컨텍스트의 차이는 무엇인가? 스핀락을 잡은 상태는 어느 쪽인가?
- `GFP_KERNEL`과 `GFP_ATOMIC`은 각각 언제 쓰는가?
- `struct list_head`가 데이터를 가리키지 않는데 어떻게 구조체를 찾아가는가?
- 순회하며 원소를 지울 때 왜 `_safe` 버전이 필요할까?
- spinlock과 mutex는 기다리는 방식이 어떻게 다른가?
- 다른 모듈의 함수를 쓰려면 제공하는 모듈에서 무엇을 해야 하는가?

### **실습 진행 가이드**

Lab 02부터 실습을 받고 빌드하는 방식이 바뀝니다. 바뀐 점을 먼저 익힌 뒤 문제별 순서를 따라가세요.

#### **Lab 02부터 바뀌는 점**

|  | Lab 01 | Lab 02부터 |
| --- | --- | --- |
| 실습 받기 | `git pull` 후 바로 `labs/`에서 풂 | `git pull` 후 `make skels`로 스켈레톤 생성 |
| 빌드 단위 | 문제 하나씩 | **실습 전체를 한 번에** |
| 정답 | 저장소에 없음 | `templates/`에 있음 |
| 풀이 파일 | Git이 관리 (pull 충돌 가능) | Git에서 제외 (pull과 충돌하지 않음) |

```
[Ubuntu VM] make skels LAB=lab02-kernel-api        (처음 한 번: 스켈레톤 생성)
     ↓ labs/lab02-kernel-api/문제이름 아래 소스 수정
     ↓ make lab LAB=lab02-kernel-api                (전체 빌드하고 전달할 파일 준비)
     ↓ make update-image                            (게스트 디스크에 반영)
     ↓ make boot                                    (게스트 부팅)
[게스트]   /root/labs/lab02-kernel-api/문제이름 에서 실행
     ↓ poweroff                                     (게스트 종료)
[Ubuntu VM] 다시 소스 수정
```

- 풀이는 항상 `labs/lab02-kernel-api/`에서 합니다. `templates/`의 파일은 정답이므로 **절대 고치지 않습니다**.
- 막혔을 때나 다 풀고 나서 정답을 보면 됩니다.

#### **make skels가 하는 일**

`templates/`에는 정답이 든 원본이 있고, 정답 줄 위에 표시가 달려 있습니다.

```
/* TODO 1/2: Allocate task_info and add it to list */
여기에 두줄로
정답 코드가 들어있습니다.
```

`TODO 1/2`는 "1번 TODO이고 이 아래 2줄이 정답"이라는 뜻입니다. `make skels`는 정답 줄을 지우고 표시를 `TODO 1`로 바꿔 `labs/`에 저장합니다.

```
/* TODO 1: Allocate task_info and add it to list */
이곳에 코드를 작성하시면 됩니다
```

#### **Makefile로 모듈 빌드하기**

> 💡
> 아래 소개하는 Makefile로 모듈을 빌드하는 방법은 커널 소스 밖에서 모듈을 만들 때 쓰는 정석적인 방법 중 하나입니다. 실제 드라이버나 모듈 예제에서도 이 형태의 Makefile을 흔히 볼 수 있습니다. make로 .ko 파일을 만들고 insmod로 적재하는 것이 기본 흐름입니다. 우리 실습 환경에서는 모듈을 QEMU 게스트로 옮기는 과정이 더 필요해서, 빌드와 전달을 한 번에 하는 make lab을 함께 사용합니다. 처음 1번 과제만 아래 내용을 따라 해보시고, 그 이후는 make lab을 이용하시면 됩니다!

긴 명령을 매번 치지 않도록, 같은 명령을 `Makefile`에 적어 둘 수 있습니다. 실습 디렉토리(`labs/lab02-kernel-api/`)에는 아래 `Makefile`이 들어 있습니다.

```
KDIR ?= $(CURDIR)/../../linux-5.15.2
KCC ?= gcc-11

all:
	$(MAKE) -C $(KDIR) ARCH=x86 CC=$(KCC) HOSTCC=$(KCC) M=$(CURDIR) modules

clean:
	$(MAKE) -C $(KDIR) ARCH=x86 CC=$(KCC) HOSTCC=$(KCC) M=$(CURDIR) clean
```

| 부분 | 의미 |
| --- | --- |
| `KDIR ?= ...` | 커널 소스 위치. `?=`는 값이 없을 때만 정한다는 뜻이라 `make KDIR=경로`로 바꿀 수 있음 |
| `KCC ?= gcc-11` | 커널을 빌드한 것과 같은 컴파일러 |
| `$(CURDIR)` | `make`를 실행한 디렉토리. 여기서는 `labs/lab02-kernel-api/` |
| `all:` | 대상 없이 `make`만 치면 실행되는 첫 번째 대상 |
| `$(MAKE) -C $(KDIR) ... M=$(CURDIR) modules` | 위에서 직접 실행한 명령과 같음 |
| `clean:` | `make clean`으로 빌드 결과(`.o`, `.ko` 등)를 지움 |

```
cd labs/lab02-kernel-api
make          # 모든 문제 빌드
make clean    # 빌드 결과 삭제
```

- **Makefile과 Kbuild의 역할:** `make` 한 번에 이 디렉토리를 두 번 들르고, 들를 때마다 읽는 파일이 다릅니다.

```
① 내가 make 실행 → 이 디렉토리의 Makefile을 읽고 아래 명령을 실행
     make -C linux-5.15.2 ... M=labs/lab02-kernel-api modules
② 커널 빌드 시스템이 M=의 디렉토리로 다시 와서 Kbuild를 읽음
     obj-m += 1-mem/ ... 7-list-test/
③ 각 문제 디렉토리의 Kbuild를 읽고 컴파일
     1-mem/Kbuild: obj-m = mem.o → mem.ko 생성
```

`Makefile`은 사람이 `make`를 쳤을 때 "커널 빌드 시스템을 이 디렉토리 대상으로 실행하라"고 전해 주는 역할이고, `Kbuild`는 커널 빌드 시스템이 읽는 빌드 목록입니다. `obj-m` 같은 문법은 커널 빌드 시스템 안에서만 의미가 있어서, `Kbuild`만 있고 `Makefile`이 없으면 이 디렉토리에서 `make`를 쳐도 빌드가 되지 않습니다.

- **명령 줄 앞은 반드시 Tab입니다.** `$(MAKE) ...` 줄 앞을 스페이스로 띄우면 `missing separator` 오류가 납니다. 직접 작성할 때 주의하세요.
- **바뀐 파일만 다시 컴파일합니다.** 문제 1만 고치고 `make`하면 `CC [M]` 줄이 `1-mem`에 대해서만 나오고, 나머지 `.ko`는 이전 것이 그대로 남습니다.
- **게스트로 전달하지는 않습니다.** 빌드만 확인할 때 쓰고, 게스트에서 테스트할 때는 `kernel-utils/`에서 `make lab LAB=lab02-kernel-api`를 사용합니다.

정리하면, 위의 makefile로 make 후에는 아래 흐름으로 진행됩니다.

예를 들어, 4번 과제의 코드를 수정한다고 하면,

- makefile 방식 

```
vim labs/lab02-kernel-api/4-list/list.c  //이 파일을 수정했다고 가정하겠습니다.
cd labs/lab02-kernel-api // 해당 디렉토리로 이동합니다.
make // 아까 만들어둔 makefile로 커널 모듈을 빌드합니다.
cd ../..       // kernel-utils로 돌아옵니다 
make stage LAB=lab02-kernel-api // overlay에 복사합니다(qemu 디스크에 복사하려고)
make update-image // qemu 디스크에 반영
make boot //부팅
```

- make lab (우리 스터디에서 위의 과정을 간소화한 버전입니다. )

```
vim labs/lab02-kernel-api/4-list/list.c   //  코드 수정
make lab LAB=lab02-kernel-api             //  빌드 + overlay로 복사
make update-image                         //  qemu 디스크에 반영
make boot
```

#### **전체 빌드 오류 읽는 법**

여러 문제를 한 번에 빌드하므로 메시지의 **파일 경로**로 어느 문제인지 먼저 확인합니다.

```
labs/lab02-kernel-api/3-memory/memory.c:30:9: warning: ...
labs/lab02-kernel-api/4-list/list.c:45:2: error: ...
```

- `warning`은 빌드를 멈추지 않습니다. 풀기 전 스켈레톤에서 경고가 나오는 것은 정상일 수 있습니다.
- `error`가 하나라도 있으면 전체 빌드가 실패합니다. Lab 01처럼 맨 위의 `error`부터 봅니다.
- `ERROR: modpost: "이름" [경로/모듈.ko] undefined!`는 그 모듈이 쓰는 심볼을 어디서도 찾지 못했다는 뜻입니다. 문제 7에서 직접 만나게 됩니다.

#### **게스트에서 로그와 심볼 보는 법**

```
dmesg -C                       # 이전 로그 지우기 (root)
insmod 파일이름.ko
dmesg                          # 방금 생긴 메시지만 보임
grep 이름 /proc/kallsyms       # 커널 심볼 테이블에서 이름 찾기
```

`/proc/kallsyms`의 각 줄은 주소, 심볼 종류, 이름, 그리고 모듈에 속한 심볼이면 `[모듈이름]` 순서입니다.

#### **게스트가 멈췄을 때**

락을 잘못 쓰면 게스트가 응답하지 않을 수 있습니다. QEMU를 실행한 터미널에서 `Ctrl-A`를 누르고 손을 뗀 뒤 `X`를 누르면 QEMU가 종료됩니다. 그다음 `make boot`로 다시 부팅합니다.

### **문제 진행 안내**

#### **문제 설명 요약**

각 문제가 무엇을 하는지와 목표를 정리했습니다. 실행 명령은 저장소의 `templates/lab02-kernel-api/README.md`를 참고하세요.

**문제 0. 코드 탐색** · 코드 작성 없음

- **무엇을 하나요:** 커널 소스에서 연결 리스트와 관련된 정의를 직접 찾아 읽습니다.
- **목표:** `list_head`가 데이터를 가리키지 않는데도 `list_entry`가 바깥 구조체를 찾아내는 원리를 설명할 수 있어야 합니다.
- **해야 할 일:**
    1. `linux-5.15.2/`에서 `struct list_head`, `INIT_LIST_HEAD`, `list_add`, `list_for_each`, `list_entry`의 정의를 찾습니다.
    2. `container_of`와 `offsetof`의 정의를 찾습니다.
    3. 찾은 내용을 자기 말로 정리합니다.

**문제 1. 메모리 할당** · `1-mem` · 실행·관찰

- **무엇을 하나요:** `kmalloc`으로 메모리를 할당하고 그 안의 내용을 출력하는 모듈을 실행합니다.
- **목표:** `kmalloc`의 사용법과 할당한 메모리의 상태를 확인합니다.
- **해야 할 일:**
    1. 스켈레톤을 생성하고 전체 빌드 후 부팅합니다.
    2. `mem.c`에서 할당 크기, GFP 플래그, 해제 위치를 확인합니다.
    3. 모듈을 적재하고 `dmesg`로 출력을 확인합니다.
    4. 모듈을 제거합니다.

**문제 2. atomic 컨텍스트에서 sleep하기** · `2-sched-spin` · 코드 수정·분석

- **무엇을 하나요:** 5초 동안 sleep하는 코드를 스핀락으로 감싸 일부러 규칙을 어깁니다.
- **목표:** 커널이 남기는 보고를 읽고, **스핀락을 잡은 채 잠들면 안 되는 이유**를 설명합니다.
- **해야 할 일:**
    1. 커널 설정을 확인합니다.
    2. 수정 전 모듈을 적재·제거해 정상 동작을 봅니다.
    3. `TODO 0`에 스핀락 코드를 작성합니다.
    4. 다시 빌드해 적재하고 `dmesg`의 보고를 읽습니다.
    5. Call Trace에서 원인이 된 호출을 찾습니다.

**문제 3. 커널 메모리 다루기** · `3-memory` · 코드 작성

- **무엇을 하나요:** 프로세스 정보를 담는 **구조체 4개를 할당하고, 출력한 뒤 해제**합니다.
- **목표:** `kmalloc`/`kfree`를 직접 쓰고, `current`에서 부모와 다음 프로세스를 따라가 봅니다.
- **해야 할 일:**
    1. TODO 1: 구조체 하나를 할당하고 채우는 함수를 작성합니다.
    2. TODO 2: 현재·부모·다음·그다음 프로세스에 대해 구조체를 만듭니다.
    3. TODO 3: 4개 구조체의 값을 출력합니다.
    4. TODO 4: 4개 구조체를 해제합니다.
    5. 적재·제거하고 출력된 PID가 어떤 프로세스인지 확인합니다.

**문제 4. 커널 리스트** · `4-list` · 코드 작성

- **무엇을 하나요:** 문제 3의 구조체를 **연결 리스트로 관리**합니다.
- **목표:** 리스트에 원소를 추가하고, 순회하며 안전하게 모두 지울 수 있어야 합니다.
- **해야 할 일:**
    1. `list.c`에서 이미 작성된 리스트 코드를 읽습니다.
    2. TODO 1: 원소를 할당해 리스트에 추가합니다.
    3. TODO 2: 리스트의 모든 원소를 지우고 해제합니다.
    4. 적재·제거하고 출력된 리스트를 확인합니다.

**문제 5. 프로세스 정보 리스트** · `5-list-full` · 코드 작성

- **무엇을 하나요:** 리스트에 검색, 중복 처리, 오래된 원소의 만료를 더합니다.
- **목표:** 같은 PID를 다시 넣으면 기존 원소가 갱신되고, 오래된 원소가 만료로 지워지는 동작을 이해합니다.
- **해야 할 일:**
    1. `list-full.c`에서 중복 처리와 만료 코드를 읽습니다.
    2. TODO 1: PID로 원소를 찾는 함수를 작성합니다.
    3. TODO 2: 원소 하나가 만료되지 않도록 만듭니다.
    4. 적재·제거하고 만료 전후의 리스트를 비교합니다.

**문제 6. 리스트 동기화** · `6-list-sync` · 코드 작성

- **무엇을 하나요:** 문제 5의 리스트를 **spinlock이나 rwlock**으로 보호합니다.
- **목표:** 각 구간이 읽기인지 쓰기인지 판단해 락을 걸고, 모든 경로에서 락을 풉니다.
- **해야 할 일:**
    1. 사용할 락을 고르고 정의합니다.
    2. 리스트에 접근하는 구간마다 락을 잡고 풉니다.
    3. 중간에 `return`하는 경로를 확인합니다.
    4. 적재·제거해 문제 5와 같게 동작하는지 확인합니다.

**문제 7. 다른 모듈에서 리스트 사용** · `7-list-test` · 코드 수정

- **무엇을 하나요:** 문제 6의 함수를 공개하고, 별도의 테스트 모듈에서 호출합니다.
- **목표:** `EXPORT_SYMBOL`로 모듈 간 함수를 공유하고, 두 모듈의 의존 관계와 올바른 제거 순서를 설명합니다.
- **해야 할 일:**
    1. 테스트 모듈의 호출 주석을 풀고, 공개 전에 빌드하면 어떻게 되는지 봅니다.
    2. `6-list-sync`에서 함수 세 개를 공개합니다.
    3. `6-list-sync`의 만료 방지 코드를 지웁니다.
    4. 빌드하고 `/proc/kallsyms`에서 심볼을 확인합니다.
    5. 두 모듈을 적재하고 `lsmod`로 의존 관계를 봅니다.
    6. 두 가지 순서로 제거를 시도해 결과를 비교합니다.

#### **문제 진행 과정**

##### **들어가기 전 - 코드 탐색**

> 💡
> 메인 페이지에 소개드린 ctags나 cscope를 이용해봐도 좋고, 혹은 [elixir.bootlin.com](http://elixir.bootlin.com/) 에서 직접 확인해보셔도 됩니다!
> list.h는 굉장히 많이 사용되는 헤더 파일 중 하나입니다! list의 추가, 삭제 등 다양한 함수가 정의되어 있으니, 확인해보고 이번 실습에서 사용하시면 됩니다. 함수 내부는 생각보다 간단한게 많습니다!

**1단계. 리스트 구조체를 찾습니다.** Ubuntu VM의 `kernel-utils/linux-5.15.2/`에서 실행합니다.

```
grep -rn "struct list_head {" include/linux/
```

결과로 나온 파일을 열어 멤버가 무엇인지 확인합니다.

**2단계. 리스트 함수와 매크로를 찾습니다.**

```
grep -n "INIT_LIST_HEAD\|void list_add(" include/linux/list.h
grep -n "define list_for_each(\|define list_entry(" include/linux/list.h
```

`list_add`가 결국 어떤 함수를 부르는지, `list_for_each`가 어떤 `for` 문으로 바뀌는지 따라가 봅니다.

**3단계. **`container_of`**와 **`offsetof`**를 찾습니다.**

```
grep -rn "define container_of(" include/linux/
grep -rn "define offsetof(" include/linux/
```

`list_entry`가 `container_of`로 바뀐다는 것을 확인한 뒤, `container_of`가 멤버의 주소와 `offsetof`로 무엇을 계산하는지 봅니다. 정의 안의 `typeof`나 `BUILD_BUG_ON` 같은 검사 코드는 넘기고 실제 계산하는 줄에 집중합니다. [No access](https://www.notion.so/40cf3fd7f7cd8039bb50cbf620045494#40cf3fd7f7cd8039bb50cbf620045494)나 [No access](https://www.notion.so/40cf3fd7f7cd800390e6f5eab0430bd3#40cf3fd7f7cd800390e6f5eab0430bd3)를 쓰면 정의 사이를 쉽게 이동할 수 있습니다.

**4단계. 답을 적어 봅니다.** 아래 질문에 각각 한두 문장으로 답합니다.

- `struct list_head`에는 무엇이 들어 있는가?
- `offsetof(type, member)`는 무엇을 계산하는가?
- `container_of(ptr, type, member)`는 그 값을 어떻게 사용해 바깥 구조체를 찾는가?

##### **문제 1. 메모리 할당**

**1단계. 스켈레톤을 만들고 빌드합니다.** Ubuntu VM의 `kernel-utils/`에서 실행합니다. `make skels`는 처음 한 번만 실행하면 됩니다.

```
make skels LAB=lab02-kernel-api
make lab LAB=lab02-kernel-api
make update-image
make boot
```

`make lab`의 출력에 `.ko` 파일 7개가 만들어졌다는 줄과 `Staged`로 시작하는 줄이 있으면 성공입니다.

**2단계. 소스를 읽습니다.** Ubuntu VM에서 `labs/lab02-kernel-api/1-mem/mem.c`를 열고 아래 표의 답을 생각해 봅니다.

| 확인할 것 |
| --- |
| 할당 크기 |
| GFP 플래그 |
| 할당 실패 시 처리 |
| 해제하는 함수와 위치 |
| 출력하는 내용 |

**3단계. 적재하고 출력을 봅니다.** 게스트에서 실행합니다.

```
cd /root/labs/lab02-kernel-api/1-mem
dmesg -C
insmod mem.ko
dmesg
rmmod mem
```

**4단계. 결과를 해석합니다.** 출력된 문자가 어디서 온 값인지 생각합니다. 소스에서 할당한 메모리에 값을 쓰는 코드가 있는지 확인하고, 4절의 `kmalloc`과 `kzalloc` 설명과 연결합니다. 적재·제거를 몇 번 반복해 출력이 같은지도 봅니다.

**5단계. 출력 모양을 봅니다.** 글자가 한 줄로 이어져 나오는지, 한 줄에 하나씩 나오는지 확인합니다. 한 줄로 이어지지 않는다면 커널 소스에서 `KERN_CONT`와 `pr_cont`를 찾아 이유를 생각합니다.

**막히면:** 출력이 거의 없거나 매번 다를 수 있습니다. 이상한 것이 아니라 그 자체가 관찰할 내용입니다.

##### **문제 2. atomic 컨텍스트에서 sleep 하면 벌어지는 일**

**1단계. 커널 설정을 확인합니다.** 실습 진행 가이드의 커널 설정 확인을 먼저 합니다. 이 설정이 없으면 이 문제에서 아무것도 관찰할 수 없습니다.

**2단계. 수정 전 동작을 봅니다.** `sched-spin.c`를 읽고, 게스트에서 그대로 적재·제거합니다.

```
cd /root/labs/lab02-kernel-api/2-sched-spin
dmesg -C
time insmod sched-spin.ko
dmesg
rmmod sched_spin
```

`time`으로 적재에 몇 초 걸리는지 확인합니다. 3절의 `schedule_timeout` 설명과 맞는지 봅니다. 모듈 이름의 `-`는 `lsmod`와 `rmmod`에서 `_`가 됩니다.

**3단계. TODO 0을 작성합니다.** 두 TODO 0에는 대기 구간 앞에서 스핀락을 잡고, 뒤에서 푸는 코드가 필요합니다. 7절의 표에서 API를 찾아 작성하세요. 락 변수와 초기화는 이미 소스에 있습니다.

**4단계. 다시 빌드하고 적재합니다.** 게스트를 종료하고 Ubuntu VM에서 `make lab LAB=lab02-kernel-api`, `make update-image`, `make boot`를 실행합니다. 게스트에서 다시 적재한 뒤 로그를 봅니다.

```
dmesg -C
insmod sched-spin.ko
dmesg
```

**5단계. 보고를 읽습니다.** 9절의 예시와 비교하며 읽습니다.

- 첫 줄의 `BUG:` 뒤에 무엇이라고 나오는가?
- 프로세스 이름, PID, 선점 카운트는 무엇인가?
- Call Trace를 아래에서 위로 읽을 때, 이 모듈의 함수는 어디에 있고 그다음에 무엇을 호출했는가?

**6단계. 원인을 정리합니다.** 스핀락을 잡은 상태가 어떤 컨텍스트인지, 그 상태에서 무엇을 했는지 연결해 설명합니다. 그리고 정말로 기다려야 한다면 스핀락 대신 무엇을 써야 하는지 7절의 표에서 찾습니다.

**7단계. 게스트를 재부팅합니다.** 커널이 규칙 위반을 보고한 뒤에는 상태가 정상이 아닐 수 있으므로 다음 문제로 넘어가기 전에 재부팅합니다.

**막히면:** 4단계에서 아무 보고도 나오지 않으면 1단계의 커널 설정을 다시 확인합니다. 설정을 바꿨다면 커널 재빌드와 `make update-image`를 했는지도 확인합니다.

##### **문제 3. 커널 메모리 다루기**

**1단계. 구조와 TODO를 확인합니다.** `memory.c`를 열고 `struct task_info`의 멤버와 전역 변수 `ti1`~`ti4`를 확인합니다. TODO를 위에서부터 읽고, 각 위치에 필요한 내용을 작성하세요.

| TODO 위치 | 필요한 내용 |
| --- | --- |
| TODO 1 (`task_info_alloc`) | 구조체 하나를 할당하고, 실패하면 `NULL` 반환, 성공하면 `pid`와 `timestamp` 채우기 |
| TODO 2 (`memory_init`) | 현재·부모·다음·그다음 프로세스의 PID로 `task_info_alloc`을 호출해 `ti1`~`ti4`에 저장 |
| TODO 3 (`memory_exit`) | 4개 구조체의 `pid`와 `timestamp` 출력 |
| TODO 4 (`memory_exit`) | 4개 구조체 해제 |

`timestamp`에는 2절의 커널 시계를 넣습니다. 다음 프로세스는 6절의 `next_task`를 사용하고, 그다음 프로세스는 이 함수를 한 번 더 적용하면 됩니다.

**2단계. 빌드합니다.** 전체 빌드에서 오류가 나오면 경로가 `3-memory`인 메시지부터 봅니다.

**3단계. 실행합니다.** 출력은 제거할 때 나옵니다.

```
cd /root/labs/lab02-kernel-api/3-memory
echo $$
dmesg -C
insmod memory.ko
rmmod memory
dmesg
```

`echo $$`는 지금 쓰고 있는 셸의 PID를 보여 줍니다.

**4단계. PID를 해석합니다.**

- 현재 프로세스는 무엇인가? 이 모듈의 init 함수를 실행시킨 프로그램을 떠올려 봅니다.
- 부모 프로세스의 PID는 `echo $$`의 값과 같은가?
- 다음 프로세스와 그다음 프로세스의 PID는 무엇인가? 가장 최근에 만들어진 프로세스가 전체 프로세스 리스트의 어디에 있을지 생각해 봅니다.
- `ps -e | head`로 그 PID들이 어떤 프로세스인지 확인합니다.

**5단계. **`parent`**와 **`real_parent`**를 비교합니다.** `linux-5.15.2/include/linux/sched.h`의 `struct task_struct`에서 두 멤버의 주석을 읽고, 두 값이 달라지는 경우를 `ptrace`와 연결해 정리합니다.

**막히면:** `rmmod`에서 oops가 나면 출력하려는 구조체가 할당되지 않은 것입니다. TODO 2를 채웠는지, TODO 1이 할당한 구조체를 반환하는지 확인합니다.

##### **문제 4. 커널 리스트**

**1단계. 이미 작성된 코드를 읽습니다.** `list.c`에서 아래를 찾아봅니다.

- `struct task_info` 안의 연결 고리 멤버
- 리스트 시작점과, 그 시작점을 초기화하는 위치
- `task_info_print_list`에서 `list_for_each`와 `list_entry`를 쓰는 방법

`task_info_print_list`는 5절의 순회 예시와 같은 모양입니다. TODO를 작성할 때 참고합니다.

**2단계. TODO를 작성합니다.**

| TODO 위치 | 필요한 내용 |
| --- | --- |
| TODO 1 (`task_info_add_to_list`) | `task_info_alloc`으로 원소를 만들어 리스트 시작점에 연결 |
| TODO 2 (`task_info_purge_list`) | 리스트를 순회하며 원소를 하나씩 리스트에서 떼어 내고 해제 |

TODO 2는 순회하면서 원소를 지우므로 5절의 표에서 알맞은 순회 매크로를 고릅니다. 필요한 커서 변수는 이미 함수 안에 선언되어 있습니다.

**3단계. 실행합니다.**

```
cd /root/labs/lab02-kernel-api/4-list
dmesg -C
insmod list.ko
rmmod list
dmesg
```

**4단계. 결과를 확인합니다.**

- `before exiting` 뒤에 나온 원소의 순서는 `task_info_add_for_current`에서 추가한 순서와 같은가, 반대인가? 5절의 `list_add` 설명과 연결합니다.
- 원소가 한 줄씩 따로 출력된다면 문제 1의 5단계와 같은 이유입니다.

**막히면:** `rmmod`할 때 oops가 나면 TODO 2를 확인합니다. 원소를 해제한 뒤에 그 원소의 `next`를 읽으면 이미 해제된 메모리를 읽게 됩니다. 일반 순회 매크로와 `_safe` 매크로가 각각 언제 다음 원소를 기억하는지 비교해 봅니다.

##### **문제 5. 프로세스 정보 리스트**

**1단계. 바뀐 부분을 읽습니다.** `labs/lab02-kernel-api/`에서 문제 4와 비교합니다.

```
diff 4-list/list.c 5-list-full/list-full.c
```

- `struct task_info`에 추가된 멤버는 무엇인가?
- `task_info_add_to_list`는 이미 있는 PID를 만나면 무엇을 하는가?
- `task_info_remove_expired`는 어떤 조건의 원소를 지우는가? 3절의 `jiffies`와 `HZ` 설명으로 조건을 읽어 봅니다.
- init 함수 마지막의 대기는 몇 초인가? 그러면 제거할 때 원소들은 만료 조건을 만족하는가?

**2단계. TODO를 작성합니다.**

| TODO 위치 | 필요한 내용 |
| --- | --- |
| TODO 1 (`task_info_find_pid`) | 리스트를 순회하며 `pid`가 같은 원소를 찾으면 반환. 끝까지 없으면 `NULL` |
| TODO 2 (`list_full_exit`) | 리스트 원소 하나를 꺼내 `count`를 만료 조건에 걸리지 않을 만큼 크게 설정 |

TODO 2에서 원소 하나는 리스트 시작점의 `next`나 `prev`가 가리키는 연결 고리로 구할 수 있습니다. 연결 고리에서 구조체를 구하는 방법과 `atomic_t`의 값을 바꾸는 API는 5절과 7절에 있습니다.

**3단계. 실행합니다.** 적재에 5초 정도 걸립니다.

```
cd /root/labs/lab02-kernel-api/5-list-full
dmesg -C
insmod list-full.ko
rmmod list_full
dmesg
```

**4단계. 두 리스트를 비교합니다.** `after first add`와 `after removing expired`의 원소를 비교합니다. 남은 원소가 TODO 2에서 고른 원소인지 확인합니다.

**5단계. 생각해 봅니다.** 이 모듈에서 같은 PID가 다시 추가되는 경우는 언제일까요? 다음 문제 7에서 다른 모듈이 같은 함수를 한 번 더 부르는 상황을 떠올려 봅니다.

##### **문제 6. 리스트 동기화**

**1단계. 바뀐 부분을 읽습니다.** `labs/lab02-kernel-api/`에서 문제 5와 비교합니다.

```
diff 5-list-full/list-full.c 6-list-sync/list-sync.c
```

TODO 주석이 어디에 생겼는지, 어떤 함수에서 `static`이 빠졌는지 확인합니다. `static`이 빠진 이유는 문제 7에서 알게 됩니다.

**2단계. 락을 고르고 정의합니다.** 첫 번째 TODO 1에는 7절의 spinlock이나 rwlock 중 하나를 정적으로 정의하는 코드가 필요합니다. 이 리스트에 읽기만 하는 구간이 있는지 보고 고릅니다.

**3단계. 구간마다 읽기·쓰기를 판단합니다.** TODO 1이 있는 구간을 아래 표로 정리한 뒤 락 코드를 작성하세요. rwlock을 골랐다면 판단에 따라 읽기·쓰기 API를 다르게 씁니다.

| 함수 | 구간에서 하는 일 | 읽기 / 쓰기 |
| --- | --- | --- |
| `task_info_add_to_list` (앞부분) | PID 검색, 찾으면 값 갱신 |  |
| `task_info_add_to_list` (뒷부분) | 새 원소 추가 |  |
| `task_info_print_list` | 리스트 출력 |  |
| `task_info_remove_expired` | 만료 원소 삭제 |  |
| `task_info_purge_list` | 전체 삭제 |  |

**4단계. 모든 출구를 확인합니다.** `/* TODO: Guess why this comment was added here */` 주석이 있는 위치를 봅니다. 그 바로 아래에서 함수가 어떻게 끝나는지, 그때 3단계에서 잡은 락은 어떤 상태인지 생각하고 필요한 코드를 작성합니다.

**5단계. 할당 위치를 봅니다.** `task_info_add_to_list`에서 `task_info_alloc`이 락 구간 밖에서 호출되는 이유를 생각합니다. `task_info_alloc`이 쓰는 GFP 플래그와 문제 2를 떠올려 봅니다.

**6단계. 실행하고 비교합니다.** 문제 5와 같은 방법으로 실행하고 출력이 같은지 확인합니다. 모듈 이름은 `list_sync`입니다.

**7단계. 생각해 봅니다.** 원문은 "코드가 아니라 데이터를 잠가라"라고 합니다. 이 문제에서 락이 보호하는 것이 함수인지 리스트인지 생각해 보고 한두 문장으로 정리합니다.

**막히면:** 적재하다 게스트가 멈추면 락을 잡은 뒤 풀지 않은 경로가 있거나, 같은 락을 두 번 잡은 것입니다. 실습 진행 가이드의 방법으로 QEMU를 종료하고 4단계를 다시 확인합니다.

##### **문제 7. 다른 모듈에서 리스트 사용**

**1단계. 테스트 모듈을 읽고 주석을 풉니다.** `7-list-test/list-test.c`에서 `extern`으로 선언된 함수 세 개를 확인합니다. 이 함수들은 `6-list-sync`에 정의되어 있습니다. TODO 1의 주석 처리된 호출 네 줄을 풉니다.

**2단계. 공개 전에 빌드해 봅니다.** `make lab LAB=lab02-kernel-api`를 실행합니다. 이번에는 빌드가 **실패하는 것이 정상**입니다. `modpost`의 `undefined` 메시지에서 어떤 이름을 못 찾았는지 적어 둡니다. 실패한 상태로 두면 다른 문제도 빌드되지 않으므로 바로 다음 단계로 갑니다.

**3단계. 함수를 공개합니다.** `6-list-sync/list-sync.c`의 TODO 2에는 바로 위 함수를 다른 모듈에 공개하는 코드가 필요합니다. 8절을 참고해 작성하세요. 공개하는 세 함수에 `static`이 붙어 있지 않은지도 확인합니다.

**4단계. 만료 방지 코드를 지웁니다.** `list_sync_exit`에서 문제 5의 TODO 2와 같은 역할을 하는 코드를 찾아 지웁니다. 테스트 모듈이 만료 동작을 직접 확인해야 하기 때문입니다.

**5단계. 빌드하고 부팅합니다.** `make lab LAB=lab02-kernel-api`가 성공하면 `make update-image`, `make boot`를 실행합니다.

**6단계. 심볼을 확인합니다.** 게스트에서 적재 전과 후를 비교합니다.

```
cd /root/labs/lab02-kernel-api
grep task_info /proc/kallsyms
insmod 6-list-sync/list-sync.ko
grep task_info /proc/kallsyms
```

적재 후에 어떤 이름이 어떤 `[모듈이름]`과 함께 나타나는지 봅니다.

**7단계. 테스트 모듈을 적재합니다.**

```
insmod 7-list-test/list-test.ko
lsmod
dmesg
```

`lsmod`에서 `list_sync` 줄의 `Used by` 열을 봅니다. `dmesg`에서 `after new addition` 리스트를 문제 5의 5단계 질문과 연결해 봅니다.

**8단계. 제거 순서를 실험합니다.** 먼저 `rmmod list_sync`를 시도해 나오는 메시지를 읽습니다. 그다음 올바른 순서로 두 모듈을 제거하고 `dmesg`로 `after removing expired` 리스트를 확인합니다.

**확인할 것:** 왜 한쪽 순서로는 제거되지 않는가? `Used by` 열과 8절의 의존 관계를 연결해 설명합니다.

### **참고 자료**

- [UPB SO2 Lab 02 - Kernel API](https://linux-kernel-labs.github.io/refs/heads/master/so2/lab2-kernel-api.html)
- [QEMU — 개념과 동작 원리](https://www.notion.so/401f3fd7f7cd80c391e4e51768afb7ca)

---

### **나의 풀이·정리**
