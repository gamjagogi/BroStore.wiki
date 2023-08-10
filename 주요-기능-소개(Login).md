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


### 💻 code

<details open>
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


<details open>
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

<details open>
<summary></summary>
<br>
```java

```
</details>



<details open>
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






