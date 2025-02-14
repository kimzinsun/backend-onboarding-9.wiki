### Spring Security
- Spring 기반 애플리케이션의 인증(Authentication)과 인가(Authorization) 기능을 제공하는 보안 프레임워크
- 웹 애플리케이션에서 로그인, 권한 관리, 세션 관리, CSRF 방어, JWT 기반 인증 등 다양한 보안 기능을 쉽게 구현하도록 도움

### 주요 기능
- 인증(Authentication)
- 인가(Authorization)
- 세션 관리
- 비밀번호 암호화
- 보안 정책 적용
- OAuth 2.0 / JWT 지원
- 메서드 보안

### 동작 원리
- Filter 기반의 보안 체계로 동작
- 웹 요청이 들어오면 Spring Security Filter Chain이 동작하여 인증 및 권한 검사 수행

1. 클라이언트 요청
2. Spring Security Filter Chain이 요청을 가로챔
3. 인증 필터 실행
	- `UsernamePasswordAuthenticationFilter`
	- `BasicAuthenticationFilter`
	- `BearerTokenAuthenticationFilter`
4. 인가 필터 실행
	- `FilterSecurityInterceptor`
5. 컨트롤러 실행
6. 응답 반환

### Spring Security 설정

#### Spring Security 기본 설정
```java
@Configuration
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/admin/**").hasRole("ADMIN") // 특정 URL 보호
                .requestMatchers("/user/**").hasAnyRole("USER", "ADMIN")
                .anyRequest().authenticated() // 모든 요청 인증 필요
            )
            .formLogin(withDefaults()) // 기본 로그인 폼 사용
            .logout(logout -> logout.logoutSuccessUrl("/")) // 로그아웃 후 리다이렉트
            .build();
    }
}
```

- 모든 사용자에게 특정 페이지 허용
```java
.authorizeHttpRequests(auth -> auth
    .requestMatchers("/", "/public/**").permitAll() // 모든 사용자 접근 가능
    .anyRequest().authenticated()
)

```

#### 비밀번호 암호화 (BCrypt)

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

#### JWT 기반 인증
- 기본적으로 세션 기반 인증을 사용하지만 JWT를 활용하면 무상태 인증을 구현할 수 있음

1. JWT 토큰 생성 및 검증
``` java
public String generateToken(String username) {
    return Jwts.builder()
        .setSubject(username)
        .setIssuedAt(new Date())
        .setExpiration(new Date(System.currentTimeMillis() + 1000 * 60 * 60)) // 1시간 유효
        .signWith(SignatureAlgorithm.HS256, SECRET_KEY)
        .compact();
}
```

2. JWT 필터 적용
```java
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, 
                                    FilterChain filterChain) throws ServletException, IOException {
        String token = request.getHeader("Authorization");

        if (token != null && validateToken(token)) {
            Authentication auth = getAuthentication(token);
            SecurityContextHolder.getContext().setAuthentication(auth);
        }

        filterChain.doFilter(request, response);
    }
}

```

### Spring Security에서 인증(Authentication) 처리

#### UserDetailsService

```java
@Service
public class CustomUserDetailsService implements UserDetailsService {

    @Autowired
    private UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        User user = userRepository.findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException("User not found"));

        return new CustomUserDetails(user);
    }
}

```


```java
public class CustomUserDetails implements UserDetails {

    private final User user;

    public CustomUserDetails(User user) {
        this.user = user;
    }

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(new SimpleGrantedAuthority("ROLE_" + user.getRole()));
    }

    @Override
    public String getPassword() {
        return user.getPassword();
    }

    @Override
    public String getUsername() {
        return user.getUsername();
    }
}

```

### Spring Security 인가(Authorization) 처리

#### URL 기반 권한 관리

```java
.authorizeHttpRequests(auth -> auth
    .requestMatchers("/admin/**").hasRole("ADMIN") // 관리자만 접근 가능
    .requestMatchers("/user/**").hasAnyRole("USER", "ADMIN")
    .anyRequest().authenticated()
)

```

#### 메서드 기반 권한 관리
```java
// 1. @PreAuthorize

.authorizeHttpRequests(auth -> auth
    .requestMatchers("/admin/**").hasRole("ADMIN") // 관리자만 접근 가능
    .requestMatchers("/user/**").hasAnyRole("USER", "ADMIN")
    .anyRequest().authenticated()
)

// 2. @Secured

@Secured({"ROLE_USER", "ROLE_ADMIN"})
public void userMethod() {
    System.out.println("USER 또는 ADMIN 접근 가능");
}

```
