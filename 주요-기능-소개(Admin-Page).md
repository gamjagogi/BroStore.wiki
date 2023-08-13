# 📌Admin Page

### ✔️관리자 페이지
- 메인 페이지에, slide 배너, Card 배너 광고를 설정한다. 
- 이미지는 aws s3 버켓에 이미지를 저장하고, 해당 이미지의 url만 가져와서 DB에 저장한다.
- 이미지,제목, 설명, url input 컴포넌트를 전부 입력 후, summit버튼 누를 시, 서버에 post요청
- url에는 해당 상품 url을 넣어주어야 한다. 차후, 배너 클릭 시, 해당 상품 url을 통해, 이동한다.

### 💻 code

<details close>
<summary>AdminController.java</summary>

<br>

```java
package com.macro.hjstore.controller;

import com.macro.hjstore.core.auth.session.MyUserDetails;
import com.macro.hjstore.dto.ResponseDTO;
import com.macro.hjstore.dto.admin.AdminDTO;
import com.macro.hjstore.service.AdminService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RequiredArgsConstructor
@RestController
public class AdminController {

    private final AdminService adminService;

    private int counter = 0;

    @PostMapping("/admin/slide/save/{userId}")
    public ResponseEntity<?> createSlide(@PathVariable("userId") Long userId, @RequestBody AdminDTO.SetAd setSlide
            , @AuthenticationPrincipal MyUserDetails myUserDetails) {
        if (myUserDetails.getUser().getId() == userId) {
            try {
                String type = "slide";
                adminService.광고설정하기(setSlide,type);
                return ResponseEntity.ok().build();
            } catch (Exception e) {
                System.out.println(e.getMessage());
                return ResponseEntity.status(HttpStatus.BAD_REQUEST).build();
            }
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @GetMapping("/admin/slide/{userId}")
    public ResponseEntity<?> getSlide(@PathVariable("userId") Long userId, @AuthenticationPrincipal MyUserDetails myUserDetails) {
        if (myUserDetails.getUser().getId() == userId) {
            String type = "slide";
            List<AdminDTO.GetAd> slideList = adminService.광고가져오기(type);
            ResponseDTO<?> responseDTO = new ResponseDTO<>(slideList);
            return ResponseEntity.ok().body(responseDTO);
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @PostMapping("/admin/slide/delete/{userId}")
    public ResponseEntity<?> deleteAd(@PathVariable("userId") Long userId, @RequestBody Long adId, @AuthenticationPrincipal MyUserDetails myUserDetails) {
        if (myUserDetails.getUser().getId() == userId) {
            System.out.println(adId);
            adminService.광고삭제하기(adId);
            return ResponseEntity.ok().build();
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }


    @PostMapping("/admin/card/save/{userId}")
    public ResponseEntity<?> createCard(@PathVariable("userId") Long userId, @RequestBody AdminDTO.SetAd setSlide
            , @AuthenticationPrincipal MyUserDetails myUserDetails) {
        if (myUserDetails.getUser().getId() == userId) {
            try {
                String type = "card";
                adminService.광고설정하기(setSlide,type);
                return ResponseEntity.ok().build();
            } catch (Exception e) {
                System.out.println(e.getMessage());
                return ResponseEntity.status(HttpStatus.BAD_REQUEST).build();
            }
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @GetMapping("/admin/card/{userId}")
    public ResponseEntity<?> getCard(@PathVariable("userId") Long userId, @AuthenticationPrincipal MyUserDetails myUserDetails) {
        if (myUserDetails.getUser().getId() == userId) {
            String type = "card";
            List<AdminDTO.GetAd> cardList = adminService.광고가져오기(type);
            ResponseDTO<?> responseDTO = new ResponseDTO<>(cardList);
            return ResponseEntity.ok().body(responseDTO);
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @PostMapping("/admin/card/delete/{userId}")
    public ResponseEntity<?> deleteCardAd(@PathVariable("userId") Long userId, @RequestBody Long adId, @AuthenticationPrincipal MyUserDetails myUserDetails) {
        if (myUserDetails.getUser().getId() == userId) {
            System.out.println(adId);
            adminService.광고삭제하기(adId);
            return ResponseEntity.ok().build();
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }
}


```

</details>


<details close>
<summary>AdminService.java</summary>

<br>

```java
package com.macro.hjstore.service;

import com.macro.hjstore.core.annotation.MyLog;
import com.macro.hjstore.core.exception.Exception404;
import com.macro.hjstore.dto.admin.AdminDTO;
import com.macro.hjstore.model.admin.Admin;
import com.macro.hjstore.model.admin.AdminRepository;
import com.macro.hjstore.model.admin.Home;
import com.macro.hjstore.model.admin.HomeRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.stream.Collectors;

@Transactional(readOnly = true)
@RequiredArgsConstructor
@Service
public class AdminService {

    private final AdminRepository adminRepository;

    private final HomeRepository homeRepository;

    @MyLog
    @Transactional
    public void 광고설정하기(AdminDTO.SetAd setSlide,String type){
        if(type=="slide"){
            Admin adminPS = new Admin(setSlide,type);
            adminRepository.save(adminPS);
        }else if(type=="card"){
            Admin adminPS = new Admin(setSlide,type);
            adminRepository.save(adminPS);
        }
    }

    @MyLog
    @Transactional
    public List<AdminDTO.GetAd> 슬라이드광고가져오기(String type){
        List<Admin>adminListPS = adminRepository.findByAd(type);
        List<AdminDTO.GetAd>adList = adminListPS.stream().map(admin -> new AdminDTO.GetAd(admin)).collect(Collectors.toList());
        return adList;
    }

    @MyLog
    @Transactional
    public List<AdminDTO.GetAd> 광고가져오기(String type){
        List<Admin>adminListPS = adminRepository.findByAd(type);
        List<AdminDTO.GetAd>adList = adminListPS.stream().map(admin -> new AdminDTO.GetAd(admin)).collect(Collectors.toList());
        return adList;
    }


    @MyLog
    @Transactional
    public void 광고삭제하기(Long userId){
        adminRepository.deleteById(userId);
    }

}


```

</details>


<details close>
<summary>AdminDTO.java</summary>

<br>

```java
package com.macro.hjstore.dto.admin;

import com.macro.hjstore.model.admin.Admin;
import lombok.AllArgsConstructor;
import lombok.Getter;

import java.util.List;

public class AdminDTO {

    @Getter
    @AllArgsConstructor
    public static class SetAd{

        private String image;

        private String url;

        private String title;

        private String description;

    }

    @Getter
    public static class GetAd{

        private Long adId;

        private String img;

        private String to;

        private String title;

        private String description;

        public GetAd(Admin admin){
            this.adId = admin.getId();
            this.img = admin.getImage();
            this.to = admin.getUrl();
            this.title = admin.getTitle();
            this.description = admin.getDescription();
        }
    }
    
}


```

</details>


<details close>
<summary>Admin.java</summary>

<br>

```java
package com.macro.hjstore.model.admin;

import com.macro.hjstore.dto.admin.AdminDTO;
import lombok.AccessLevel;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;

import javax.persistence.*;

@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Getter
@Table(name = "admin_tb")
@Entity
public class Admin {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String image;

    private String url;

    private String title;

    private String description;

    private String type;

    @Builder
    public Admin(Long id, String image, String url, String title, String description, String type) {
        this.id = id;
        this.image = image;
        this.url = url;
        this.title = title;
        this.description = description;
        this.type = type;
    }


    public Admin(AdminDTO.SetAd setSlide,String type){
        this.image = setSlide.getImage();
        this.url = setSlide.getUrl();
        this.title = setSlide.getTitle();
        this.description = setSlide.getDescription();
        this.type = type;
    }

}


```

</details>


<details close>
<summary>AdminRepository.java</summary>

<br>

```java
package com.macro.hjstore.model.admin;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.List;


public interface AdminRepository extends JpaRepository<Admin,Long> {

    @Query("select a from Admin a where a.type = :type")
    List<Admin> findByAd(@Param("type")String type);

}


```

</details>



***


<details close>
<summary>UpdateSlideAd.jsx</summary>

<br>

```js
import React, { lazy, useEffect, useState } from "react";
import { Field, reduxForm } from "redux-form";
import { compose } from "redux";
import AWS from "aws-sdk";
import { v4 as uuidv4 } from "uuid";
import {Button, Card, CardGroup, Container, Form} from "react-bootstrap";

import renderFormFileInput from "../../helpers/renderFormFileInput";
import {
    required,
} from "../../helpers/validation";
import axios from "../Request/RequestConfig";
import {data} from "../../data";
import {useNavigate} from "react-router-dom";

const TestBanner = lazy(() => import('./TestBanner'));

const UpdateSlideAd = () => {
    const [loginError, setLoginError] = useState('');

    const [image, setImage] = useState('');
    const [title, setTitle] = useState('');
    const [description,setDescription] = useState('');
    const [url, setUrl] = useState('');

    const [slides,setSlides] = useState([]);
    const navigate = useNavigate();

    useEffect(() => {
        fetchData();
        return;
    },[])


    const fetchData = async () => {
        const accessToken = localStorage.getItem('accessToken');
        const refreshToken = localStorage.getItem('refreshToken');
        const userId = sessionStorage.getItem('userData2');
        try {
            const response = await axios.get(`/admin/slide/${userId}`, {
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${accessToken}`,
                    'RefreshToken': `Bearer ${refreshToken}`,
                },
            });

            if (response.status == 200) {
                const data = await response.data.data;
                console.log(data);
                setSlides(data);
            } else {
                console.error('게시글을 가져오지 못했습니다.');
            }
        } catch (error) {
            console.error('에러발생..', error);
        }
    }



    const onImageChange = async (obj) => {
        if (obj) {
            const ACCESS_KEY = 'AKIAUM5SAFCTKG4Z2PGC';
            const SECRET_ACCESS_KEY = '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';
            const REGION = "ap-northeast-2";
            const S3_BUCKET = 'image-gamja';
            const uuid = uuidv4();

            const file = obj;

            // AWS ACCESS KEY를 세팅합니다.
            AWS.config.update({
                accessKeyId: ACCESS_KEY,
                secretAccessKey: SECRET_ACCESS_KEY
            });

            // 버킷에 맞는 이름과 리전을 설정합니다.
            const ReactS3Client = new AWS.S3({
                params: {Bucket: S3_BUCKET},
                region: REGION,
            });

            // 파일과 파일이름을 넘겨주면 됩니다.
            const params = {
                ACL: 'public-read',
                Body: file,
                Bucket: S3_BUCKET,
                Key: file.name
            };

            ReactS3Client.putObject(params)
                .on('httpUploadProgress', (evt) => {
                    alert("SUCCESS")
                })
                .send((err, data) => {
                    if (err) {
                        console.error('업로드 오류:', err);
                        alert('error');
                    } else {
                        const {Bucket, Key} = params; // params 객체에서 Bucket과 Key를 추출합니다.
                        const imageUrl = `https://${Bucket}.s3.amazonaws.com/${Key}`; // 이미지의 위치(URL)을 구성합니다.
                        console.log('업로드 완료. 이미지 위치:', imageUrl);
                        setImage(imageUrl);
                        return;
                    }
                });
        } else {
            setImage('');
        }
    };



    const handleSubmit = async () => {
        const requestData = {
            image,title,description,url
        };
        console.log(requestData);
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const userId = sessionStorage.getItem('userData2');
            console.log(accessToken);
            console.log(refreshToken);

            if (accessToken && refreshToken) {
                // 요청 보내기
                const response = await axios.post(`/admin/slide/save/${userId}`, JSON.stringify(requestData), {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    // 응답 성공 시 처리할 작업
                    alert('등록 완료');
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

    const changeTitle = (props) => {
        const title = props.target.value;
        console.log(title);
        setTitle(title);
    }
    const changeDescription = (props) => {
        const desc = props.target.value;
        console.log(desc);
        setDescription(desc);
    }

    const changeUrl = (props) => {
        const url = props.target.value;
        console.log(url);
        setUrl(url);
    }

    const onDeleteAd = async (adId) => {
        console.log('adId : ', adId);
        const accessToken = localStorage.getItem('accessToken');
        const refreshToken = localStorage.getItem('refreshToken');
        const userId = sessionStorage.getItem('userData2');
        try {
            const response = await axios.post(`/admin/slide/delete/${userId}`,adId ,{
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${accessToken}`,
                    'RefreshToken': `Bearer ${refreshToken}`,
                },
            });

            if (response.status == 200) {
                alert('삭제 성공');
                window.location.reload();
            } else {
                console.error('삭제 실패.');
            }
        } catch (error) {
            console.error('에러발생..', error);
        }
    }

    const toSetCardAdPage = () => {
        navigate('/admin/cardAdConfig');
    }


    return (
        <React.Fragment>
            <div className="row" style={{margin:'10px'}}>
            <Button onClick={toSetCardAdPage}>Card Config</Button>
            </div>
            <label style={{fontSize:'50px'}}>Slide</label>
            <TestBanner className="mb-3" id="carouselHomeBanner" data={slides} />
            <div className="row" style={{marginBottom:'30px'}}>
                {slides.map((item,idx) => {
                    return (
                        <Card key={idx} style={{ width: '12rem' }}>
                            <Card.Img variant="top" src={item.img} />
                            <Card.Body>
                                <Card.Title>{item.title}</Card.Title>
                                <Card.Text style={{ maxHeight: '3rem', overflow: 'hidden', textOverflow: 'ellipsis' }}>
                                    {item.description}
                                </Card.Text>
                                <Button variant="primary" onClick={() => onDeleteAd(item.adId)}>Delete</Button>
                            </Card.Body>
                        </Card>
                    )
                })}
            </div>

            <div
                className="p-5 bg-primary bs-cover"
                style={{
                    backgroundImage: "url(../../images/banner/50-Banner.webp)",
                }}
            >
                <div className="container text-center">
                    <span className="display-5 px-3 bg-white rounded shadow">AD Slide Config</span>
                </div>
            </div>
            <br />
            <Container style={{marginTop:'30px',marginBottom:'30px'}}>
                <Form
                    onSubmit={handleSubmit}
                    noValidate
                >
                <CardGroup>
                    <Card>
                        <Card.Img
                            src={image ? image : "../../images/NO_IMG.png"}
                            alt=""
                            className="card-img-top rounded-0 img-fluid bg-secondary"/>
                        <Card.Body>
                            <Field
                                name="formFile"
                                component={renderFormFileInput}
                                onImageChange={onImageChange}
                                validate={[required]}
                                tips="You don't allow uploading a photo more than 5MB"
                            />

                            <Form.Group className="mb-3" controlId="formBasicText">
                                <Form.Label>Product title</Form.Label>
                                <Form.Control type="text" placeholder="Enter title" maxLength={60} onChange={(e) => changeTitle(e)}/>
                            </Form.Group>
                            <Form.Group className="mb-3" controlId="formBasicText">
                                <Form.Label>Product description</Form.Label>
                                <Form.Control type="text" placeholder="Enter description" maxLength={60} onChange={(e) => changeDescription(e)}/>
                            </Form.Group>
                            <Form.Group className="mb-3" controlId="formBasicUrl">
                                <Form.Label>Product url</Form.Label>
                                <Form.Control type="text" placeholder="Enter Product url" maxLength={60} onChange={(e) => changeUrl(e)}/>
                            </Form.Group>
                        </Card.Body>
                        <Card.Footer>
                            <small className="text-muted">Last updated 3 mins ago</small>
                        </Card.Footer>
                    </Card>
                </CardGroup>
                <button
                    type="submit"
                    className="btn btn-primary  d-flex offset-11"
                    style={{marginTop:'10px'}}
                >
                    Submit
                </button>
                </Form>
            </Container>

        </React.Fragment>
    );
};

export default compose(
    reduxForm({
        form: "profile",
    })
)(UpdateSlideAd);


```

</details>


<details close>
<summary>UpdateCardAd.jsx</summary>

<br>

```js
import React, {lazy, useEffect, useState} from "react";
import {Field, reduxForm} from "redux-form";
import {compose} from "redux";
import AWS from "aws-sdk";
import {v4 as uuidv4} from "uuid";
import {Button, Card, CardGroup, Container, Form} from "react-bootstrap";

import renderFormFileInput from "../../helpers/renderFormFileInput";
import {
    required,
} from "../../helpers/validation";
import axios from "../Request/RequestConfig";
import {data} from "../../data";
import {useNavigate} from "react-router-dom";

//const CounterContainer = lazy(() => import('../../components/util/CounterContainer'));

const UpdateCardAd = () => {
    const [loginError, setLoginError] = useState('');

    const [image, setImage] = useState('');
    const [title, setTitle] = useState('');
    const [description, setDescription] = useState('');
    const [url, setUrl] = useState('');

    const [cards, setCards] = useState([]);

    const navigate = useNavigate();


    useEffect(() => {
        fetchData();
        return;
    }, [])


    const fetchData = async () => {
        const accessToken = localStorage.getItem('accessToken');
        const refreshToken = localStorage.getItem('refreshToken');
        const userId = sessionStorage.getItem('userData2');
        try {
            const response = await axios.get(`/admin/card/${userId}`, {
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${accessToken}`,
                    'RefreshToken': `Bearer ${refreshToken}`,
                },
            });

            if (response.status == 200) {
                const data = await response.data.data;
                console.log(data);
                setCards(data);
            } else {
                console.error('게시글을 가져오지 못했습니다.');
            }
        } catch (error) {
            console.error('에러발생..', error);
        }
    }


    const onImageChange = async (obj) => {
        if (obj) {
            const ACCESS_KEY = 'AKIAUM5SAFCTKG4Z2PGC';
            const SECRET_ACCESS_KEY = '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';
            const REGION = "ap-northeast-2";
            const S3_BUCKET = 'image-gamja';
            const uuid = uuidv4();

            const file = obj;

            // AWS ACCESS KEY를 세팅합니다.
            AWS.config.update({
                accessKeyId: ACCESS_KEY,
                secretAccessKey: SECRET_ACCESS_KEY
            });

            // 버킷에 맞는 이름과 리전을 설정합니다.
            const ReactS3Client = new AWS.S3({
                params: {Bucket: S3_BUCKET},
                region: REGION,
            });

            // 파일과 파일이름을 넘겨주면 됩니다.
            const params = {
                ACL: 'public-read',
                Body: file,
                Bucket: S3_BUCKET,
                Key: file.name
            };

            ReactS3Client.putObject(params)
                .on('httpUploadProgress', (evt) => {
                    alert("SUCCESS")
                })
                .send((err, data) => {
                    if (err) {
                        console.error('업로드 오류:', err);
                        alert('error');
                    } else {
                        const {Bucket, Key} = params; // params 객체에서 Bucket과 Key를 추출합니다.
                        const imageUrl = `https://${Bucket}.s3.amazonaws.com/${Key}`; // 이미지의 위치(URL)을 구성합니다.
                        console.log('업로드 완료. 이미지 위치:', imageUrl);
                        setImage(imageUrl);
                        return;
                    }
                });
        } else {
            setImage('');
        }
    };


    const handleSubmit = async () => {
        const requestData = {
            image, title, description, url
        };
        console.log(requestData);
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const userId = sessionStorage.getItem('userData2');
            console.log(accessToken);
            console.log(refreshToken);

            if (accessToken && refreshToken) {
                // 요청 보내기
                const response = await axios.post(`/admin/card/save/${userId}`, JSON.stringify(requestData), {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    // 응답 성공 시 처리할 작업
                    alert('등록 완료');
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

    const changeTitle = (props) => {
        const title = props.target.value;
        console.log(title);
        setTitle(title);
    }
    const changeDescription = (props) => {
        const desc = props.target.value;
        console.log(desc);
        setDescription(desc);
    }

    const changeUrl = (props) => {
        const url = props.target.value;
        console.log(url);
        setUrl(url);
    }

    const onDeleteAd = async (adId) => {
        console.log('adId : ', adId);
        const accessToken = localStorage.getItem('accessToken');
        const refreshToken = localStorage.getItem('refreshToken');
        const userId = sessionStorage.getItem('userData2');
        try {
            const response = await axios.post(`/admin/card/delete/${userId}`, adId, {
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${accessToken}`,
                    'RefreshToken': `Bearer ${refreshToken}`,
                },
            });

            if (response.status == 200) {
                alert('삭제 성공');
                window.location.reload();
            } else {
                console.error('삭제 실패.');
            }
        } catch (error) {
            console.error('에러발생..', error);
        }
    }


    const toSetSlideAdPage = () => {
        navigate('/admin/adConfig');
    }

    return (
        <React.Fragment>
            <div className='row' style={{margin: '10px'}}>
                <Button onClick={toSetSlideAdPage}>Slide Config</Button>
                <label style={{fontSize: '50px'}}>Card</label>
            </div>
            <div className="row" style={{marginBottom: '30px'}}>
                {cards.map((item, idx) => {
                    return (
                        <Card key={idx} style={{width: '12rem'}}>
                            <Card.Img variant="top" src={item.img}/>
                            <Card.Body>
                                <Card.Title>{item.title}</Card.Title>
                                <Card.Text style={{maxHeight: '3rem', overflow: 'hidden', textOverflow: 'ellipsis'}}>
                                    {item.description}
                                </Card.Text>
                                <Button variant="primary" onClick={() => onDeleteAd(item.adId)}>Delete</Button>
                            </Card.Body>
                        </Card>
                    )
                })}
            </div>

            <div
                className="p-5 bg-primary bs-cover"
                style={{
                    backgroundImage: "url(../../images/banner/50-Banner.webp)",
                }}
            >
                <div className="container text-center">
                    <span className="display-5 px-3 bg-white rounded shadow">AD Card Config</span>
                </div>
            </div>
            <br/>
            <Container style={{marginTop: '30px', marginBottom: '30px'}}>
                <Form
                    onSubmit={handleSubmit}
                    noValidate
                >
                    <CardGroup>
                        <Card>
                            <Card.Img
                                src={image ? image : "../../images/NO_IMG.png"}
                                alt=""
                                className="card-img-top rounded-0 img-fluid bg-secondary"/>
                            <Card.Body>
                                <Field
                                    name="formFile"
                                    component={renderFormFileInput}
                                    onImageChange={onImageChange}
                                    validate={[required]}
                                    tips="You don't allow uploading a photo more than 5MB"
                                />

                                <Form.Group className="mb-3" controlId="formBasicText">
                                    <Form.Label>Product title</Form.Label>
                                    <Form.Control type="text" placeholder="Enter title" maxLength={60}
                                                  onChange={(e) => changeTitle(e)}/>
                                </Form.Group>
                                <Form.Group className="mb-3" controlId="formBasicText">
                                    <Form.Label>Product description</Form.Label>
                                    <Form.Control type="text" placeholder="Enter description" maxLength={60}
                                                  onChange={(e) => changeDescription(e)}/>
                                </Form.Group>
                                <Form.Group className="mb-3" controlId="formBasicUrl">
                                    <Form.Label>Product url</Form.Label>
                                    <Form.Control type="text" placeholder="Enter Product url" maxLength={60}
                                                  onChange={(e) => changeUrl(e)}/>
                                </Form.Group>
                            </Card.Body>
                            <Card.Footer>
                                <small className="text-muted">Last updated 3 mins ago</small>
                            </Card.Footer>
                        </Card>
                    </CardGroup>
                    <button
                        type="submit"
                        className="btn btn-primary  d-flex offset-11"
                        style={{marginTop: '10px'}}
                    >
                        Submit
                    </button>
                </Form>
            </Container>

        </React.Fragment>
    );
};

export default compose(
    reduxForm({
        form: "profile",
    })
)(UpdateCardAd);


```

</details>


<details close>
<summary>TestBanner.jsx</summary>

<br>

```js
import React from "react";
import { Link } from "react-router-dom";


const Item = ({ item, index }) => (
  <div className={`carousel-item ${index === 0 ? "active" : ""}`}>
    <Link to={item.to}>
      <img style={{ width: '950px', height: '400px'}} src={item.img} className="img" alt={item.title} />
      {(item.title || item.description) && (
        <div className="carousel-caption d-none d-md-block">
          {item.title && <h5>{item.title}</h5>}
          {item.description && <p>{item.description}</p>}
        </div>
      )}
    </Link>
  </div>
);


const Indicator = ({ item, index }) => (
  <li
    data-bs-target={`#${item}`}
    data-bs-slide-to={index}
    className={`${index === 0 ? "active" : ""}`}
  />
);

const Banner = (props) => {
  return (
    <div
      id={props.id}
      className={`carousel slide ${props.className}`}
      data-bs-ride="carousel"
      style={{ minHeight: 100 }}
    >
      <ol className="carousel-indicators">
        {props.data.map((item, index) => (
          <Indicator item={props.id} index={index} key={index} />
        ))}
      </ol>
      <div className="carousel-inner">
        {props.data.map((item, index) => (
          <Item item={item} index={index} key={index} />
        ))}
      </div>
      <a
        className="carousel-control-prev"
        href={`#${props.id}`}
        role="button"
        data-bs-slide="prev"
      >
        <span className="carousel-control-prev-icon" aria-hidden="true" />
        <span className="sr-only">Previous</span>
      </a>
      <a
        className="carousel-control-next"
        href={`#${props.id}`}
        role="button"
        data-bs-slide="next"
      >
        <span className="carousel-control-next-icon" aria-hidden="true" />
        <span className="sr-only">Next</span>
      </a>
    </div>
  );
};

export default Banner;


```

</details>


<details close>
<summary>AdminCardProductList.jsx</summary>

<br>

```js
import React, {useState} from "react";
import { Link } from "react-router-dom";
import { ReactComponent as IconStarFill } from "bootstrap-icons/icons/star-fill.svg";
import { ReactComponent as IconTruckFill } from "bootstrap-icons/icons/truck.svg";
import {Button} from "react-bootstrap";

const AdminCardProductList = (props) => {
  const product = props.data;
  const MAX_DESCRIPTION_LENGTH = 100; // 표시될 최대 글자 수를 설정합니다.
  const [showFullDescription, setShowFullDescription] = useState(false);


  // 더보기.. 토글
  const toggleShowFullDescription = () => {
    setShowFullDescription((prev) => !prev);
  };

  // 설명(description) 텍스트를 최대 길이로 자릅니다.
  const truncatedDescription = product.description.substring(0, MAX_DESCRIPTION_LENGTH);

  const parser = new DOMParser();
  const doc = parser.parseFromString(truncatedDescription, "text/html");
  console.log(doc);
  const plainText = doc.body.textContent;
  console.log(plainText);


  const onAddSlide = () => {

  }

  const onAddCard = () => {

  }

  return (
    <div className="card">
      <div className="row g-0">
        <div className="col-md-3 text-center">
          <img src={product.thumbnail} className="img-fluid" alt="..." />
        </div>
        <div className="col-md-6">
          <div className="card-body">
            <h6 className="card-subtitle me-2 d-inline">
              <Link to={product.link + product.id} className="text-decoration-none">
                {product.name}
              </Link>
            </h6>
            {product.isNew && (
              <span className="badge bg-success me-2">New</span>
            )}
            {product.isHot && <span className="badge bg-danger me-2">Hot</span>}

            <div>
              {product.star > 0 &&
                Array.from({ length: 5 }, (_, key) => {
                  if (key <= product.star -1)
                    return (
                      <IconStarFill className="text-warning me-1" key={key} />
                    );
                  else
                    return (
                      <IconStarFill className="text-secondary me-1" key={key} />
                    );
                })}
            </div>
            {product.description &&
              product.description.includes("|") === false && (
                <p className="small mt-2">{plainText}</p>
              )}
            {product.description && product.description.includes("|") && (
              <ul className="mt-2">
                {product.description.split("|").map((desc, idx) => (
                  <li key={idx}>{desc}</li>
                ))}
              </ul>
            )}
          </div>
        </div>
        <div className="col-md-3">
          <div className="card-body">
          <div className="mb-2">
            <span className="fw-bold h5">${product.price} 원</span>
            {product.originPrice > 0 && (
              <del className="small text-muted ms-2">
                ${product.originPrice}원
              </del>
            )}
            {(product.discountPercent > 0 || product.discountPrice > 0) && (
              <span className={`rounded p-1 bg-warning ms-2 small`}>
                -{product.discountPrice+'원'+' '}-
                {product.discountPercent > 0
                  ? product.discountPercent + "%"
                  : "$" + product.discountPrice}
              </span>
            )}
          </div>
          {product.freeShipping && (
            <p className="text-success small mb-2">
              <IconTruckFill /> Free shipping
            </p>
          )}

            <div className="btn-group d-flex" role="group" style={{width : '100%'}}>
              <button
                  type="button"
                  className="btn btn-sm btn-outline-secondary"
                  title="Add to slide AD"
                  onClick={onAddSlide}
              >
                <span>Slide</span>
              </button>
              <button
                  type="button"
                  className="btn btn-sm btn-outline-secondary"
                  title="Add to Card AD"
                  onClick={onAddCard}
              >
                <span style={{color:'red'}}>Time</span>
              </button>
            </div>

            <div className="mb-2">
              <span className="fw-bold h9">Category : {product.category}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};

export default React.memo(AdminCardProductList);


```

</details>



***
### 📷View

<details close>
<summary>Image</summary>

<br>

![2023-08-13 17 36 20](https://github.com/gamjagogi/hjStore/assets/110292164/6261b3f7-ac51-4d93-b34d-c11e4d8b6a28)

![2023-08-13 17 36 32](https://github.com/gamjagogi/hjStore/assets/110292164/f2d52c28-59a5-4a30-9a9d-624ac6ff0086)

![2023-08-13 17 37 25](https://github.com/gamjagogi/hjStore/assets/110292164/d01a2e77-392f-4f99-9075-131985807bed)


![2023-08-13 17 38 02](https://github.com/gamjagogi/hjStore/assets/110292164/cff9c50f-1d2d-49a5-bce7-1f4395f5f7ce)


![2023-08-13 17 38 09](https://github.com/gamjagogi/hjStore/assets/110292164/8519e766-354f-4957-9364-9647c89f4ace)

![2023-08-13 17 40 10](https://github.com/gamjagogi/hjStore/assets/110292164/9de2a366-6fc3-44a8-8ea6-e1d4f48ddfb6)

</details>