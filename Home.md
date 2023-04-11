### 1. for 문 증감 입력

```java
int count = 0;
for(int k : list){
    answer[count++] = k;
}
```

### 2. if 문 입력
```java
int k = a<b ? true : false
```

### 3. Arrays
```java
Arrays.copyOf(원본배열, 복사할 길이);
Arrays.copyOfRange(원본배열, 복사할 시작 인덱스, 복사할 끝 인덱스);
```

### 4.0. indexOf()
- 찾을 문자의 인덱스를 반환 (Default:0)

```java
indexOf(찾을 문자, 시작 인덱스)

String word = "hellolololololo"
word.indexOf("e"); // 1
word.indexOf("l",4); // 5
```

### 4.1. lastIndexOf()
- 뒤에서 부터 문자를 찾아 해당 인덱스를 반환

```java
lastIndexOf(찾을 문자)

String word = "hellolololololo"
word.indexOf("e"); // 1
word.indexOf("l",4); // 5
```

### 5. 정렬시 내림차순   
Collection -> Comparator를 활용하는 방안으로 생각

### 6. 입력 방법
```java
BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(System.out));

StringTokenizer st;

String S = br.readLine(); // String 입력
int N = Integer.parseInt(br.readLine()); // int 입력

st = new StringTokenizer(br.readLine(), " "); // 한줄로 들어온 문자열을 " "기준으로 나누기
String x0 = st.nextToken()); // 나눈 값을 순차적으로 입력을 받는다.
String x1 = st.nextToken());

bw.write(N + "\n"); / 출력 줄바꿈은 필수

br.close();
bw.close();
```

### 7 최대공약수 & 최소공배수
```java
int a;
int b;

public static int gcd(int a, int b) {
    if (b == 0) return a;
    return gcd(b, a%b);
}

public static int lcm(int a, int b) {
    return a*b / gcd(b, a%b);
}
```

