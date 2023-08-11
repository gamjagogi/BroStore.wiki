# 📌Login

### ✔️로그인
- 로그인 시, 클라이언트 사이드에서, 서버사이드로 Post요청, Db에 저장된 ID,PW를 가져와 사용자가 입력한 값과 비교 후, 일치 시, 로그인 허용
- 시큐리티 사용, 로그인 시, AuthenticationManager에 추가한 CustomAuthenticationProvider()를 통해, MyUserDetailsService로 가져온, DB정보와 일치하는지 확인.
- 로그인 시, JWT access토큰, refresh토큰 발급. 차후 서버에 모든 요청에, 시큐리티 설정을 토대로, 시큐리티 인증절차와 토큰 검증을 거침.
- access토큰 만료시, refresh토큰 확인 후, access토큰 재발급.
- JWT access토큰 만료시간 24시간, refresh토큰 만료시간 7일


### ✔️카카오 로그인
- 카카오 로그인시, 발급되는 인가코드로, 서버 사이드에서, 카카오 access,refresh 토큰을 요청을 통해 받아서, 클라이언트 사이드에서,
 서버 토큰,카카오 토큰을 전달 받는다.


### ✔️회원가입
- 회원가입 필수 요소, 아이디,비밀번호, 이름(또는 닉네임),생년월일
- 아이디(이메일 형식으로 제한) 작성시, Dom화면에서 이메일 형식으로 제한.
- 패스워드는 Dom화면에서 두번 작성해서 일치하는지 확인.
- 완료 버튼 시, db조회 후, 아이디 중복 획인.
- 계정 생성 시, uuid를 통해, coustomerKey 생성, 차후 주문 시, customerKey 첨부


### 💻 code

<details close>
<summary>MySecurityConfig.java</summary>

<br>

```java
package com.macro.hjstore.core.config;

import com.macro.hjstore.core.auth.jwt.MyJwtAuthenticationFilter;
import com.macro.hjstore.core.auth.session.CustomAuthenticationProvider;
import com.macro.hjstore.core.auth.session.MyUserDetailsService;
import com.macro.hjstore.core.exception.Exception401;
import com.macro.hjstore.core.exception.Exception403;
import com.macro.hjstore.core.util.MyFilterResponseUtil;
import com.macro.hjstore.model.user.UserRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.AuthenticationProvider;
import org.springframework.security.authentication.ProviderManager;
import org.springframework.security.authentication.dao.DaoAuthenticationProvider;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

import javax.servlet.http.HttpSession;
import java.util.ArrayList;
import java.util.List;

@Slf4j
@Configuration
@RequiredArgsConstructor
public class MySecurityConfig {

    private final MyUserDetailsService userDetailsService;


    @Bean
    public AuthenticationManager authenticationManager() {
        return new ProviderManager(authenticationProviders());
    }

    @Bean
    public AuthenticationProvider authenticationProvider() {
        DaoAuthenticationProvider authenticationProvider = new DaoAuthenticationProvider();
        authenticationProvider.setUserDetailsService(userDetailsService);
        authenticationProvider.setPasswordEncoder(passwordEncoder());
        return authenticationProvider;
    }

    private List<AuthenticationProvider> authenticationProviders() {
        List<AuthenticationProvider> providers = new ArrayList<>();
        providers.add(authenticationProvider());
        providers.add(new CustomAuthenticationProvider());
        // Add more authentication providers if needed
        return providers;
    }

    @Bean
    BCryptPasswordEncoder passwordEncoder(){
        return new BCryptPasswordEncoder();
    }



    // JWT필터 등록이 필요함
    public class CustomSecurityFilterManager extends AbstractHttpConfigurer<CustomSecurityFilterManager, HttpSecurity>{

        @Override
        public void configure(HttpSecurity builder) throws Exception {

            AuthenticationManager authenticationManager = builder.getSharedObject(AuthenticationManager.class);
            builder.addFilter(new MyJwtAuthenticationFilter(authenticationManager));
            super.configure(builder);
        }
    }


    @Bean
    SecurityFilterChain filterChain(HttpSecurity http) throws Exception{

        http.csrf().disable();

        http.headers().frameOptions().disable();

        http.cors().configurationSource(corsConfigurationSource());

        http.sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS);

        http.formLogin().disable();

        http.httpBasic().disable();

        http.apply(new CustomSecurityFilterManager());

        http.exceptionHandling().authenticationEntryPoint((request,response,authException) ->
        {
            log.warn("인증되지않은 사용자가 접근하려 합니다 : "+authException.getMessage());
            MyFilterResponseUtil.unAuthorized(response,new Exception401("인증되지 않았습니다."));
        });

        http.exceptionHandling().accessDeniedHandler((request, response, accessDeniedException) ->
        {
           log.warn("권한이 없는 사용자가 접근하려고 합니다 : "+accessDeniedException.getMessage());
           MyFilterResponseUtil.forbidden(response, new Exception403("권한이 없습니다."));
        });

        http.authorizeRequests(
                authorize -> authorize.antMatchers("/auth/**").authenticated()
                        .antMatchers("/manager/**")
                        .access("hasRole('ADMIN') or hasRole('MANAGER')")
                        .antMatchers("/admin/**").hasRole("ADMIN")
                        .anyRequest().permitAll()
        );



        // 여기서부터 로그아웃 API 내용~!
        http.logout()
                .logoutUrl("/auth/logout/{id}")   // 로그아웃 처리 URL (= form action url)
                //.logoutSuccessUrl("/login") // 로그아웃 성공 후 targetUrl,
                // logoutSuccessHandler 가 있다면 효과 없으므로 주석처리.
                .addLogoutHandler((request, response, authentication) -> {
                    // 사실 굳이 내가 세션 무효화하지 않아도 됨.
                    // LogoutFilter가 내부적으로 해줌.
                    HttpSession session = request.getSession();
                    if (session != null) {
                        session.invalidate();
                    }
                })  // 로그아웃 핸들러 추가
                .logoutSuccessHandler((request, response, authentication) -> {
                    System.out.println("로그아웃 처리완료");
                    response.setStatus(200);
                }) // 로그아웃 성공 핸들러
                .deleteCookies("remember-me"); // 로그아웃 후 삭제할 쿠키 지정
        return http.build();
    }

    public CorsConfigurationSource corsConfigurationSource(){
        CorsConfiguration configuration = new CorsConfiguration();
        configuration.addAllowedHeader("*");
        configuration.addAllowedMethod("*");
        configuration.addAllowedOriginPattern("*");
        configuration.setAllowCredentials(true); //클라이언트에서 쿠키요청 허용
        configuration.addExposedHeader("Authentication");
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", configuration);
        return source;
    }
}


```

</details>


<details close>
<summary>MyJwtAuthenticationFilter.java</summary>

<br>

```java
package com.macro.hjstore.core.auth.jwt;

import com.auth0.jwt.exceptions.SignatureVerificationException;
import com.auth0.jwt.exceptions.TokenExpiredException;
import com.auth0.jwt.interfaces.DecodedJWT;
import com.macro.hjstore.core.auth.session.MyUserDetails;
import com.macro.hjstore.model.user.User;
import com.macro.hjstore.model.user.UserRole;
import lombok.extern.slf4j.Slf4j;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.web.authentication.www.BasicAuthenticationFilter;

import javax.servlet.FilterChain;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;

@Slf4j
public class MyJwtAuthenticationFilter extends BasicAuthenticationFilter {

    public MyJwtAuthenticationFilter(AuthenticationManager authenticationManager){
        super(authenticationManager);
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
    throws IOException, ServletException {
        String prefixJwt = request.getHeader(MyJwtProvider.ACCESS_HEADER);

        if(prefixJwt == null){
            chain.doFilter(request,response);
            return;
        }

        String jwt = prefixJwt.replace(MyJwtProvider.TOKEN_PREFIX,"");
        try {

            DecodedJWT decodedJWT = MyJwtProvider.verify(jwt);
            Long id = decodedJWT.getClaim("id").asLong();
            String role = decodedJWT.getClaim("role").asString();
            UserRole userRole = UserRole.valueOf(role.toUpperCase());
            // 시큐리티에서 UserService사용해서 패스워드 아이디 체크 안하고, 전부 컨트롤러에서 체크할거다.

            User user = User.builder().id(id).role(userRole).build(); // db에서 실제 아이디를 찾지않고 강제로 Authentication객체만들어서 토큰만 검증
            MyUserDetails userDetails = new MyUserDetails(user);
            Authentication authentication = new UsernamePasswordAuthenticationToken(
                    userDetails, userDetails.getPassword(),userDetails.getAuthorities()
            );
            SecurityContextHolder.getContext().setAuthentication(authentication);

        }catch (SignatureVerificationException sve) {
            log.error("토큰 검증 실패");
        }catch(TokenExpiredException tee){
            log.error("토큰 만료");


            // 리프레시 토큰 확인 및 액세스 토큰 발급
            String refreshJwt = request.getHeader(MyJwtProvider.REFRESH_HEADER);
            if (refreshJwt != null) {
                String refresh = refreshJwt.replace(MyJwtProvider.REFRESH_HEADER, "");
                User userPS= MyJwtProvider.refreshVerify(refresh);

                // 액세스 토큰 발급
                String newAccessToken = MyJwtProvider.create(userPS);
                response.setHeader(MyJwtProvider.ACCESS_HEADER, newAccessToken);
                System.out.println("액세스 토큰 재발급 완료.");

                // doFilterInternal() 다시 실행
                doFilterInternal(request, response, chain);
            } else {
                log.error("리프레시 토큰 없음");
            }
        }finally {
            chain.doFilter(request, response);
        }
    }
}


```

</details>


<details close>
<summary>MyJwtProvider.java</summary>

<br>

```java
package com.macro.hjstore.core.auth.jwt;

import com.auth0.jwt.JWT;
import com.auth0.jwt.algorithms.Algorithm;
import com.auth0.jwt.exceptions.SignatureVerificationException;
import com.auth0.jwt.exceptions.TokenExpiredException;
import com.auth0.jwt.interfaces.DecodedJWT;
import com.macro.hjstore.core.exception.Exception401;
import com.macro.hjstore.core.exception.Exception404;
import com.macro.hjstore.model.token.RefreshTokenEntity;
import com.macro.hjstore.model.token.TokenJPQLRepository;
import com.macro.hjstore.model.token.TokenRepository;
import com.macro.hjstore.model.token.TokenStatus;
import com.macro.hjstore.model.user.User;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.util.Pair;
import org.springframework.stereotype.Component;

import java.util.Date;
import java.util.UUID;

@Component
public class MyJwtProvider {

    private static final String SUBJECT = "macroStore";
    private static final int EXP = 1000 * 60 * 60 * 24; //24시간
    public static final String TOKEN_PREFIX = "Bearer ";
    public static final String ACCESS_HEADER = "Authorization";
    private static final String ACCESS_SECRET = "gamja";

    protected static final int EXP_REFRESH = 1000 * 60 * 60* 24 * 7; // 7일
    public static final String REFRESH_HEADER = "RefreshToken";
    public static final String REFRESH_SECRET = "gamjagogi";

    @Autowired
    private static TokenJPQLRepository tokenJPQLRepository;

    public static String create(User user){
        String jwt = JWT.create()
                .withSubject(SUBJECT)
                .withExpiresAt(new Date(System.currentTimeMillis() + EXP))
                .withClaim("id", user.getId())
                .withClaim("role", user.getRole().name()) // enum -> String
                .sign(Algorithm.HMAC512(ACCESS_SECRET));
        return TOKEN_PREFIX + jwt;
    }

    public static DecodedJWT verify(String jwt) throws SignatureVerificationException,TokenExpiredException {
        DecodedJWT decodedJWT = JWT.require(Algorithm.HMAC512(ACCESS_SECRET))
                .build().verify(jwt);
        return decodedJWT;
    }

    public static User refreshVerify(String refreshToken)throws SignatureVerificationException, TokenExpiredException {
        DecodedJWT decodedJWT = JWT.require(Algorithm.HMAC512(ACCESS_SECRET))
                .build().verify(refreshToken);
        String uuid = decodedJWT.getClaim("uuid").asString();
        User userPS = tokenJPQLRepository.findByUuid(uuid)
                .orElseThrow(()-> new Exception404("토큰을 찾을 수가 없습니다."));
        return userPS;
    }


    public static Pair<String, RefreshTokenEntity>createRefresh(User user) {
        // 1. uuid를 만든다.
        // 2. RefreshTokenEntity를 사용해서,( user, uuid, TokenStatus.VALID  )
        // 3. return Pair(jwt, refreshToken)
        String uuid = UUID.randomUUID().toString();

        RefreshTokenEntity refreshToken = new RefreshTokenEntity(user, uuid, TokenStatus.VALID);
        String jwt = JWT.create()
                .withSubject(SUBJECT)
                .withExpiresAt(new Date(System.currentTimeMillis() + EXP_REFRESH))
                .withClaim("uuid", uuid)
                .sign(Algorithm.HMAC512(REFRESH_SECRET));
        return Pair.of(TOKEN_PREFIX + jwt, refreshToken); // new 안하고, Pair.of() 왜일까?
    }
}


```

</details>


<details close>
<summary>MyUserDetails.java</summary>

<br>

```java
package com.macro.hjstore.core.auth.session;

import com.macro.hjstore.model.user.User;
import lombok.Getter;
import lombok.Setter;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import java.util.ArrayList;
import java.util.Collection;

@Getter
@Setter
public class MyUserDetails implements UserDetails {

    private User user;

    public MyUserDetails(User user){
        this.user = user;
    }

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities(){
        Collection<GrantedAuthority> collector = new ArrayList<>();
        collector.add(() -> user.getRole().toString());
        return collector;
    }

    @Override
    public String getPassword(){
        return user.getPassword();
    }

    @Override
    public String getUsername(){
        return user.getUsername();
    }

    @Override
    public boolean isAccountNonExpired(){
        return true;
    }

    @Override
    public boolean isAccountNonLocked(){
        return true;
    }

    @Override
    public boolean isCredentialsNonExpired(){
        return true;
    }

    @Override
    public boolean isEnabled(){
        return true;
    }
}


```

</details>


<details close>
<summary>MyUserDetailsService.java</summary>

<br>

```java
package com.macro.hjstore.core.auth.session;

import com.macro.hjstore.model.user.User;
import com.macro.hjstore.model.user.UserRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.DependsOn;
import org.springframework.security.authentication.InternalAuthenticationServiceException;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;

// 여기에서 db에 접근해서, 유저 패스워드 검사도 가능하지만, 여기서는 email만 확인하는 로직은 혹시모르니 만들어둔다.

@Service
public class MyUserDetailsService implements UserDetailsService {


    private UserRepository userRepository;

    public MyUserDetailsService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }


    // username이 아니라, user email을 찾는 로직이다.
    @Override
    public UserDetails loadUserByUsername(String email) throws UsernameNotFoundException {
        System.out.println(email);

        User userPS = userRepository.findByEmail(email).orElseThrow(
                () -> new InternalAuthenticationServiceException("인증 실패")); // 나중에 테스트할 때 설명해드림.


        return new MyUserDetails(userPS);
    }
}


```

</details>


<details close>
<summary>CustomAuthenticationProvider.java</summary>

<br>

```java
package com.macro.hjstore.core.auth.session;

import com.macro.hjstore.model.user.UserRepository;
import com.sun.jna.platform.win32.COM.util.annotation.ComInterface;
import lombok.NoArgsConstructor;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.security.authentication.AuthenticationProvider;
import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.stereotype.Component;

@Slf4j
@NoArgsConstructor
@Component
public class CustomAuthenticationProvider implements AuthenticationProvider {

    @Autowired
    private MyUserDetailsService userDetailsService;

    @Autowired
    private BCryptPasswordEncoder passwordEncoder;


    @Override
    public Authentication authenticate(Authentication authentication) throws AuthenticationException {
        String username = authentication.getName();
        String password = authentication.getCredentials().toString();

        UserDetails userDetails = userDetailsService.loadUserByUsername(username);


        if (passwordEncoder.matches(password, userDetails.getPassword())) {
            return new UsernamePasswordAuthenticationToken(userDetails, password, userDetails.getAuthorities());
        } else {
            throw new BadCredentialsException("Invalid username or password");
        }
    }

    @Override
    public boolean supports(Class<?> authenticationType) {
        return authenticationType.equals(UsernamePasswordAuthenticationToken.class);
    }
}


```

</details>



***




<details close>
<summary>UserController.java</summary>

<br>

```java
package com.macro.hjstore.controller;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.PropertyNamingStrategy;
import com.macro.hjstore.core.auth.session.MyUserDetails;
import com.macro.hjstore.core.exception.Exception401;
import com.macro.hjstore.core.exception.Exception404;
import com.macro.hjstore.core.util.Fetch;
import com.macro.hjstore.dto.ResponseDTO;
import com.macro.hjstore.dto.user.KakaoToken;
import com.macro.hjstore.dto.user.OAuthProfile;
import com.macro.hjstore.dto.user.UserRequest;
import com.macro.hjstore.dto.user.UserResponse;

import com.macro.hjstore.model.user.User;
import com.macro.hjstore.service.UserService;
import lombok.RequiredArgsConstructor;
import org.springframework.data.util.Pair;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpMethod;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.util.LinkedMultiValueMap;
import org.springframework.util.MultiValueMap;
import org.springframework.validation.Errors;
import org.springframework.web.bind.annotation.*;

import javax.validation.Valid;
import javax.servlet.http.HttpSession;
import java.util.UUID;

@RequiredArgsConstructor
@RestController
public class UserController {

    private final UserService userService;
    private final HttpSession session;
    private String clientId = "c4ea7b717441096606e933d562d8f8a6";
    private String redirectUri = "http://localhost:3000/auth";
    private String authorizationCode;
    private String grantType = "authorization_code";


    @PostMapping("/login")
    public ResponseEntity<?> login(@RequestBody @Valid UserRequest.LoginInDTO loginInDTO, Errors errors) {

        Pair<String,String>tokenUS = userService.로그인(loginInDTO);
        //checkpoint : loginOutDTO를 다시 만들어라.
        UserResponse.LoginOutDTO loginOutDTO = userService.이메일로회원조회(loginInDTO.getEmail());

        System.out.println(tokenUS.getFirst());

        HttpHeaders headers = new HttpHeaders();
        headers.add("Access-Control-Expose-Headers", "access-token, refresh-token"); // 추가
        headers.add("access-token", tokenUS.getFirst());
        headers.add("refresh-token", tokenUS.getSecond());

        String accessToken = headers.getFirst("access-token");
        System.out.println("Access Token: " + accessToken);

        ResponseDTO<?> responseDTO = new ResponseDTO<>(loginOutDTO);

        return ResponseEntity.ok()
                .headers(headers)
                .body(responseDTO);
    }

    @PostMapping("/login/kakao")
    public ResponseEntity<?> kakaoLogin(@RequestBody @Valid UserRequest.LoginKakao loginKakao,Errors errors) throws JsonProcessingException {

        if(loginKakao==null || loginKakao.getCode().isEmpty()){
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
        System.out.println("카카오로그인 진입!");
        String code = loginKakao.getCode();
        MultiValueMap<String,String> body = new LinkedMultiValueMap<>();
        body.add("grant_type", grantType);
        body.add("client_id", clientId);
        body.add("redirect_uri", redirectUri);
        body.add("code", code);
        authorizationCode = code;

        System.out.println("인가코드로 가져오기!!");
        ResponseEntity<String> codeEntity = Fetch.kakao("https://kauth.kakao.com/oauth/token"
                , HttpMethod.POST, body);

        // 3. access token으로 카카오의 홍길동 resource 접근 가능해짐 -> access token을 파싱하고
        ObjectMapper om = new ObjectMapper();
        om.setPropertyNamingStrategy(PropertyNamingStrategy.SNAKE_CASE);
        KakaoToken kakaoToken = om.readValue(codeEntity.getBody(), KakaoToken.class);

        // 4. access token으로 email 정보 받기 (ssar@gmail.com)
        ResponseEntity<String> tokenEntity = Fetch.kakao("https://kapi.kakao.com/v2/user/me", HttpMethod.POST, kakaoToken.getAccessToken());
        OAuthProfile oAuthProfile = om.readValue(tokenEntity.getBody(), OAuthProfile.class);

        String email = oAuthProfile.getKakaoAccount().getEmail();
        // 5. 해당 provider_id 값으로 회원가입되어 있는 user의 username 정보가 있는지 DB 조회 (X)
        User userPS = userService.카카오이메일찾기(email);

        // 6. 있으면 그 user 정보로 session 만들어주고, (자동로그인) (X)
        if(userPS != null){
            System.out.println("디버그 : 회원정보가 있어서 로그인을 바로 진행합니다");
            Pair<String,String>tokenUS = userService.카카오인증후토큰만들기(userPS);
            //checkpoint : loginOutDTO를 다시 만들어라.
            UserResponse.LoginOutDTO loginOutDTO = userService.이메일로회원조회(userPS.getEmail());

            System.out.println("카카오 액세스토큰"+tokenUS.getFirst());

            HttpHeaders headers = new HttpHeaders();
            headers.add("Access-Control-Expose-Headers", "access-token, refresh-token"); // 추가
            headers.add("access-token", tokenUS.getFirst());
            headers.add("refresh-token", tokenUS.getSecond());
            headers.add("kakao-access-token",kakaoToken.getAccessToken());
            headers.add("kakao-refresh-token",kakaoToken.getRefreshToken());

            String accessToken = headers.getFirst("access-token");
            System.out.println("Access Token: " + accessToken);

            ResponseDTO<?> responseDTO = new ResponseDTO<>(loginOutDTO);

            return ResponseEntity.ok()
                    .headers(headers)
                    .body(responseDTO);
        }

        // 7. 없으면 강제 회원가입 시키고, 그 정보로 session 만들어주고, (자동로그인)
        if(userPS == null){
            System.out.println("디버그 : 회원정보가 없어서 회원가입 후 로그인을 바로 진행합니다");
            Pair<String,String>tokenUS = userService.카카오인증가입후토큰만들기(email);

            UserResponse.LoginOutDTO loginOutDTO = userService.이메일로회원조회(email);

            System.out.println("카카오 액세스토큰"+tokenUS.getFirst());

            HttpHeaders headers = new HttpHeaders();
            headers.add("Access-Control-Expose-Headers", "access-token, refresh-token"); // 추가
            headers.add("access-token", tokenUS.getFirst());
            headers.add("refresh-token", tokenUS.getSecond());
            headers.add("kakao-access-token",kakaoToken.getAccessToken());
            headers.add("kakao-refresh-token",kakaoToken.getRefreshToken());

            String accessToken = headers.getFirst("access-token");
            System.out.println("Access Token: " + accessToken);

            ResponseDTO<?> responseDTO = new ResponseDTO<>(loginOutDTO);

            return ResponseEntity.ok()
                    .headers(headers)
                    .body(responseDTO);
        }

        return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
    }

    @PostMapping("/join")
    @Transactional
    public ResponseEntity<?> join(@RequestBody @Valid UserRequest.JoinInDTO joinInDTO, Errors errors){

        User userPS = userService.이메일로회원찾기(joinInDTO.getEmail());
        if(userPS!=null){
            return ResponseEntity.status(HttpStatus.CONFLICT).build();
        }
        try {
            userService.회원가입(joinInDTO);
        }catch (Exception e){
            System.out.println("에러내용:"+e.getMessage());
            return  ResponseEntity.status(HttpStatus.BAD_REQUEST).build();
        }
        return ResponseEntity.ok().build();
    }

    @GetMapping("/auth/user/{id}")
    public ResponseEntity<?> profile(@PathVariable("id")Long id,@AuthenticationPrincipal MyUserDetails myUserDetails){
        if(myUserDetails.getUser().getId()==id){
            User userPS = userService.회원찾기(id);
            UserResponse.GetProfile profile = new UserResponse.GetProfile(userPS);
            ResponseDTO<?>responseDTO = new ResponseDTO<>(profile);
            return ResponseEntity.ok().body(responseDTO);
        }else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @PostMapping("/auth/user/update/name/{id}")
    public ResponseEntity<?> updateUsername(@PathVariable("id")Long id,@RequestBody UserRequest.EditUsername updateName,@AuthenticationPrincipal MyUserDetails myUserDetails){
        if(myUserDetails.getUser().getId()==id){
            User userPS = userService.회원찾기(id);
            System.out.println("업데이트이름"+updateName.getUsername());
            userPS.updateName(updateName.getUsername());
            userService.회원업데이트(userPS);
            return ResponseEntity.ok().build();
        }else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @PostMapping("/auth/user/update/birth/{id}")
    public ResponseEntity<?> updateBirth(@PathVariable("id")Long id,@RequestBody UserRequest.EditBirth updateBirth,@AuthenticationPrincipal MyUserDetails myUserDetails){
        if(myUserDetails.getUser().getId()==id){
            User userPS = userService.회원찾기(id);
            System.out.println("업데이트생년월일"+updateBirth.getBirth());
            userPS.updateBirth(updateBirth.getBirth());
            userService.회원업데이트(userPS);
            return ResponseEntity.ok().build();
        }else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @PostMapping("/auth/user/update/address/{id}")
    public ResponseEntity<?> updateAddress(@PathVariable("id")Long id,@RequestBody UserRequest.EditAddress updateAddress,@AuthenticationPrincipal MyUserDetails myUserDetails){
        if(myUserDetails.getUser().getId()==id){
            User userPS = userService.회원찾기(id);

            userPS.updateAddress(updateAddress.getAddress(),updateAddress.getDetailAddress());
            userService.회원업데이트(userPS);
            return ResponseEntity.ok().build();
        }else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @PostMapping("/auth/user/update/tel/{id}")
    public ResponseEntity<?> updateTel(@PathVariable("id")Long id,@RequestBody UserRequest.EditTel updateTel,@AuthenticationPrincipal MyUserDetails myUserDetails){
        if(myUserDetails.getUser().getId()==id){
            User userPS = userService.회원찾기(id);

            userPS.updateTel(updateTel.getTel());
            userService.회원업데이트(userPS);
            return ResponseEntity.ok().build();
        }else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

}
```
</details>


<details close>
<summary>UserService.java</summary>

<br>

```java

package com.macro.hjstore.service;

import com.macro.hjstore.core.annotation.MyLog;
import com.macro.hjstore.core.auth.jwt.MyJwtProvider;
import com.macro.hjstore.core.auth.session.MyUserDetails;
import com.macro.hjstore.core.auth.session.MyUserDetailsService;
import com.macro.hjstore.core.exception.Exception400;
import com.macro.hjstore.core.exception.Exception401;
import com.macro.hjstore.core.exception.Exception404;
import com.macro.hjstore.dto.user.KakaoToken;
import com.macro.hjstore.dto.user.UserRequest;
import com.macro.hjstore.dto.user.UserResponse;
import com.macro.hjstore.model.token.RefreshTokenEntity;
import com.macro.hjstore.model.token.TokenRepository;
import com.macro.hjstore.model.token.TokenStatus;
import com.macro.hjstore.model.user.User;
import com.macro.hjstore.model.user.UserRepository;
import com.macro.hjstore.model.user.UserRole;
import lombok.RequiredArgsConstructor;
import org.springframework.data.util.Pair;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.AuthenticationProvider;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.UUID;

// DB에서 사용자 정보 조회

// 비밀번호 확인

// 아이디, 비밀번호 확인이되면, UsernamePasswordToken객체를 사용해서, Authentication에 유저정보를 등록한다.\

//로그인 성공하면 액세스 토큰, 리프레시 토큰 발급. 리프레시 토큰의 uuid은 DB에 저장


@Transactional(readOnly = true)
@RequiredArgsConstructor
@Service
public class UserService {

    private final AuthenticationManager authenticationManager;
    private final UserRepository userRepository;
    private final TokenRepository tokenRepository;


    @MyLog
    public Pair<String, String> 로그인(UserRequest.LoginInDTO loginInDTO) {
        try {
            System.out.println(loginInDTO.getEmail() + " " + loginInDTO.getPassword());

            UsernamePasswordAuthenticationToken usernamePasswordAuthenticationToken
                    = new UsernamePasswordAuthenticationToken(loginInDTO.getEmail(), loginInDTO.getPassword());


            Authentication authentication = authenticationManager.authenticate(usernamePasswordAuthenticationToken);
            MyUserDetails myUserDetails = (MyUserDetails) authentication.getPrincipal();


            String accessjwt = MyJwtProvider.create(myUserDetails.getUser());
            Pair<String, RefreshTokenEntity> rtInfo = MyJwtProvider.createRefresh(myUserDetails.getUser());

            //로그인 성공하면 액세스 토큰, 리프레시 토큰 발급. 리프레시 토큰의 uuid은 DB에 저장
            tokenRepository.save(rtInfo.getSecond());

            return Pair.of(accessjwt, rtInfo.getFirst());
        } catch (Exception e) {
            throw new Exception401("인증되지 않았습니다.");
        }
    }


    @MyLog
    public Pair<String, String> 카카오인증후토큰만들기(User user) {
        try {

            // 이부분 수정해야댐!!!!!!! 7/28 해야될것!!!
            System.out.println("카카오인증후토큰만들기 진입");
            System.out.println(user.getEmail() + " " + user.getCustomerKey());


            UsernamePasswordAuthenticationToken usernamePasswordAuthenticationToken
                    = new UsernamePasswordAuthenticationToken(user.getEmail(), user.getCustomerKey());

            System.out.println("시큐리티 인증토큰 등록!");
            Authentication authentication = authenticationManager.authenticate(usernamePasswordAuthenticationToken);
            System.out.println("유저디테일객체 만들기!");
            MyUserDetails myUserDetails = (MyUserDetails) authentication.getPrincipal();


            System.out.println("액세스 토큰 등록!!");

            String accessjwt = MyJwtProvider.create(myUserDetails.getUser());
            Pair<String, RefreshTokenEntity> rtInfo = MyJwtProvider.createRefresh(myUserDetails.getUser());

            //로그인 성공하면 액세스 토큰, 리프레시 토큰 발급. 리프레시 토큰의 uuid은 DB에 저장
            tokenRepository.save(rtInfo.getSecond());

            return Pair.of(accessjwt, rtInfo.getFirst());
        } catch (Exception e) {
            throw new Exception401("인증되지 않았습니다.");
        }
    }

    @MyLog
    public Pair<String, String> 카카오인증가입후토큰만들기(String email) {
        try {
            BCryptPasswordEncoder encoder = new BCryptPasswordEncoder();
            String customerKey = "ID_" + UUID.randomUUID().toString();
            String userEmail = email;
            System.out.println("카카오인증가입 진입, 이메일:" + userEmail);
            User userPS = User.builder()
                    .email(userEmail)
                    .password(encoder.encode(customerKey))
                    .username("need update")
                    .role(UserRole.ROLE_USER)
                    .customerKey(customerKey)
                    .birth("kakao_user: need updating.")
                    .provider("kakao")
                    .status(true)
                    .build();
            userRepository.save(userPS);
            System.out.println("카카오회원가입완료!");

            User user = userRepository.findByKakaoEmail(email);
            System.out.println(user.getEmail());

            System.out.println(user.getEmail() + " " + customerKey);


            UsernamePasswordAuthenticationToken usernamePasswordAuthenticationToken
                    = new UsernamePasswordAuthenticationToken(user.getEmail(), customerKey);

            System.out.println("시큐리티 인증토큰 등록!");
            Authentication authentication = authenticationManager.authenticate(usernamePasswordAuthenticationToken);
            System.out.println("유저디테일객체 만들기!");
            MyUserDetails myUserDetails = (MyUserDetails) authentication.getPrincipal();

            System.out.println("액세스 토큰 등록!!");

            String accessjwt = MyJwtProvider.create(myUserDetails.getUser());
            Pair<String, RefreshTokenEntity> rtInfo = MyJwtProvider.createRefresh(myUserDetails.getUser());

            //로그인 성공하면 액세스 토큰, 리프레시 토큰 발급. 리프레시 토큰의 uuid은 DB에 저장
            tokenRepository.save(rtInfo.getSecond());

            return Pair.of(accessjwt, rtInfo.getFirst());
        } catch (Exception e) {
            throw new Exception401("인증되지 않았습니다.");
        }
    }

    @MyLog
    public UserResponse.LoginOutDTO 이메일로회원조회(String email) {
        User userPS = userRepository.findByEmail(email)
                .orElseThrow(() -> new Exception400(email, "해당 유저를 찾을 수 없습니다."));

        System.out.println(userPS.getRole().toString());
        UserResponse.LoginOutDTO loginOutDTO = new UserResponse.LoginOutDTO(userPS.getUsername(), userPS.getId(), userPS.getRole().toString());
        return loginOutDTO;
    }
    @MyLog
    public User 이메일로회원찾기(String email) {
        User userPS = userRepository.findByKakaoEmail(email);
        return userPS;
    }


    @MyLog
    public User 카카오이메일찾기(String email) {
        User userPS = userRepository.findByKakaoEmail(email);
        return userPS;
    }

    @MyLog
    public void 회원가입(UserRequest.JoinInDTO joinInDTO) throws Exception {
        BCryptPasswordEncoder encoder = new BCryptPasswordEncoder();
        String customerKey = "ID_" + UUID.randomUUID().toString();
        User userPS = User.builder()
                .email(joinInDTO.getEmail())
                .password(encoder.encode(joinInDTO.getPassword()))
                .username(joinInDTO.getUsername())
                .birth(joinInDTO.getBirth())
                .role(UserRole.ROLE_USER)
                .customerKey(customerKey)
                .status(true)
                .build();
        userRepository.save(userPS);
    }

    @MyLog
    public User 회원찾기(Long id) {
        User userPS = userRepository.findById(id)
                .orElseThrow(() -> new Exception404("회원을 찾을 수 없습니다"));
        return userPS;
    }

    @MyLog
    @Transactional
    public void 회원업데이트(User user){
        userRepository.save(user);
    }

}

```
</details>

<details close>
<summary>UserRequest.java</summary>

<br>

```java
package com.macro.hjstore.dto.user;

import com.macro.hjstore.model.user.User;
import com.macro.hjstore.model.user.UserRole;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

import javax.validation.constraints.NotEmpty;
import javax.validation.constraints.Pattern;
import javax.validation.constraints.Size;
import java.time.LocalDate;

public class UserRequest {

    @Getter
    @Setter
    public static class LoginInDTO{
        @NotEmpty
        @Pattern(regexp = "^[\\w._%+-]+@[\\w.-]+\\.[a-zA-Z]{2,6}$", message = "이메일 형식으로 작성해주세요")
        private String email;

        @NotEmpty
        @Size(min = 4, max = 20)
        private String password;

    }
    @Getter
    public static class LoginKakao{
        @NotEmpty
        private String code;

        public LoginKakao(String code) {
            this.code = code;
        }
    }

    @Getter
    @Setter
    public static class JoinInDTO{
        @NotEmpty
        @Pattern(regexp = "^[\\w._%+-]+@[\\w.-]+\\.[a-zA-Z]{2,6}$", message = "이메일 형식으로 작성해주세요")
        private String email;

        @NotEmpty
        @Size(min = 4, max = 20)
        private String password;

        @NotEmpty
        @Pattern(regexp = "^[a-zA-Z가-힣]{1,20}$", message = "한글/영문 1~20자 이내로 작성해주세요")
        private String username;

        @NotEmpty
        private String birth;

        public User toEntity(){
            return User.builder()
                    .email(email)
                    .password(password)
                    .username(username)
                    .birth(birth)
                    .build();
        }
    }

    @Getter
    @NoArgsConstructor
    public static class EditUsername{

        private String username;
    }
    @Getter
    @NoArgsConstructor
    public static class EditBirth{

        private String birth;
    }
    @Getter
    @NoArgsConstructor
    public static class EditAddress{

        private String address;

        private String detailAddress;
    }
    @Getter
    @NoArgsConstructor
    public static class EditTel{

        private String tel;
    }
}

```
</details>


<details close>
<summary>UserResponse.java</summary>

<br>

```java
package com.macro.hjstore.dto.user;

import com.macro.hjstore.model.user.User;
import lombok.*;

import javax.validation.constraints.NotEmpty;
import javax.validation.constraints.Pattern;


public class UserResponse {

    @Getter
    @Setter
    public static class LoginOutDTO{

        @NotEmpty
        @Pattern(regexp = "^[a-zA-Z가-힣]{1,20}$", message = "한글/영문 1~20자 이내로 작성해주세요")
        private String username;

        private Long userId;

        private String userRole;

        public LoginOutDTO(String username, Long userId, String userRole) {
            this.username = username;
            this.userId = userId;
            this.userRole = userRole;
        }
    }

    @Getter
    @AllArgsConstructor
    public static class GetProfile{

        private String email;

        private String username;

        private String birth;

        private String tel;

        private String address;

        private String detailAddress;

        public GetProfile(User user){
            this.email = user.getEmail();
            this.username = user.getUsername();
            this.birth = user.getBirth();
            this.tel = user.getTel();
            this.address = user.getAddress();
            this.detailAddress = user.getDetailAddress();
        }

    }
}

```
</details>


<details close>
<summary>KakaoToken.java</summary>

<br>

```java
package com.macro.hjstore.dto.user;

import lombok.Getter;
import lombok.Setter;

@Setter
@Getter
public class KakaoToken {
    private String accessToken;
    private String tokenType;
    private String refreshToken;
    private int expiresIn;
    private String scope;
    private int refreshTokenExpiresIn;
}

```
</details>


<details close>
<summary>OAuthProfile.java</summary>

<br>

```java
package com.macro.hjstore.dto.user;

import com.fasterxml.jackson.annotation.JsonProperty;
import lombok.Getter;
import lombok.Setter;

@Getter @Setter
public class OAuthProfile {
    private Long id;
    @JsonProperty("connected_at")
    private String connectedAt;
    @JsonProperty("kakao_account")
    private KakaoAccount kakaoAccount;

    @Getter @Setter
    public class KakaoAccount {
        @JsonProperty("has_email")
        private Boolean hasEmail;
        @JsonProperty("email_needs_agreement")
        private Boolean emailNeedsAgreement;
        @JsonProperty("is_email_valid")
        private Boolean isEmailValid;
        @JsonProperty("is_email_verified")
        private Boolean isEmailVerifed;
        private String email;
    }
}

```
</details>


<details close>
<summary>ResponseDTO</summary>

<br>

```java
package com.macro.hjstore.dto;

import lombok.Getter;
import org.springframework.http.HttpStatus;


// 기본생성자 성공, 그 외에 추가로 매개변수가 존재한 생성자를 사용해서, 하나는 데이터를 전달하는 성공!, 하나는 실패
@Getter
public class ResponseDTO<T> {

    private Integer status;

    private String msg;

    private T data;

    public ResponseDTO(){
        this.status = HttpStatus.OK.value();
        this.msg = "성공";
    }

    public ResponseDTO(T data){
        this.status = HttpStatus.OK.value();
        this.data = data;
        this.msg = "성공";
    }

    public ResponseDTO(HttpStatus httpStatus, String msg, T data){
        this.status = httpStatus.value(); // 밸류!!붙여줘라.
        this.msg = msg; // 에러제목
        this.data = data; // 에러내용
    }
}

```
</details>


<details close>
<summary>User.java</summary>

<br>

```java
package com.macro.hjstore.model.user;

import com.macro.hjstore.model.cart.Cart;
import com.macro.hjstore.model.notice.Notice;
import com.macro.hjstore.model.order.Order;
import lombok.*;

import javax.persistence.*;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.List;

@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Entity
@Table(name = "user_tb")
public class User {

    @Id
    @Column(name = "user_id")
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true,nullable = false, length = 20)
    private String email;

    @Column(name = "password", nullable = false, length = 60)
    private String password;

    @Column(name="profile", nullable = true)
    private String profile;

    @Column(name = "address", nullable = true)
    private String address;

    @Column(name = "detail_address", nullable = true)
    private String detailAddress;

    @Column(name = "full_address", nullable = true)
    private String pullAddress = address +" "+detailAddress;

    @Column(name = "phone_number", nullable = true)
    private String tel;

    // 기본 권한이 유저이다. 나중에 setRole()로 변경도 가능하다.
    @Column(name="role", nullable = false)
    @Enumerated(EnumType.STRING)
    private UserRole role;

    @Column(name = "username",nullable = false, length = 20)
    private String username;

    @Column(name ="birth" ,nullable = false) //checkpoint : 생년월일 이대로해도되나!?
    private String birth;

    @Column(name = "status",nullable = false)
    private Boolean status; // true 계정활성화, false 계정비활성

    @Column(name = "provider", nullable = true)
    private String provider;


    @Column(name = "customer_key", nullable = true)
    private String customerKey;

    @Column(name = "created_at")
    private LocalDateTime createdAt;
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;


    @OneToOne(mappedBy = "user", fetch = FetchType.LAZY)
    @JoinColumn(name="cart_id") // 무한 참조
    private Cart cart;

    @OneToMany(mappedBy = "user",fetch = FetchType.LAZY)
    private List<Notice> noticeList;


    public void changeProfile(String profile) {
        this.profile = profile;
    }


    public void changePassword(String password) {
        this.password = password;
    }


    @PrePersist
    protected void onCreate(){
        this.createdAt = LocalDateTime.now();
    }

    @PreUpdate
    protected void onUpdate(){
        this.updatedAt = LocalDateTime.now();
    }


    public void updateName(String username){
        this.username = username;
    }

    public void updateBirth(String birth){
        this.birth = birth;
    }

    public void updateAddress(String address,String detailAddress){
        this.address = address;
        this.detailAddress = detailAddress;
    }

    public void updateTel(String tel){
        this.tel = tel;
    }

    @Builder
    public User(Long id, String email, String password, String profile, UserRole role, String username, String birth, Boolean status, String provider,String customerKey,String address,String detailAddress ,String tel ,LocalDateTime createdAt, LocalDateTime updatedAt, Cart cart,List<Notice>noticeList) {
        this.id = id;
        this.email = email;
        this.password = password;
        this.profile = profile;
        this.role = role;
        this.username = username;
        this.birth = birth;
        this.status = status;
        this.provider = provider;
        this.customerKey = customerKey;
        this.createdAt = createdAt;
        this.updatedAt = updatedAt;
        this.address = address;
        this.detailAddress = detailAddress;
        this.tel = tel;
        this.cart = cart;
        this.noticeList = noticeList;
    }
}

```
</details>


<details close>
<summary>UserRepository.java</summary>

<br>

```java
package com.macro.hjstore.model.user;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface UserRepository extends JpaRepository<User,Long> {

    @Query("select u from User u where u.email = :email")
    Optional<User> findByEmail(@Param("email") String email);

    @Query("select u from User u where u.email = :email")
    User findByKakaoEmail(@Param("email") String email);
}

```
</details>


<details close>
<summary>RefreshTokenEntity.java</summary>

<br>

```java
package com.macro.hjstore.model.token;

import com.macro.hjstore.model.user.User;
import lombok.AccessLevel;
import lombok.Getter;
import lombok.NoArgsConstructor;

import javax.persistence.*;
import java.time.LocalDateTime;

@Getter
@Entity
@Table(name = "token_tb")
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class RefreshTokenEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @JoinColumn(name = "user_id")
    @ManyToOne(fetch = FetchType.LAZY)
    private User user;

    @Column(nullable = false, unique = true)
    private String uuid;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private TokenStatus status;

    private LocalDateTime createdAt;

    private LocalDateTime updatedAt;

    @PrePersist
    protected void onCreate(){
        this.createdAt = LocalDateTime.now();
    }

    @PreUpdate
    protected void onUpdate(){
        this.updatedAt = LocalDateTime.now();
    }


    public RefreshTokenEntity(User user, String uuid, TokenStatus status) {
        this.user = user;
        this.uuid = uuid;
        this.status = status;
    }

    public void setStatus(TokenStatus expired){
        this.status = expired;
    }
}

```
</details>


<details close>
<summary>TokenJPQLRepository.java</summary>

<br>

```java
package com.macro.hjstore.model.token;

import com.macro.hjstore.model.user.User;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Repository;

import javax.persistence.EntityManager;
import javax.persistence.TypedQuery;
import java.util.Optional;

@RequiredArgsConstructor
@Repository
public class TokenJPQLRepository {
    private final EntityManager em;

    public Optional<User> findByUuid(String uuid) {
        TypedQuery<User> query = em.createQuery("SELECT t.user FROM RefreshTokenEntity t WHERE t.uuid = :uuid", User.class);
        query.setParameter("uuid", uuid);
        return query.getResultStream().findFirst();
    }
}


```
</details>


<details close>
<summary>TokenStatus.java</summary>

<br>

```java
package com.macro.hjstore.model.token;

public enum TokenStatus {
    VALID,EXPIRED,REVOKED
}

```
</details>



***


<details close>
<summary>LoginPage.js</summary>

<br>

```js
import React, {useEffect, useState} from 'react';
import {Login} from "../../components/Styles/Loginform/Login.style";
import {useNavigate, useLocation} from 'react-router-dom';
import axios from '../Request/RequestConfig.js';
import {ReactComponent as IconKakaoLogo} from '../../assets/kakaologo.svg'
import {Button, Card, Container} from "react-bootstrap";


const LoginPage = () => {
    const [isLoggedIn, setIsLoggedIn] = useState(false);
    const [email, setEmail] = useState('');
    const [password, setPassword] = useState('');
    const [loginError, setLoginError] = useState('');
    const code = new URL(window.location.href).searchParams.get("code");

    const buttonStyle = {
        width: '90px',
        height: '40px',
        fontSize: '14px',
        marginRight: '3px'
        // Add more styles here as needed
    };

    const iconStyle = {
        width: '40px', // 아이콘의 가로 크기를 지정합니다.
        height: '20px', // 아이콘의 세로 크기를 지정합니다.
        marginRight: '5px', // 아이콘과 텍스트 사이의 간격을 조절합니다.
        // Add more styles here as needed
    };

    const cardStyle = {
        minHeight: '40vh',
        marginTop: '50px',
        marginRight: '160px',
        marginLeft: '160px',
        marginBottom: '50px'
    };

    useEffect(() => {
        return console.log(code);
    }, [code]);


    const navigate = useNavigate();
    const location = useLocation();

    const SocialKakao = () => {
        const Rest_api_key = 'c4ea7b717441096606e933d562d8f8a6' //REST API KEY
        const redirect_uri = 'http://localhost:3000/auth' //Redirect URI
        // oauth 요청 URL
        const kakaoURL = `https://kauth.kakao.com/oauth/authorize?client_id=${Rest_api_key}&redirect_uri=${redirect_uri}&response_type=code&scope=account_email`
        const handleLogin = () => {
            window.location.href = kakaoURL
        }
        return (
            <Button onClick={handleLogin} style={buttonStyle}> {/* 여기에 버튼 스타일을 적용 */}
                <span className="kakao-icon">
                    <IconKakaoLogo style={{ width: '30px', height: '30px' }}/>
                    login
                </span>
            </Button>
        )
    }


    const handleLogin = async () => {
        try {
            const response = await axios.post('/login', JSON.stringify({email, password}), {
                headers: {
                    'Content-Type': 'application/json',
                },
            });

            if (response.status == 200) {
                // 로그인 성공 시 처리할 작업
                const accessToken = response.headers.get('access-token');
                const refreshToken = response.headers.get('refresh-token');

                console.log(accessToken);

                const data = await response.data;
                console.log(JSON.stringify(data)); // JSON 형태로 String형태로 출력
                console.log(data.data.username);
                console.log(data.data.userId);
                console.log(data.data.userRole);


                // 로그인 정보 저장
                sessionStorage.setItem('userData', JSON.stringify(data.data.username));
                sessionStorage.setItem('userData2', JSON.stringify(data.data.userId));
                sessionStorage.setItem('userRole', JSON.stringify(data.data.userRole));

                // 액세스 토큰과 리프레시 토큰을 localStorage에 저장
                localStorage.setItem('accessToken', accessToken);
                localStorage.setItem('refreshToken', refreshToken);
                setIsLoggedIn(true);
                //gamja@gmail.com
                navigate('/');
                window.location.reload();
            } else {
                // 로그인 실패 시 처리할 작업
                setLoginError('로그인에 실패했습니다. 다시 시도해주세요.');
            }
        } catch (error) {
            console.error('로그인 요청 중 오류가 발생했습니다.', error);
            setLoginError('로그인 요청 중 오류가 발생했습니다.');
        }
    };

    const handleJoin = () => {
        navigate('/join')
    }


    return (
        <div style={cardStyle}>
        <Container fluid >
            <Card border="primary">
                <h1 style={{fontSize:'50px'}}>로그인</h1>
                <Login className="d-grid gap-2">
                    <input
                        type="email"
                        placeholder="Email"
                        value={email}
                        maxLength={50}
                        onChange={(e) => setEmail(e.target.value)}
                    />
                    <input
                        type="password"
                        placeholder="Password"
                        value={password}
                        maxLength={40}
                        onChange={(e) => setPassword(e.target.value)}
                    />

                </Login>
                <div className="ui-button" style={{marginBottom:'30px'}}>
                    <Button onClick={handleLogin} style={buttonStyle}>로그인</Button>
                    <SocialKakao/>
                    <Button onClick={handleJoin} style={buttonStyle}>회원가입</Button>
                </div>
            </Card>
        </Container>
        </div>
    );
}

export default LoginPage;
```
</details>


<details close>
<summary>KakaoLogin.jsx</summary>

<br>

```jsx
import React, {useEffect, useState} from "react"
import axios from "../Request/RequestConfig";
import {useNavigate} from "react-router-dom";
import './KakaoLogo.css';


const KakaoLogin = () => {
    const [isLoggedIn, setIsLoggedIn] = useState(false);
    const code = new URL(window.location.href).searchParams.get("code");
    const [loginError,setLoginError] = useState('');
    const navigate = useNavigate();

    useEffect(() => {
        console.log(code);
        requestAuthorize(code);
    }, [code]);


    const requestAuthorize = async (props) => {

        const code = props;
        console.log(code);
        try {
            const response = await axios.post('/login/kakao', JSON.stringify(code), {
                headers: {
                    'Content-Type': 'application/json',
                },
            });
            if (response.status == 200) {
                // 로그인 성공 시 처리할 작업
                const accessToken = response.headers.get('access-token');
                const refreshToken = response.headers.get('refresh-token');
                const kakaoAccessToken = response.headers.get('kakao-access-token');
                const kakaoRefreshToken = response.headers.get('kakao-refresh-token');

                console.log(accessToken);

                const data = await response.data;
                console.log(JSON.stringify(data)); // JSON 형태로 String형태로 출력
                console.log(data.data.username);
                console.log(data.data.userId);
                console.log(data.data.userRole);


                // 로그인 정보 저장
                sessionStorage.setItem('userData', JSON.stringify(data.data.username));
                sessionStorage.setItem('userData2', JSON.stringify(data.data.userId));
                sessionStorage.setItem('userRole', JSON.stringify(data.data.userRole));

                // 액세스 토큰과 리프레시 토큰을 localStorage에 저장
                localStorage.setItem('accessToken', accessToken);
                localStorage.setItem('refreshToken', refreshToken);
                localStorage.setItem('kakaoAccessToken', kakaoAccessToken);
                localStorage.setItem('kakaoRefreshToken', kakaoRefreshToken);
                console.log('토큰저장완료, 이제 홈으로');
                setIsLoggedIn(true);
                navigate('/');
            } else {
                // 로그인 실패 시 처리할 작업
                setLoginError('로그인에 실패했습니다. 다시 시도해주세요.');
            }
        } catch (error) {
            console.error('로그인 요청 중 오류가 발생했습니다.', error);
            setLoginError('로그인 요청 중 오류가 발생했습니다.');
        }
    };

    return(
        <div className="bg-info bg-gradient p-3 text-center mb-3">
            <h4 className="m-0">로그인 중..</h4>
        </div>

    )
}
export default KakaoLogin;

```
</details>


<details close>
<summary>JoinPage.js</summary>

<br>

```js
import React, { useState, useEffect } from 'react';
import { Form, Button, Alert } from 'react-bootstrap';
import { useNavigate } from 'react-router-dom';
import axios from '../Request/RequestConfig.js';

const JoinPage = () => {
    const navigate = useNavigate();
    const [email, setEmail] = useState('');
    const [password, setPassword] = useState('');
    const [confirmPassword, setConfirmPassword] = useState('');
    const [username, setUsername] = useState('');
    const [birth, setBirth] = useState('');
    const [passwordMismatch, setPasswordMismatch] = useState(false);


    useEffect(() => {
        // 비밀번호 일치 여부 확인
        setPasswordMismatch(password !== confirmPassword);
        return;
    }, [password, confirmPassword]);

    const handleJoin = async (e) => {
        e.preventDefault();

        // 이메일 형식 확인
        const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        if (!emailRegex.test(email)) {
            // 이메일 형식이 올바르지 않음
            return;
        }

        // 비밀번호 일치 여부 확인
        if (password !== confirmPassword) {
            // 비밀번호 불일치
            return;
        }

        // 이름이 한글인지 확인
        const nameRegex =  /^[A-Za-z가-힣]+$/;
        if (!nameRegex.test(username)) {
            alert('이름(닉네임)은 한글로 작성해주세요..');
            return;
        }

        try {
            const response = await axios.post('/join', JSON.stringify({ email, password, username, birth }),{
                headers: {
                    'Content-Type': 'application/json',
                },
            });

            if (response.status == 200) {
                navigate('/login');
            } else if(response.status == 409) {
                alert('중복된 이메일 아이디입니다.');
            }
        } catch (error) {
            console.log(error);
            if(error.response.status==409){
                alert('중복된 이메일 아이디입니다.');
            }
        }
    };

    return (
        <div>
            <h1>회원가입</h1>
            <Form onSubmit={handleJoin}>
                <Form.Group controlId="formBasicEmail">
                    <Form.Label>Email 주소</Form.Label>
                    <Form.Control
                        type="email"
                        placeholder="Email"
                        value={email}
                        onChange={(e) => setEmail(e.target.value)}
                    />
                </Form.Group>

                <Form.Group controlId="formBasicPassword">
                    <Form.Label>비밀번호</Form.Label>
                    <Form.Control
                        type="password"
                        placeholder="Password"
                        value={password}
                        onChange={(e) => setPassword(e.target.value)}
                    />
                </Form.Group>

                <Form.Group controlId="formBasicConfirmPassword">
                    <Form.Label>비밀번호 확인</Form.Label>
                    <Form.Control
                        type="password"
                        placeholder="Confirm Password"
                        value={confirmPassword}
                        onChange={(e) => setConfirmPassword(e.target.value)}
                    />
                    {passwordMismatch && (
                        <Alert variant="danger">
                            비밀번호와 확인 비밀번호가 일치하지 않습니다.
                        </Alert>
                    )}
                </Form.Group>

                <Form.Group controlId="formBasicName">
                    <Form.Label>이름  (닉네임)</Form.Label>
                    <Form.Control
                        type="text"
                        placeholder="이름"
                        value={username}
                        onChange={(e) => setUsername(e.target.value)}
                    />
                </Form.Group>

                <Form.Group controlId="formBasicBirth">
                    <Form.Label>생년월일</Form.Label>
                    <Form.Control
                        type="date"
                        placeholder="생년월일"
                        value={birth}
                        onChange={(e) => setBirth(e.target.value)}
                    />
                </Form.Group>

                <Button variant="primary" type="submit">
                    회원가입
                </Button>
            </Form>
        </div>
    );
};

export default JoinPage;


```
</details>


### 📷View

<details close>
<summary>Image</summary>

<br>

![2023-08-10 20 49 24](https://github.com/gamjagogi/hjStore/assets/110292164/0428ebc4-0200-400d-b4f1-30669b2876f8)

![image](https://github.com/gamjagogi/hjStore/assets/110292164/7b64ed34-71e9-425b-ae26-b1a9e2c32359)

![2023-08-10 22 46 47](https://github.com/gamjagogi/hjStore/assets/110292164/411c12b8-7750-44ac-8cfb-3e373a67b031)

![2023-08-10 22 49 41](https://github.com/gamjagogi/hjStore/assets/110292164/764704c5-a345-4777-a55b-be6c9e12f486)

</details>





