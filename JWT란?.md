### JWT
- JSON Web Token
- 사용자 인증 및 정보 교환을 위해 사용되는 토큰 기반 인증 방식
- 토큰을 사용하여 인증된 사용자 정보를 클라이언트 간에 안전하게 전달하는 방식
- 세션을 저장할 필요 없이 Stateless 인증 구현 가능
---
### 구조
```java
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9  // Header
.
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ  // Payload
.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c  // Signature

```

#### Header
- JWT 타입과 해싱 알고리즘 정보 포함
```java
{
  "alg": "HS256",   // HMAC SHA256 암호화 방식 사용
  "typ": "JWT"      // 타입: JWT
}

```

#### Payload
- 토큰에 담을 실제 정보(Claim)들이 포함
- 일반적으로 사용자 정보, 권한, 만료 시간 등 포함

```java
{
  "sub": "1234567890",  // 사용자 ID
  "name": "John Doe",   // 사용자 이름
  "iat": 1516239022,    // 발급 시간
  "exp": 1516242622,    // 만료 시간 (1시간 후)
  "role": "USER"        // 사용자 역할
}

```

#### Signature
- JWT가 위조되지 않았음을 검증하는 역할

```java
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secretKey
)
```

---
### 동작 원리

1. 사용자가 로그인 요청 -> 서버가 아이디/비밀번호 확인
2. 서버가 유저 정보를 포함한 JWT 발급
3. 클라이언트가 JWT 저장 (로컬 스토리지, 세션 스토리지, 쿠키 등)
4. 이후 요청 시 JWT 포함하여 전송 (HTTP Header에 Authorization : Bearer 토큰)
5. 서버가 JWT 검증 후 요청 처리

---
### 구현

#### 생성 코드

```java
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.SignatureAlgorithm;
import java.util.Date;

public class JwtUtil {
    private static final String SECRET_KEY = "mySecretKey";  // 서명에 사용할 비밀 키

    public static String generateToken(String username) {
        return Jwts.builder()
            .setSubject(username) // 사용자 정보
            .setIssuedAt(new Date()) // 발급 시간
            .setExpiration(new Date(System.currentTimeMillis() + 1000 * 60 * 60)) // 1시간 유효
            .signWith(SignatureAlgorithm.HS256, SECRET_KEY) // HMAC SHA256 암호화
            .compact();
    }
}
```

#### 검증 코드

```java
import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;

public class JwtUtil {
    private static final String SECRET_KEY = "mySecretKey";

    public static Claims validateToken(String token) {
        return Jwts.parser()
            .setSigningKey(SECRET_KEY)
            .parseClaimsJws(token)
            .getBody();
    }
}
```

#### 필터 적용

```java
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

public class JwtAuthenticationFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, 
                                    FilterChain filterChain) throws ServletException, IOException {
        String token = request.getHeader("Authorization");

        if (token != null && token.startsWith("Bearer ")) {
            token = token.substring(7);
            Claims claims = JwtUtil.validateToken(token);
            System.out.println("사용자 정보: " + claims.getSubject());
        }

        filterChain.doFilter(request, response);
    }
}
```

---
### 장단점

**장점**
- Stateless(무상태) : 서버에 세션을 저장할 필요 없이 토큰만으로 인증 가능
- 확장성 : 여러 서비스에서 인증할 때 사용 가능
- 보안성 : 서명을 포함하여 위/변조 방지 가능 (암호화는 X)

**단점**
- 토큰 크기가 큼 -> 네트워크 트래픽 증가 위험
- 만료 전까지 취소 불가, 한번 발급되면 취소가 어려움
	- -> 해결 방법 : Refresh Token을 사용하여 토큰 갱신 방식 적용

