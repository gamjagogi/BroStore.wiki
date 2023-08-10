# 📌Join

### ✔️회원가입
- 회원가입 필수 요소, 아이디,비밀번호, 이름(또는 닉네임),생년월일
- 아이디(이메일 형식으로 제한) 작성시, Dom화면에서 이메일 형식으로 제한.
- 패스워드는 Dom화면에서 두번 작성해서 일치하는지 확인.
- 완료 버튼 시, db조회 후, 아이디 중복 획인.
- 계정 생성 시, uuid를 통해, coustomerKey 생성, 차후 주문 시, customerKey 첨부

### 💻 code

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



***
### 📷View

<details close>
<summary>Image</summary>

<br>

![image](https://github.com/gamjagogi/hjStore/assets/110292164/7b64ed34-71e9-425b-ae26-b1a9e2c32359)

</details>

