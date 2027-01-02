# 자료구조

[전체 분야](../README.md) · [노트 편집](https://github.com/YeonWoojuice/daily-study-log/edit/main/contents/datastructure.md) · [포크 답변](https://github.com/YeonWoojuice/tech-interview/blob/master/contents/datastructure.md)

## 진도표

- [ ] Array
- [ ] LinkedList
- [ ] [Hash Table](#hash-table)
- [ ] [Stack](#stack)
- [ ] [Queue](#queue)
- [ ] [Graph](#graph)
- [ ] [Tree](#tree)
- [ ] 그래프(Graph)와 트리(Tree)의 차이점
- [ ] Binary Heap
- [ ] Red-Black Tree
- [ ] B+ Tree

## Hash Table

### 1. HashTable 개념

- Key와 Value가 1대1 매핑되어 저장되는 자료구조다. (연관배열)
- key로 Value를 도출한다.

### 2. HashTable 기능

- 기능은 연관배열과 동일하다.
- Key, Value가 주어었을때 두 값을 저장
- key값이 주어졌을때 연관된 Value값을 조회한다
- 기존 key값에 새로운 value가 주어졌을때, 기존 value를 새로은 value로 대체한다.
- key값이 주어졌을때 연관된 value값을 삭제한다.

### 3. HashTable 구조

- key, hashfunction, hash, 저장소(slot, bucket)으로 구성됨

![HashTable 구조](images/hash-table/structure.png)

- key
  - 고유한 값.
  - 저장공간의 효율을 위해 key값을 hash funtion에 입력하여 hash값으로 변경 후 저장.
    - 왜그러냐면? key값은 길이가 다양한데, key값을 그대로 저장하면 key값의 길이만큼 저장소를 구성해야함.
- hashfunciton
  - key값을 hash값으로 변경해주는 역할
  - 해시충돌이 발생할 확률을 줄이는것이 중요함.
    - 해시충돌: 서로다른 key가 같은hash가 되는경우
- hash
  - hashfunction의 결과물
  - 저장소에서 value와 매칭되어 저장
- value
  - 저장소에 최종적으로 저장되는 값
  - 키와 매칭되어 검색, 삭제, 조회, 접근 가능

### 4. HashTable 동작 과정

1. Key → Hash function 결과 = Hash
2. Hash를 배열의 Index로 사용
3. 해당 Index에 Value를 저장함.

### 5. Hash 충돌

- 서로 다른 key가 Hash function에서 중복 Hash로 나오는 경우
- 충돌이 많아질수록 시간복잡도가 O(1)에서 O(n)으로 증가

#### 1. Separate Chaining

- JDK 내부에서 사용하는 충돌처리 방식
- Linked List (데이터 6개 이하) Red-Black Tree (데이터 8개 이상) 사용

![Separate Chaining](images/hash-table/separate-chaining.png)

- Linked List를 사용시 충돌이 발생하면 충돌이 발생한 index가 가리키는 Linked List에 노드를 추가하여 Value를 삽입
- key에 대한 value 탐색 시에는 index가 가리키고 있는 Linked List를 선형탐색하여 Value를 반환 (삭제도 마찬가지)
- Linked List 구조를 사용하기 때문에 추가 데이터 수 제약이 적다.

#### 2. Open Addressing

- 추가 메모리 공간을 사용하지 않고, HashTable공간에 빈공간을 사용하는 방법
- Seperate Chaining 방식에 비해 적은 메모리를 사용한다.
- 선형 탐사, 이차 탐사, 이중 해시 방법이 있다.

#### 3. Resizing

- 저장공간이 일정수준 채워지면, Separate Chaining은 성능을 향상시키기 위해, Open Adressing은 배열크기 확장을 위해 Resizing을 한다.
- 보통 두배로 확장한다.
- 확장 임계점은 현재 데이터 개수가 Hash Bucket 개수의 75% 가 될때이다.

### HashTable 장점

- 적은 리소스로 많은 데이터를 효율적으로 관리할 수 있다.
  - HDD, Cloud의 많은 데이터를 Hash로 매핑하여 작은 크기의 캐시 메모리로 프로세스를 관리할 수 있다.
- 배열의 인덱스를 사용하기 때문에 빠른 검색, 삽입, 삭제가 된다. O(1)
  - HashTable의 경우 인덱스는 데이터의 고유한 위치이기 때문에 삽입 삭제시 다른 데이터를 이동할 필요가 없어 삽입, 삭제속도도 빠른편이다.
- Key와 Hash 사이의 연관성이 없어서 보안에 유리하다
- 데이터 캐싱에 많이 사용된다.
  - get, put기능 캐시 로직 추가시 hit하는 데이터 바로검색 가능
- 중복 제거에 유용하다.

### HashTable 단점

- 충돌발생가능성
- 공간복잡도 증가
- 순서무시
- 해시 함수에 의존

### HashTable vs HashMap

Key-Value 구조 및 key에 대한 Hash가 Value를 관리하는것은 동일하다.

1. HashTable
   - 동기
   - Key-Value값으로 null이 미허용된다. (Key가 hashcode(), equals()를 사용해서)
   - Hash Function과 separate Chaining을 사용해서 비교적 충돌이 덜 발생한다.
2. HashMap
   - 비동기 (멀티스레드 환경에선 주의.)
   - Key-Value값으로 null이 허용

### HashTable 성능

|  | 평균 | 최악 |
| --- | --- | --- |
| 탐색 | O(1) | O(N) |
| 삽입 | O(1) | O(N) |
| 삭제 | O(1) | O(N) |

[진도표로 돌아가기](#진도표)

## Stack

### stack의 개념

- 한쪽으로만 자료를 넣었다 뺄수 있는 Last In First Out 형태의 자료구조

### stack의 연산

- Last In First Out을 따르고, 가장 마지막으로 추가한 항목이 가장 처음으로 삭제 됨
  - pop(): 가장 위에 있는 항목 삭제
  - push(list): list하나를 스택 맨 위에 추가
  - peek(): 스택의 가장위에있는 항목 반환
  - isEmpty(): 스택이 비어있으면 true 반환

### stack의 사용사례

- 재귀 알고리즘
  - 재귀 알고리즘에서 stack이 유용하다
    - 재귀함수를 호출할때 스택에 임시 데이터를 추가한다
    - 재귀함수를 빠져나오고 backtrack 추격 검색할때 스택의 임시데이터를 꺼낸다
    - 이런 일련의 과정을 직관적으로 수행할 수 있게 한다.
    - 재귀 알고리즘의 반복적 형태를 iterative 구현할수 있게 해준다
- 웹 브라우저 검색 기록
- 실행 취소 undo
- 문자열 역추적
- 후위 표기법계산
- 수식의 괄호 검사 (연산자 우선순위표현을 위한 괄호 검사)
  - 바른 괄호 문자열 VPS valid Parenthesis string.  판단

[진도표로 돌아가기](#진도표)

## Queue

### Queue의 개념

- 자료구조의 기본 개념중의 하나로, 먼저 들어간 데이터가 먼저나오는 (first in first out)구조의 형식이다

### Queue의 연산

- Queue는 기본적으로 first in first out의 구조이다
  - push(item): item을 큐의 맨 끝에 추가한다
  - remove(): 큐에 맨처음 들어간 데이터를 삭제한다
  - peek(): 큐에 맨위에있는 value를 반환한다
  - isEmpty(): 큐가 비어있으면 true를 반환한다

### Queue의 사용사례

- 데이터가 입력된 순서대로 처리해야할 필요가 있는 상황에 큐를 사용한다
  - BFS breadth first search 너비 우선 탐색 구현
    - 처리해야할 노드의 리스트를 저장할따 큐를 사용한다
    - 노드를 하나 처리할때 마다 주변 노드를 하나씩 큐에 다시 저장한다
    - 노드를 접근한 순서대로 처리할수 있다
  - 우선순위가 같은 작업을 처리할때 - 인쇄 대기열
  - 캐시 구현
  - 선입선출이 필요한 작업, 티켓 카운팅
  - 윈도우 메시지 처리기
  - 프로세스 관리
  - 프린터출략처리
  - 콜센터고객대기시간

[진도표로 돌아가기](#진도표)

## Graph

### 1. Graph의 개념

- 단순히 노드 (Node, N)과 그 노드를 연결하는 간선 (Edge, E)를 하나로 모아 놓은 자료구조
  - 연결되어 있는 객체 간의 관계를 파악할 수 있는 자료구조
- ex) 지도, 지하철 노선도 최단경로, 전자 회로의 소자, 도로(교차도로와 일반도로), 선수과목선택
- 여러개의 고립된 부분 그래프(Isolated Subgraph)로 구성될 수 있다.

### 2. Graph의 특징

- 그래프는 네트워크의 모델이다.
- 2개의 노드로 구성될 수 있다.
  - 노드들 사이에서 방향/무방향에서 양방향 경로를 가질 수 있다
- self loop 뿐 아니라 loop/circuit 모두 가능하다
- 순회는 DFS BFS로 이루어진다.
- 간선의 유무는 그래프 마다 다르다
- 그래프는 크게 방향그래프와 무방향그래프가 있다
- 루트 노드라는 개념이 없다
- 부모자식관계라는 개념이 없다
- 그래프는 순환cyclic 혹은 비순환Acyclic이다

[진도표로 돌아가기](#진도표)

## Tree

### Tree의 개념

- Tree는 노드로 이루어진 자료구조다.
  - 트리는 하나의 루트노드를 가진다
  - 루트노드는 0개이상의 자식 노드를 가진다
  - 그 자식 노드들도 0개 이상의 자식노드를 가진다. 이런 구조가 반복된다.
- Tree는 노드들을 연결하는 간선Edge으로 연결되어 있다.
  - 트리는 cyclic 구조를 가질 수 없다
  - 노드들은 특정 순서로 나열될 수도 있고 나열되지 않을 수도 있다
  - 노드들은 부모 노드와 연결될수도, 연결되지 않을수도 있다.
  - 각 노드들은 모든 자료형을 표현가능
- Tree는 비선형 자료구조로 계층적 관계를 표현한다. ex) 조직도, 디렉토리구조
- 그래프의 한 종류이다.
  - 사이클이 없는 하나의 연결그래프
  - DAG(Directed Acyclic Graph) 방향성이 있는 비선형 그래프의 한종류

```java
class Node{
	public String name;
	public Node[] children;
}
```

### Tree의 특징

- 그래프의 한종류이다.
  - 최소 연결 트리: 그래프에서 모든 정점간 최소한의 연결만을 남긴 그래프
- 계층모델이다.
- DAG 방향성이 있는 비선형 그래프의 한 종류
  - loop이나 loop-circuit이 없다. 당연히 self-loop도 없음.
  - 사이클이 없음
- 루트노드에서 어떤 노드로 가는 경로는 유일하다
  - 임의의 두 노드 간에 경로는 유일하다. 두개 정점사이에 1개의 경로만이 있다
- 루트노드는 유일하고, 모든 자식 노드는 1개의 부모 노드를 가진다.
  - 부모자식관계이다. 흐름은 top-bottom, bottom-top으로 이루어진다.
- 순회는 Pre-order, In-order 아님 Post-order로 이루어짐. 3개 모두 DFS/BFS안에 있음
- 이진트리, 이진 탐색트리, 균형트리 (AVL트리, Red-black트리), 이진 힙 (최대힙,최소힙)등이 있다
- 노드 개수가 N개면 N-1개의 edge를 사진다.
  - 즉 간선edge개수는 항상 (정점개수-1) 이다.

[진도표로 돌아가기](#진도표)
