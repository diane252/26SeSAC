# Python 프로그래밍 및 데이터 처리 기초

## Day 06. Python 함수

### 오늘 배운 내용

- 함수: 정의와 호출, 매개변수와 인수, `return`, 기본값, 키워드 인수, `*args`, `**kwargs`
- 함수 설명 달기: 타입 힌트, Docstring
- 변수의 범위: 지역 변수와 전역 변수, LEGB 규칙
- lambda 함수: `sorted()`, `max()`, `min()`의 `key`, `map()`, `filter()`
- 데코레이터: 원래 함수에 기능 덧붙이기, `@`

### 핵심 개념

#### 함수 정의와 호출

- **함수**: 자주 쓰는 코드를 하나로 묶어 이름을 붙인 것
- `def`는 함수를 등록만 함. `greet()`처럼 괄호를 붙여 호출해야 실행됨
- **매개변수**: 함수를 만들 때 괄호 안에 쓰는 변수 이름
- **인수**: 함수를 부를 때 넣는 실제 값. 매개변수가 작성된 순서대로 전달됨
- **`pass`**: 아직 내용을 정하지 못한 블록의 자리를 채움. 비워 두면 에러가 남

```python
def calculate_bmi(weight, height):
    return weight / height ** 2

print(f"{calculate_bmi(82, 1.75):.1f}")  # 26.8
```

#### return

| | print | return |
|---|---|---|
| 하는 일 | 값을 화면에 보여 주기만 함 | 값을 함수를 호출한 곳으로 돌려줌 |
| 변수에 저장, 다른 계산 | 불가능 | 가능 |

- `return`이 없는 함수는 `None`을 돌려줌
- `return`을 만나면 함수가 바로 끝나고, 아래 코드는 실행되지 않음
- **여러 값 돌려주기**: `return a, b`는 튜플로 돌려줌 -> `low, high = min_max(values)`처럼 언패킹

#### 인수를 넣고 받는 방법

| 방법 | 형태 | 특징 |
|---|---|---|
| 기본값 | `def greet(name, message="안녕하세요")` | 인수를 생략하면 기본값 사용. 기본값이 있는 매개변수는 뒤쪽에 |
| 키워드 인수 | `calculate_bmi(height=1.75, weight=70)` | 이름을 적으면 순서가 바뀌어도 됨. 위치 인수보다 뒤에 |
| `*args` | `def average(*values)` | 인수를 몇 개든 받아 튜플로 모음 |
| `**kwargs` | `def make_record(patient_id, **info)` | `이름=값` 인수를 몇 개든 받아 딕셔너리로 모음 |

- `args`, `kwargs`라는 이름은 관습이고, 별표(`*`, `**`)가 중요함

#### 타입 힌트와 Docstring

- **타입 힌트**: 매개변수와 반환값의 타입을 적어 두는 표시. 설명일 뿐이라 다른 타입을 넣어도 검사하지 않음
- `list[int]`, `dict[str, float]`, `tuple[int, int]`, `str | None`(문자열 또는 None)처럼 쓸 수 있음
- **Docstring**: 함수 바로 아래에 `"""설명"""`으로 쓰는 설명서. `help(함수이름)`으로 확인. 단위를 적어 두면 좋음

```python
def check_temp(temp: float, threshold: float = 38.0) -> str:
    """체온(℃)이 기준 이상이면 발열로 판정한다."""
    if temp >= threshold:
        return "발열"
    return "정상"
```

#### 변수의 범위 (LEGB 규칙)

- 변수 이름을 L → E → G → B 순서로 찾고, 끝까지 없으면 `NameError`

| 순서 | 범위 | 뜻 |
|---|---|---|
| 1 | Local (지역) | 지금 실행 중인 함수 안 |
| 2 | Enclosing (감싸는 함수) | 함수 안에 함수가 있을 때, 바깥쪽 함수 안 |
| 3 | Global (전역) | 파일의 맨 바깥 |
| 4 | Built-in (내장) | `print`, `len`, `max`처럼 미리 만들어 둔 이름 |

- 함수 안에서 전역 변수를 읽을 수는 있지만, 함수 안에서 만든 변수를 밖에서 쓸 수는 없음
- 함수 안에서 전역 변수에 `count = count + 1`을 하면 `UnboundLocalError`. `global`은 권장하지 않음 -> 값은 인수로 받고 `return`으로 돌려주기

#### lambda 함수

- `lambda 매개변수: 돌려줄 값`: 한 줄로 만드는 간단한 함수. `return`은 쓰지 않음
- 다른 함수에 잠깐 쓸 함수를 넘겨줄 때 주로 사용. 복잡하면 `def` 쓰기

| 하고 싶은 일 | 형태 |
|---|---|
| 나이순 정렬 | `sorted(patients, key=lambda p: p["age"])` |
| 가장 어린 환자 | `min(patients, key=lambda p: p["age"])` |
| 확률이 가장 높은 진단 (argmax) | `max(probs, key=lambda k: probs[k])` |
| 모든 값을 변환 | `list(map(lambda n: n * 2, numbers))` |
| 조건에 맞는 값만 | `list(filter(lambda n: n % 2 == 0, numbers))` |

- 'key='는 정렬, 최소, 최대 등 출력의 기준
- `map()`, `filter()`는 리스트 컴프리헨션으로도 쓸 수 있고, 보통 컴프리헨션을 더 많이 씀


#### 자주 하는 실수

- 괄호 없이 `greet`만 씀 → 실행되지 않음
- `def greet(message="안녕하세요", name):`, `calculate_bmi(weight=70, 1.75)` → `SyntaxError`
- `max = 100`처럼 내장 함수 이름을 변수로 씀 → 내장 함수가 가려져 `TypeError`. `del max`로 지우기

### 새롭게 알게 된 점

- `*args`는 매개변수를 정할 때만 별표를 붙이고, 함수 안에서는 별표 없이 이름만 씀
- f-string에서 `:.1f`를 쓰면 소수점 첫째 자리까지 출력할 수 있음
    - `.1`은 소수점 아래 자릿수, `f`는 실수를 소수 형태로 표시한다는 뜻
    - 잘라내는 게 아니라 반올림이고, 변수에 저장된 값은 그대로임. 값 자체를 반올림하려면 `round(avg, 1)`
- `map()`의 결과를 바로 출력하면 `<map object>`로 나오는 이유는 리스트가 아니라 이터레이터를 돌려주기 때문. `filter()`도 마찬가지라 `list()`로 감싸야 함
- **이터레이터**: 값을 한 번에 하나씩 차례로 꺼내 주는 객체
    - `next()`로 다음 값을 꺼내고, 더 꺼낼 값이 없으면 `StopIteration` 에러가 남
    - 인덱스로 접근할 수 없고, 한 번 다 꺼내면 비어 있음. 여러 번 쓰려면 `list()`로 저장

### 어려웠던 점



### 추가로 공부할 내용
- lambda를 `sorted()`, `map()`, `filter()`와 함께 쓰는 연습하기