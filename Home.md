## 1. for 문 증감 입력

```java
int count = 0;
for(int k : list){
    answer[count++] = k;
}
```

## 2. if 문 입력
```java
int k = a<b ? true : false
```

## 3. Arrays
```java
Arrays.copyOf(원본배열, 복사할 길이);
Arrays.copyOfRange(원본배열, 복사할 시작 인덱스, 복사할 끝 인덱스);
```

## 4. indexOf()
- 찾을 문자의 인덱스를 반환 (Default:0)

```java
indexOf(찾을 문자, 시작 인덱스)

String word = "hellolololololo"
word.indexOf("e"); // 1
word.indexOf("l",4); // 5
```

### + lastIndexOf()
- 뒤에서 부터 문자를 찾아 해당 인덱스를 반환

```java
lastIndexOf(찾을 문자)

String word = "hellolololololo"
word.indexOf("e"); // 1
word.indexOf("l",4); // 5
```

## 5. 정렬시 내림차순   
- Collection -> Comparator를 활용하는 방안으로 생각

## 6. 입력 방법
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

## 7. 최대공약수 & 최소공배수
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

## 8. DP
### Top-down (하향식)
- 상위 문제를 해결하기 위해 하위 문제를 재귀적으로 호출하여 해결 ( 해결된 문제는 저장한다. - Memoization or Caching)

```java
static int[] dp;

public static int fibo(int n) {
    if( n==1 || n==2 ) return 1;

    if( dp[n] != 0) retrun dp[n]; // 저장된 값은 출력

    dp[n] = fibo(n-1) + fibo(n-2); // 문제가 해결되면 dp 리스트에 저장

    return dp[n];
}
```

### Bottom-up (상향식)
- 하위에서 부터 문제를 해결하면서 계산된 문제들의 값을 활용해서 상위 문제를 해결 ( 해결된 문제는 저장한다. - Memoization or Caching )

```java
static int[] dp;

public static int fibo(int n) {
    dp = new int[n+1]; // 리스트 크기를 n+1로 해야 fibo[n]까지 계산
    dp[1] = 1;
    dp[2] = 1;
    
    for(int i=3; i<n+1; i++) {
        dp[i] = dp[i-1] + dp[i-1]; // 하위부터 계산 및 저장
    }
    return dp[n];
}
```

## 9. Graph
### 인접행렬
<img src="https://user-images.githubusercontent.com/90807141/231555004-c3bfed82-bc32-4254-b63c-2e9a3b11474c.png" width="40%">

### 인접리스트
<img src="https://user-images.githubusercontent.com/90807141/231555531-2e71849b-dd53-4c5c-87be-0adad9da97ca.png" width="40%">

## 10. DFS (깊이우선탐색)
### 특징. 
- 정점을 방문시 아직 방문하지 않는 정점을 찾아 재귀적으로 실행