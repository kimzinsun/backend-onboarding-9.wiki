### Filter
> - 서블릿 컨테이너 수준에서 동작하며 HTTP 요청과 응답을 가로채서 전처리 및 후처리를 수행하는 역할
> - Spring Security는 다양한 보안 기능을 제공하기 위해 여러 개의 필터 체인 사용

**실행 흐름**
1. 클라이언트가 요청을 보냄
2. FIlterChain에 정의된 여러 개의 Security Filter가 실행됨
3. `DispatcherServlet`이 실행되어 `Interceptor`, `Controller` 처리
4. 컨트롤러가 응답 반환
5. Filter가 응답 후처리
6. 클라이언트에게 응답 전송

### Spring Security Filter
> Spring Security는 여러 **보안 관련 필터**를 실행하여 **인증(Authentication) 및 인가(Autorization)** 처리

#### Spring Security 주요 필터

|필터 클래스|역할|
|---|---|
|`SecurityContextPersistenceFilter`|보안 컨텍스트(SecurityContext)를 유지|
|`UsernamePasswordAuthenticationFilter`|사용자 로그인(아이디, 비밀번호) 처리|
|`BasicAuthenticationFilter`|HTTP Basic 인증 처리|
|`BearerTokenAuthenticationFilter`|JWT 토큰 인증 처리|
|`ExceptionTranslationFilter`|인증 및 권한 예외 처리|
|`FilterSecurityInterceptor`|최종 인가(Authorization) 결정|

#### Custom Security Filter 구현 예시
```java
@Component
public class CustomSecurityFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, 
                                    FilterChain filterChain) throws ServletException, IOException {
        System.out.println("Custom Security Filter 실행");
        
        // JWT 토큰 검증 로직 추가 가능
        filterChain.doFilter(request, response);
    }
}

```

#### Custom Security Filter 등록
```java
@Configuration
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .addFilterBefore(new CustomSecurityFilter(), UsernamePasswordAuthenticationFilter.class) // 사용자 정의 필터 추가
            .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
            .formLogin(Customizer.withDefaults())
            .build();
    }
}

```

### Interceptor
> - Spring MVC에서 동작하며 `HandlerInterceptor`를 사용하여 요청을 가로채 처리
> - 주로 인증된 사용자의 권한 확인 또는 특정 URL에 대한 접근 제어 수행
> - `DispatcherServlet`이 컨트롤러로 요청을 넘기기 전에 실행

**실행 흐름**
1. FIlter 실행
2. DispatcherServlet 실행
3. Interceptor 실행 (preHandler)
4. Controller 실행
5. Interceptor 실행 (postHandler, afterCompletion)

#### Interceptor 구현 예시

```java
@Component
public class CustomInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) 
            throws Exception {
        System.out.println("Interceptor: 컨트롤러 실행 전");
        return true; // true: 컨트롤러 실행, false: 요청 차단
    }

    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, 
                           Object handler, ModelAndView modelAndView) throws Exception {
        System.out.println("Interceptor: 컨트롤러 실행 후");
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, 
                                Object handler, Exception ex) throws Exception {
        System.out.println("Interceptor: 요청 처리 완료 후");
    }
}

```

#### Interceptor 등록

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new CustomInterceptor()).addPathPatterns("/**");
    }
}

```

> **Security에서 Interceptor 사용**
> - JWT 토큰을 이용한 인증을 처리할 때 Filter에서 토큰을 검증하고 Interceptor에서 사용자 역할이나 권한을 추가로 검사하는 방식으로 활용

### AOP
> - Spring 빈 내부의 메서드 실행을 가로채서 공통 로직을 적용하는 방식
> - 보안과 관련하여 메서드 단위의 권한 체크, 로깅, 트랜잭션 관리 등에 사용

**실행 흐름**
1. `@Before` 메서드 실행 전 보안 검사
2. `@Around` 메서드 실행 전/후 보안 처리
3. `@AfterReturning` 메서드 정상 실행 후
4. `@AfterThrowing` 예외 발생 후

> **Security에서 AOP 활용**
> - 메서드 단위 보안 (`@PreAuthorize`, `@Secured`)
> - 트랜잭션 보안 (`@Transactional`)
> - 감사 로그 기록 (`@Around`)


