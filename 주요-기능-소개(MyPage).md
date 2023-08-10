# 📌MyPage

### ✔️마이 페이지
- 이름(닉네임), 생년월일, 전화번호, 주소 수정
- CRUD 요청시, 시큐리티 인증 절차 거침 

### 💻 code

<details close>
<summary>UserContoller.java</summary>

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
<summary>MyPage.js</summary>

<br>

```js
import React, {useState, useEffect} from 'react';
import {Form, Button, Alert, Container, Card, InputGroup} from 'react-bootstrap';
import {useNavigate} from 'react-router-dom';
import axios from '../Request/RequestConfig.js';
import PopupDom from "../order/PopupDom";
import PopupPostCode from "../order/PopupPostCode";

const MyPage = () => {
    const navigate = useNavigate();
    const [email, setEmail] = useState('');
    const [username, setUsername] = useState('');
    const [birth, setBirth] = useState('');
    const [address, setAddress] = useState('');
    const [detailAddress, setDetailAddress] = useState('');
    const [loginError, setLoginError] = useState('');
    const [tel, setTel] = useState('');
    const [filterTel,setFilterTel] = useState('');

    const [editName, setEditName] = useState(false);
    const [editBirth, setEditBirth] = useState(false);

    const [editAddress,setEditAddress] = useState(false);
    const [isPopupOpen, setIsPopupOpen] = useState(false);

    const [editTel, setEditTel] = useState(false);

    const id = sessionStorage.getItem('userData2');

    useEffect(() => {
        getMyProfile();
        return;
    }, []);


    const getMyProfile = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');

            if (accessToken && refreshToken) {
                const response = await axios.get(`/auth/user/${id}`, {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });
                if (response.status === 200) {
                    const data = response.data.data;
                    console.log(data);
                    setEmail(data.email);
                    setBirth(data.birth);
                    setUsername(data.username);
                    setTel(data.tel);
                    setAddress(data.address);
                    setDetailAddress(data.detailAddress);
                } else {
                    const errorMessages = await response.data;
                    console.log(errorMessages.errors);
                    const errors = errorMessages.errors;
                    for (const error of errors) {
                        console.log(error.defaultMessage);
                        alert(error.defaultMessage);
                    }
                }
            } else {
                setLoginError('인증 권한을 가진 유저만 접근 가능합니다.');
            }
        } catch (error) {
            console.error(error);
        }
    }


    const handleEditName = async () => {
        if (editName == true) {
            console.log('저장 눌릴때 실행되는 로직.');
            try {
                const accessToken = localStorage.getItem('accessToken');
                const refreshToken = localStorage.getItem('refreshToken');

                const requestData = {'username': username};

                if (accessToken && refreshToken) {
                    const response = await axios.post(`/auth/user/update/name/${id}`, JSON.stringify(requestData), {
                        headers: {
                            'Content-Type': 'application/json',
                            'Authorization': `Bearer ${accessToken}`,
                            'RefreshToken': `Bearer ${refreshToken}`,
                        },
                    });

                    if (response.status == 200) {
                        alert('변경 완료');
                        window.location.reload();
                    } else {
                        // 응답 실패 시 처리할 작업
                        const errorMessages = await response.data;
                        console.log(errorMessages.errors);
                        const errors = errorMessages.errors;
                        for (const error of errors) {
                            console.log(error.defaultMessage);
                            alert(error.defaultMessage);
                        }
                    }
                } else {
                    setLoginError('인증 권한을 가진 유저만 접근 가능합니다.'); // 로그인되지 않은 경우 처리
                }
            } catch (error) {
                console.error('인증되지 않은 사용자가 접근하려 합니다..', error);
                setLoginError('인증된 유저만 접근 가능합니다.');
            }
        }
        setEditName(!editName); // 수정 모드 상태를 토글합니다.
    };

    const handleEditBirth = async () => {
        if (editBirth == true) {
            console.log('저장 눌릴때 실행되는 로직.');
            try {
                const accessToken = localStorage.getItem('accessToken');
                const refreshToken = localStorage.getItem('refreshToken');

                const requestData = {'birth': birth};

                if (accessToken && refreshToken) {
                    const response = await axios.post(`/auth/user/update/birth/${id}`, JSON.stringify(requestData), {
                        headers: {
                            'Content-Type': 'application/json',
                            'Authorization': `Bearer ${accessToken}`,
                            'RefreshToken': `Bearer ${refreshToken}`,
                        },
                    });

                    if (response.status == 200) {
                        alert('변경 완료');
                        window.location.reload();
                    } else {
                        // 응답 실패 시 처리할 작업
                        const errorMessages = await response.data;
                        console.log(errorMessages.errors);
                        const errors = errorMessages.errors;
                        for (const error of errors) {
                            console.log(error.defaultMessage);
                            alert(error.defaultMessage);
                        }
                    }
                } else {
                    setLoginError('인증 권한을 가진 유저만 접근 가능합니다.'); // 로그인되지 않은 경우 처리
                }
            } catch (error) {
                console.error('인증되지 않은 사용자가 접근하려 합니다..', error);
                setLoginError('인증된 유저만 접근 가능합니다.');
            }
        }
        setEditBirth(!editBirth); // 수정 모드 상태를 토글합니다.
    };


    const handleEditAddress = async () => {
        if (editAddress == true) {
            console.log('저장 눌릴때 실행되는 로직.');
            try {
                const accessToken = localStorage.getItem('accessToken');
                const refreshToken = localStorage.getItem('refreshToken');

                const requestData = {'address': address,'detailAddress': detailAddress};

                if (accessToken && refreshToken) {
                    const response = await axios.post(`/auth/user/update/address/${id}`, JSON.stringify(requestData), {
                        headers: {
                            'Content-Type': 'application/json',
                            'Authorization': `Bearer ${accessToken}`,
                            'RefreshToken': `Bearer ${refreshToken}`,
                        },
                    });

                    if (response.status == 200) {
                        alert('변경 완료');
                        window.location.reload();
                    } else {
                        // 응답 실패 시 처리할 작업
                        const errorMessages = await response.data;
                        console.log(errorMessages.errors);
                        const errors = errorMessages.errors;
                        for (const error of errors) {
                            console.log(error.defaultMessage);
                            alert(error.defaultMessage);
                        }
                    }
                } else {
                    setLoginError('인증 권한을 가진 유저만 접근 가능합니다.'); // 로그인되지 않은 경우 처리
                }
            } catch (error) {
                console.error('인증되지 않은 사용자가 접근하려 합니다..', error);
                setLoginError('인증된 유저만 접근 가능합니다.');
            }
        }
        setEditAddress(!editAddress); // 수정 모드 상태를 토글합니다.
    };


    const handleEditTel = async () => {
        if (editTel == true) {
            console.log('저장 눌릴때 실행되는 로직.');
            try {
                const accessToken = localStorage.getItem('accessToken');
                const refreshToken = localStorage.getItem('refreshToken');

                const requestData = {'tel': filterTel};

                if (accessToken && refreshToken) {
                    const response = await axios.post(`/auth/user/update/tel/${id}`, JSON.stringify(requestData), {
                        headers: {
                            'Content-Type': 'application/json',
                            'Authorization': `Bearer ${accessToken}`,
                            'RefreshToken': `Bearer ${refreshToken}`,
                        },
                    });

                    if (response.status == 200) {
                        alert('변경 완료');
                        window.location.reload();
                    } else {
                        // 응답 실패 시 처리할 작업
                        const errorMessages = await response.data;
                        console.log(errorMessages.errors);
                        const errors = errorMessages.errors;
                        for (const error of errors) {
                            console.log(error.defaultMessage);
                            alert(error.defaultMessage);
                        }
                    }
                } else {
                    setLoginError('인증 권한을 가진 유저만 접근 가능합니다.'); // 로그인되지 않은 경우 처리
                }
            } catch (error) {
                console.error('인증되지 않은 사용자가 접근하려 합니다..', error);
                setLoginError('인증된 유저만 접근 가능합니다.');
            }
        }
        setEditTel(!editTel); // 수정 모드 상태를 토글합니다.
    };


    const handleDetailAddressChange = (event) => {
        setDetailAddress(event.target.value);
    };
    // 팝업창 열기
    const openPostCode = () => {
        setIsPopupOpen(true);
    };

    // 팝업창 닫기
    const closePostCode = () => {
        setIsPopupOpen(false);
    };


    const onChangeTel = (event) => {
        const value = event.target.value;
        // 정규표현식을 사용하여 숫자인지 확인
        const regex = /^[0-9]*$/;

        if (regex.test(value) && value.length<=20) {
            setFilterTel(value);
        }
    }

    return (
        <div style={{
            minHeight: '50vh',
            marginTop: '50px',
            marginRight: '90px',
            marginLeft: '90px',
            marginBottom: '50px'
        }}>
            <Container fluid>
                <Card border="primary">
                    <h1>내 정보</h1>
                    <span style={{fontSize:'80%', color:'red'}}>정보변경시, 한개씩 변경 부탁드립니다.</span>
                    <Form controlId="forBasicEmail" className="col-6 align-self-center" style={{marginBottom: '30px',marginTop:'10px'}}>
                        <Form.Label>Email 주소</Form.Label>
                        <Form.Control
                            type="email"
                            defaultValue={email}
                            disabled
                        />
                    </Form>
                    <Form controlId="formBasicPassword" className="col-6 align-self-center"
                          style={{marginBottom: '30px'}}>
                        <Form.Label>비밀번호</Form.Label>
                        <Form.Control
                            type="password"
                            placeholder="**********"
                            disabled
                        />
                    </Form>

                    <Form controlId="formBasicName" className="col-6 align-self-center" style={{marginBottom: '30px'}}>
                        <Form.Label>이름 (닉네임)</Form.Label>
                        {editName ? ( // 수정 모드이면 input 태그를 렌더링합니다.
                            <Form.Control
                                type="text"
                                placeholder="이름"
                                value={username}
                                onChange={(e) => setUsername(e.target.value)}
                            />
                        ) : ( // 수정 모드가 아니면 일반 텍스트 형태로 렌더링합니다.
                            <Form.Control placeholder={username} plaintext readOnly defaultValue={username}
                                          style={{border: '1px solid #ced4da'}}/>
                        )}
                        <Button variant="primary" onClick={handleEditName} style={{ backgroundColor: editName ? 'red' : 'primary' }}>
                            {editName ? '저장' : '수정'} {/* 수정 모드에 따라 버튼의 레이블을 변경합니다. */}
                        </Button>
                    </Form>


                    <Form controlId="formBasicBirth" className="col-6 align-self-center" style={{marginBottom: '30px'}}>
                        <Form.Label>생년월일</Form.Label>
                        {editBirth ? ( // 수정 모드이면 input 태그를 렌더링합니다.
                            <Form.Control
                                type="date"
                                placeholder="생년월일"
                                defaultValue={birth}
                                onChange={(e) => setBirth(e.target.value)}
                            />
                        ) : ( // 수정 모드가 아니면 일반 텍스트 형태로 렌더링합니다.
                            <Form.Control placeholder={birth} plaintext readOnly defaultValue={birth}
                                          style={{border: '1px solid #ced4da'}}/>
                        )}
                        <Button variant="primary" onClick={handleEditBirth} style={{ backgroundColor: editBirth ? 'red' : 'primary' }}>
                            {editBirth ? '저장' : '수정'} {/* 수정 모드에 따라 버튼의 레이블을 변경합니다. */}
                        </Button>
                    </Form>



                    <Form controlId="formBasicAddress" className="col-6 align-self-center" style={{marginBottom:'30px'}}>
                        <Form.Label>주소</Form.Label>
                        {editAddress ? ( // 수정 모드이면 input 태그를 렌더링합니다.
                            <Form>
                                <div id='popupDom' className='container mb'>
                                    {isPopupOpen && (
                                        <PopupDom>
                                            <PopupPostCode onClose={closePostCode} setAddress={setAddress}/>
                                        </PopupDom>
                                    )}
                                </div>

                                <InputGroup className="mb-3">
                                    <Button variant="outline-secondary" id="button-addon1" onClick={openPostCode}>
                                        우편번호 검색
                                    </Button>
                                    <Form.Control
                                        aria-label="Example text with button addon"
                                        aria-describedby="basic-addon1"
                                        onChange={(e) => setAddress(e.target.value)}
                                        value={address}
                                    />
                                </InputGroup>


                                <InputGroup className="mb-3">
                                    <Button variant="outline-secondary" id="button-addon1" disabled
                                            style={{fontWeight: 'bold', color: "black"}}>
                                        상세 주소
                                    </Button>
                                    <Form.Control
                                        placeholder="상세 주소를 입력해주세요."
                                        aria-label="Recipient's username"
                                        aria-describedby="basic-addon2"
                                        onChange={handleDetailAddressChange}
                                        defaultValue={detailAddress}
                                    />
                                </InputGroup>
                            </Form>
                        ) : ( // 수정 모드가 아니면 일반 텍스트 형태로 렌더링합니다.
                            <Form>
                            <Form.Control placeholder={address} plaintext readOnly defaultValue={address} style={{ border: '1px solid #ced4da' }}  />
                            <Form.Control placeholder={detailAddress} plaintext readOnly defaultValue={detailAddress} style={{ border: '1px solid #ced4da' }}  />
                            </Form>
                        )}

                        <Button variant="primary" onClick={handleEditAddress} style={{ backgroundColor: editAddress ? 'red' : 'primary' }}>
                            {editAddress ? '저장' : '수정'} {/* 수정 모드에 따라 버튼의 레이블을 변경합니다. */}
                        </Button>
                    </Form>


                    <Form controlId="formBasicTel" className="col-6 align-self-center" style={{marginBottom:'30px'}}>
                        <Form.Label>전화번호</Form.Label>
                        {editTel ? ( // 수정 모드이면 input 태그를 렌더링합니다.
                            <Form.Control
                                type="tel"
                                placeholder="010xxxxxxxx"
                                defaultValue={tel}
                                value={filterTel}
                                onChange={(e) => onChangeTel(e)}
                            />
                        ) : ( // 수정 모드가 아니면 일반 텍스트 형태로 렌더링합니다.
                            <Form.Control placeholder={tel} plaintext readOnly defaultValue={tel} style={{ border: '1px solid #ced4da' }}  />
                        )}
                        <Button variant="primary" onClick={handleEditTel} style={{ backgroundColor: editTel ? 'red' : 'primary' }}>
                            {editTel ? '저장' : '수정'} {/* 수정 모드에 따라 버튼의 레이블을 변경합니다. */}
                        </Button>
                    </Form>
                </Card>
            </Container>
        </div>
    );
};

export default MyPage;


```
</details>

***
### 📷View
<details close>
<summary>Image</summary>

<br>

![2023-08-10 22 45 27](https://github.com/gamjagogi/hjStore/assets/110292164/2b52f190-3d3e-43d4-9176-a3fd44c5bcbd)

</details>


