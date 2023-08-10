# 📌Posting

### ✔️판매글 등록
- 판매글 작성은 manager권한을 가진 유저만 작성 가능 (프론트단에서, 유저 권한 확인, 서버 단에 요청시, 시큐리티 설정을 통해, manager권한 유저만 요청이 가능하게 설정)
- quill 에디터를 통해, 사진 및 텍스트를 편집하며, 글 작성
- highlight 주요 제품 특징 입력 폼 추가
- 썸네일 등록, 해당 썸네일은 s3서버에 저장
- #### ✔️소프트웨어 판매글 작성에 경우, dropbox관련 컴포넌트 추가.

### 💻 code

<details close>
<summary>SoftwareShopContoller.java</summary>

<br>

```java
package com.macro.hjstore.controller;

import com.macro.hjstore.core.auth.session.MyUserDetails;
import com.macro.hjstore.core.exception.Exception400;
import com.macro.hjstore.dto.ResponseDTO;
import com.macro.hjstore.dto.board.BoardResponse;
import com.macro.hjstore.dto.shop.DeliveryRequestDTO;
import com.macro.hjstore.dto.shop.DeliveryResponseDTO;
import com.macro.hjstore.dto.shop.SoftwareRequestDTO;
import com.macro.hjstore.dto.shop.SoftwareResponseDTO;
import com.macro.hjstore.model.board.Board;
import com.macro.hjstore.model.deliveryProduct.Delivery;
import com.macro.hjstore.model.softwareProduct.Software;
import com.macro.hjstore.model.user.User;
import com.macro.hjstore.service.SoftwareService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.validation.Errors;
import org.springframework.validation.ObjectError;
import org.springframework.web.bind.annotation.*;

import javax.validation.Valid;
import java.util.ArrayList;
import java.util.List;

@RequiredArgsConstructor
@RestController
public class SoftwareShopController {

    private final SoftwareService softwareService;

    @GetMapping("/auth/software")
    public ResponseEntity<?> listAll(){
        List<SoftwareResponseDTO>boardList = softwareService.게시글목록보기();
        System.out.println(boardList);
        ResponseDTO<?> responseDTO = new ResponseDTO<>(boardList);
        return ResponseEntity.ok().body(responseDTO);
    }


    @GetMapping("/auth/software/crawling")
    public ResponseEntity< ? > crawlingList() {
        String category = "Web Crawling";
        List<SoftwareResponseDTO>crawlingList = softwareService.category목록보기(category);
        System.out.println(crawlingList);
        ResponseDTO<?> responseDTO = new ResponseDTO<>(crawlingList);
        return ResponseEntity.ok().body(responseDTO);
    }

    @GetMapping("/auth/software/macro")
    public ResponseEntity< ? > macroList() {
        String category = "Macro";
        List<SoftwareResponseDTO>crawlingList = softwareService.category목록보기(category);
        System.out.println(crawlingList);
        ResponseDTO<?> responseDTO = new ResponseDTO<>(crawlingList);
        return ResponseEntity.ok().body(responseDTO);
    }

    @GetMapping("/auth/software/monitoring")
    public ResponseEntity< ? > monitoringList() {
        String category = "Monitoring";
        List<SoftwareResponseDTO>crawlingList = softwareService.category목록보기(category);
        System.out.println(crawlingList);
        ResponseDTO<?> responseDTO = new ResponseDTO<>(crawlingList);
        return ResponseEntity.ok().body(responseDTO);
    }



    @GetMapping("/auth/software/{id}")
    public ResponseEntity<?> detail(@PathVariable("id") Long id){
        SoftwareResponseDTO.Detail detailDTO = softwareService.게시글상세보기(id);
        ResponseDTO responseDTO = new ResponseDTO(detailDTO);
        return ResponseEntity.ok().body(responseDTO);
    }

    @PostMapping("/manager/software/save/{id}")
    public ResponseEntity<?> save(@PathVariable("id")Long id,@RequestBody @Valid SoftwareRequestDTO.Save saveDTO, Errors errors){

        System.out.println("진입");
        if (errors.hasErrors()) {
            // 오류 처리 로직 작성
            List<String> errorMessages = new ArrayList<>();

            for (ObjectError error : errors.getAllErrors()) {
                System.out.println("오류 메시지: " + error.getDefaultMessage());
                // 오류 처리 로직 추가...
                String errorMessage = error.getDefaultMessage();
                errorMessages.add(errorMessage);
            }
            // 적절한 오류 응답 반환
            return ResponseEntity.badRequest().body(errorMessages); // 예시로 "오류 발생"이라는 메시지를 반환하였습니다.
        }


        softwareService.게시글저장하기(id,saveDTO);

        ResponseDTO<?>responseDTO = new ResponseDTO<>();
        return ResponseEntity.ok().body(responseDTO);
    }


    @PostMapping("/manager/software/update/{id}")
    public ResponseEntity<?> update(@PathVariable("id")Long id, @RequestBody @Valid SoftwareRequestDTO.Update updateDTO, Errors errors){

        System.out.println("진입");
        if (errors.hasErrors()) {
            // 오류 처리 로직 작성
            List<String> errorMessages = new ArrayList<>();

            for (ObjectError error : errors.getAllErrors()) {
                System.out.println("오류 메시지: " + error.getDefaultMessage());
                // 오류 처리 로직 추가...
                String errorMessage = error.getDefaultMessage();
                errorMessages.add(errorMessage);
            }
            // 적절한 오류 응답 반환
            return ResponseEntity.badRequest().body(errorMessages); // 예시로 "오류 발생"이라는 메시지를 반환하였습니다.
        }

        // 요청 유저와 글 작성자가 일치하는지 확인
        Software softwarePS = softwareService.상품찾기(updateDTO.getSoftwareId());

        if(!softwarePS.getUserId().equals(id)){
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }

        Software softwareUd = updateDTO.toEntity(softwarePS);

        softwareService.게시글수정하기(softwareUd);

        ResponseDTO<?>responseDTO = new ResponseDTO<>();
        return ResponseEntity.ok().body(responseDTO);
    }


    @PostMapping("/auth/software/delete/{id}/{userId}")
    public ResponseEntity<?> delete(@PathVariable("id") Long id,@PathVariable("userId")Long userId,@AuthenticationPrincipal MyUserDetails userDetails){
        System.out.println(userId);
        System.out.println(userDetails.getUser().getId());

        if (userDetails.getUser().getId() == userId) {
            try {
                System.out.println("삭제 전!");
                softwareService.글삭제하기(id);
                System.out.println("삭제완료!!");
                return ResponseEntity.ok().build();
            }catch (Exception e){
                System.out.println(e.getMessage());
                return ResponseEntity.status(HttpStatus.BAD_REQUEST).build();
            }
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }






    @GetMapping("/manager/softwareProducts/{id}")
    public ResponseEntity<?> saleProduct(@PathVariable("id") Long id
            ,@AuthenticationPrincipal MyUserDetails userDetails){
        if (userDetails.getUser().getId() == id) {

            List<SoftwareResponseDTO>sellingList = softwareService.판매상품가져오기(id);

            ResponseDTO<?> responseDTO = new ResponseDTO<>(sellingList);
            return ResponseEntity.ok().body(responseDTO);
        } else {
            System.out.println("실패!!");
            return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
        }
    }
}


```

</details>


<details close>
<summary>DeliveryShopController.java</summary>

<br>

```java
package com.macro.hjstore.controller;

import com.macro.hjstore.core.auth.session.MyUserDetails;
import com.macro.hjstore.dto.ResponseDTO;
import com.macro.hjstore.dto.shop.DeliveryRequestDTO;
import com.macro.hjstore.dto.shop.DeliveryResponseDTO;
import com.macro.hjstore.model.deliveryProduct.Delivery;
import com.macro.hjstore.model.user.User;
import com.macro.hjstore.service.DeliveryService;
import com.macro.hjstore.service.UserService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.validation.Errors;
import org.springframework.validation.ObjectError;
import org.springframework.web.bind.annotation.*;

import javax.validation.Valid;
import java.util.ArrayList;
import java.util.List;

@RequiredArgsConstructor
@RestController
public class DeliveryShopController {

    private final DeliveryService deliveryService;

    private final UserService userService;

    @GetMapping("/delivery")
    public ResponseEntity<?> listAll(){
        List<DeliveryResponseDTO>boardList = deliveryService.게시글목록보기();
        System.out.println(boardList);
        ResponseDTO<?> responseDTO = new ResponseDTO<>(boardList);
        return ResponseEntity.ok().body(responseDTO);
    }


    @GetMapping("/delivery/electronics")
    public ResponseEntity< ? > crawlingList() {
        String category = "Electronics";
        List<DeliveryResponseDTO>crawlingList = deliveryService.category목록보기(category);
        System.out.println(crawlingList);
        ResponseDTO<?> responseDTO = new ResponseDTO<>(crawlingList);
        return ResponseEntity.ok().body(responseDTO);
    }

    @GetMapping("/delivery/clothes")
    public ResponseEntity< ? > macroList() {
        String category = "Clothes";
        List<DeliveryResponseDTO>crawlingList = deliveryService.category목록보기(category);
        System.out.println(crawlingList);
        ResponseDTO<?> responseDTO = new ResponseDTO<>(crawlingList);
        return ResponseEntity.ok().body(responseDTO);
    }

    @GetMapping("/delivery/toy")
    public ResponseEntity< ? > monitoringList() {
        String category = "Toy";
        List<DeliveryResponseDTO>crawlingList = deliveryService.category목록보기(category);
        System.out.println(crawlingList);
        ResponseDTO<?> responseDTO = new ResponseDTO<>(crawlingList);
        return ResponseEntity.ok().body(responseDTO);
    }



    @GetMapping("/delivery/{id}")
    public ResponseEntity<?> detail(@PathVariable("id") Long id){
        DeliveryResponseDTO.Detail detailDTO = deliveryService.게시글상세보기(id);
        ResponseDTO responseDTO = new ResponseDTO(detailDTO);
        return ResponseEntity.ok().body(responseDTO);
    }

    @PostMapping("/manager/delivery/save/{id}")
    public ResponseEntity<?> save(@PathVariable("id")Long id,@RequestBody @Valid DeliveryRequestDTO.Save saveDTO, Errors errors){

        System.out.println("진입");
        if (errors.hasErrors()) {
            // 오류 처리 로직 작성
            List<String> errorMessages = new ArrayList<>();

            for (ObjectError error : errors.getAllErrors()) {
                System.out.println("오류 메시지: " + error.getDefaultMessage());
                // 오류 처리 로직 추가...
                String errorMessage = error.getDefaultMessage();
                errorMessages.add(errorMessage);
            }
            // 적절한 오류 응답 반환
            return ResponseEntity.badRequest().body(errorMessages); // 예시로 "오류 발생"이라는 메시지를 반환하였습니다.
        }

        System.out.println("저장하기직전");
        deliveryService.게시글저장하기(id,saveDTO);

        ResponseDTO<?>responseDTO = new ResponseDTO<>();
        return ResponseEntity.ok().body(responseDTO);
    }


    @PostMapping("/manager/delivery/update/{id}")
    public ResponseEntity<?> update(@PathVariable("id")Long id,@RequestBody @Valid DeliveryRequestDTO.Update updateDTO, Errors errors){

        System.out.println("진입");
        if (errors.hasErrors()) {
            // 오류 처리 로직 작성
            List<String> errorMessages = new ArrayList<>();

            for (ObjectError error : errors.getAllErrors()) {
                System.out.println("오류 메시지: " + error.getDefaultMessage());
                // 오류 처리 로직 추가...
                String errorMessage = error.getDefaultMessage();
                errorMessages.add(errorMessage);
            }
            // 적절한 오류 응답 반환
            return ResponseEntity.badRequest().body(errorMessages); // 예시로 "오류 발생"이라는 메시지를 반환하였습니다.
        }

        Delivery deliveryPS = deliveryService.상품찾기(updateDTO.getProductId());

        // 현재 유저와, 게시물 작성자 유저가 일치하는지 확인.
        User userPS = userService.회원찾기(id);
        if(deliveryPS.getUserId()!=userPS.getId()){
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }

        deliveryService.게시글수정하기(id,deliveryPS,updateDTO);
        System.out.println("수정완료!!");

        ResponseDTO<?>responseDTO = new ResponseDTO<>();
        return ResponseEntity.ok().body(responseDTO);
    }


    @PostMapping("/auth/delivery/delete/{id}/{userId}")
    public ResponseEntity<?> delete(@PathVariable("id") Long id,@PathVariable("userId")Long userId,@AuthenticationPrincipal MyUserDetails userDetails){

        if (userDetails.getUser().getId() == userId) {
            try {
                System.out.println("삭제 전!");
                deliveryService.글삭제하기(id);
                System.out.println("삭제완료!!");
                return ResponseEntity.ok().build();
            }catch (Exception e){
                System.out.println(e.getMessage());
                return ResponseEntity.status(HttpStatus.BAD_REQUEST).build();
            }
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }




    // 판매중인 목록 불러오기.
    @GetMapping("/manager/products/{id}")
    public ResponseEntity<?> saleProduct(@PathVariable("id") Long id
            ,@AuthenticationPrincipal MyUserDetails userDetails){
        if (userDetails.getUser().getId() == id) {

            List<DeliveryResponseDTO>sellingList = deliveryService.판매상품가져오기(id);

            ResponseDTO<?> responseDTO = new ResponseDTO<>(sellingList);
            return ResponseEntity.ok().body(responseDTO);
        } else {
            System.out.println("실패!!");
            return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
        }
    }

}


```

</details>



***



<details close>
<summary>SoftwarePosting.jsx</summary>

<br>

```js
import React, {useState, useEffect, lazy} from "react";
import FrontContent from "../../components/posting/FrontContent";
import ContentForm from "../../components/posting/ContentForm";
import {v4 as uuidv4} from "uuid";
import AWS from "aws-sdk";
import axios from "../Request/RequestConfig";
import SoftwareDescription from "../../components/posting/SoftwareDescription";
import {useNavigate} from "react-router-dom";
import SoftwareSoldByAndCategoryConfig from "../../components/posting/SoftwareSoldByAndCategoryConfig";
import {Button} from "react-bootstrap";

const SettingForm = lazy(() => import("../../components/account/SettingForm"));
const PriceConfig = lazy(() => import("../../components/posting/PriceConfig"));

const Posting = () => {

    const name = sessionStorage.getItem('userData');

    // manager또는 admin인지 확인 후 아니면 뒤로 가게 만듬
    useEffect(() => {
        const userRole = sessionStorage.getItem('userRole');
        console.log(userRole);
        if (userRole == null) {
            alert('판매자 기능입니다.');
            return navigate('/software');
        }
        if (!(userRole.match("ROLE_ADMIN") || userRole.match("ROLE_MANAGER"))) {
            alert('판매자 기능입니다.');
            return navigate('/software');
        }

        return;
    }, [])

    const [state, setState] = useState({
        imagePreview: "",
        isDeleting: false,
        title: "",
        highlights: "",
        description: "",
        loginError: "",
        deliveryFree: false,
        isNew: false,
        isHot: false,
        star: 5,
        price: "",
        originPrice: "",
        discountPrice: "",
        discountPercent: "",
        soldBy: name,
        category: "All",
        uploadFile: ""
    });

    const navigate = useNavigate();

    const saveProduct = () => {
        const {
            title,
            highlights,
            description,
            imagePreview,
            deliveryFree,
            isNew,
            isHot,
            star,
            price,
            originPrice,
            discountPrice,
            discountPercent,
            soldBy,
            category,
            uploadFile
        } = state;

        console.log(title);
        console.log(highlights);
        console.log(description);
        console.log(imagePreview);
        console.log(deliveryFree);
        console.log(isNew);
        console.log(isHot);
        console.log(star);
        console.log(price);
        console.log(originPrice);
        console.log(discountPrice);
        console.log(discountPercent);
        console.log(soldBy);
        console.log(category);
        console.log(uploadFile);

        const requestData = {
            title,
            highlights,
            description,
            imagePreview,
            deliveryFree,
            isNew,
            isHot,
            star,
            price,
            originPrice,
            discountPrice,
            discountPercent,
            soldBy,
            category,
            uploadFile
        };

        console.log("리퀘스트데이타");
        console.log(requestData);
        console.log(requestData.star);

        if (!requestData.title) {
            alert("제목이 없습니다.");
            return;
        } else if (!requestData.description) {
            alert("내용이 없습니다.");
            return;
        }

        const accessToken = localStorage.getItem("accessToken");
        const refreshToken = localStorage.getItem("refreshToken");
        const id = sessionStorage.getItem('userData2');
        console.log(accessToken);
        console.log(refreshToken);

        if (accessToken && refreshToken) {
            axios
                .post(`/manager/software/save/${id}`, JSON.stringify(requestData), {
                    headers: {
                        "Content-Type": "application/json",
                        Authorization: `Bearer ${accessToken}`,
                        RefreshToken: `Bearer ${refreshToken}`,
                    },
                })
                .then((response) => {
                    if (response.status === 200) {
                        const products = response.data.msg;
                        console.log(products);
                        alert("글 작성 완료");

                        navigate("/software"); // 작성 완료 시 /software 경로로 이동
                    } else {
                        console.log("인증된 유저만 접근 가능합니다.");
                        throw new Error("인증된 유저만 접근 가능합니다.");
                    }
                })
                .catch((error) => {
                    console.error("에러 발생", error);
                    throw new Error("에러 발생.");
                });
        } else {
            console.log("로그인이 필요합니다.");
            throw new Error("로그인이 필요합니다.");
        }
    };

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
                        setState((prevState) => ({...prevState, imagePreview: imageUrl}));
                    }
                });
        } else {
            this.setState({imagePreview: ""});
        }
    };

    const onTitleChange = async (title) => {
        if (title.length <= 50) {
            console.log(title);
            setState((prevState) => ({...prevState, title}));
        } else {
            alert('제목 길이 초과');
        }
    };

    const onHighlightChange = async (highlights) => {
        if (highlights.length <= 200) {
            const parser = new DOMParser();
            const doc = parser.parseFromString(highlights, "text/html");
            const plainText = doc.body.textContent;
            console.log(plainText);
            setState((prevState) => ({...prevState, highlights: plainText}));
        } else {
            alert('길이 초과');
        }
    };

    const onDescriptionChange = async (description) => {
        if (description) {
            console.log(description);
            setState((prevState) => ({...prevState, description: description}));
        }
    };

    const onDeliveryToggle = () => {
        setState((prevState) => ({
            ...prevState,
            deliveryFree: !prevState.deliveryFree,
        }));
        console.log(state.deliveryFree);
    };

    const onNewTagToggle = () => {
        setState((prevState) => ({...prevState, isNew: !prevState.isNew}));
        console.log(state.isNew);
    };

    const onHotTagToggle = () => {
        setState((prevState) => ({...prevState, isHot: !prevState.isHot}));
        console.log(state.isHot);
    };

    const setStar = async (value) => {

        console.log(value);
        setState((prevState) => ({...prevState, star: value}));

    };

    const setPrice = async (price) => {

        console.log(price);
        setState((prevState) => ({...prevState, price: price}));

    };

    const setOriginPrice = async (price) => {

        console.log(price);
        setState((prevState) => ({...prevState, originPrice: price}));

    };

    const setDiscountPrice = async (price) => {

        console.log(price);
        setState((prevState) => ({...prevState, discountPrice: price}));

    };

    const setDiscountPercent = async (percentage) => {

        console.log(percentage);
        setState((prevState) => ({...prevState, discountPercent: percentage}));

    };


    const setCategory = async (category) => {
        if (category) {
            console.log(category);
            setState((prevState) => ({...prevState, category: category}));
        }
    };

    const handleUploadFile = (props) => {
        console.log(props);
        setState((prevState) => ({...prevState, uploadFile: props}));
    }

    const handleBack = () => {
        navigate(-1);
    }

    return (
        <div className="container-fluid my-3">
            <div className="row">
                <div className="col-md-4">
                    <FrontContent
                        onImageChange={onImageChange}
                        imagePreview={state.imagePreview}
                    />
                </div>
                <div className="col-md-8">
                    <ContentForm
                        onTitleChange={onTitleChange}
                        onHighlightChange={onHighlightChange}
                        title={state.title}
                        highlights={state.highlights}
                    />
                    <div style={{marginTop: "-600px"}}>
                        <SettingForm
                            onDeliveryToggle={onDeliveryToggle}
                            deliveryEnabled={state.deliveryFree}
                            onNewTagToggle={onNewTagToggle}
                            newTagEnabled={state.isNew}
                            onHotTagToggle={onHotTagToggle}
                            hotTagEnabled={state.isHot}
                        />
                    </div>
                </div>
                <div>
                    <SoftwareDescription
                        onDescriptionChange={onDescriptionChange}
                        description={state.description}
                        handleUploadFile={handleUploadFile}
                        uploadFile={state.uploadFile}
                    />
                </div>
            </div>

            <div
                style={{
                    display: "flex",
                    justifyContent: "flex-start",
                    marginTop: "auto",
                    marginLeft: "0",
                    position: "relative",
                    top: "-180px",
                }}
            >
                <div style={{ marginRight: "auto" }}>
                    <PriceConfig
                        setPrice={setPrice}
                        price={state.price}
                        setOriginPrice={setOriginPrice}
                        originPrice={state.originPrice}
                        setDiscountPrice={setDiscountPrice}
                        discountPrice={state.discountPrice}
                        setDiscountPercent={setDiscountPercent}
                        discountPercent={state.discountPercent}
                        setStar={setStar}
                        star={state.star}
                    />
                </div>
                <div style={{ marginTop : '50px', marginRight: "10px"}}>
                    <SoftwareSoldByAndCategoryConfig
                        soldBy={state.soldBy}
                        setCategory={setCategory}
                        category={state.category}
                    />
                </div>
            </div>

            <div
                style={{
                    display: "flex",
                    justifyContent: "flex-end",

                    marginTop: "auto",
                    marginRight: "10px",
                    position: "relative",
                    top: "-480px",
                }}
            >

                    <Button
                        type="submit"
                        onClick={() => saveProduct()}
                        style={{ marginRight: "10px" }}
                    >
                        완료
                    </Button>
                    <Button onClick={handleBack}>취소</Button>
            </div>
        </div>
    );
};

export default Posting;


```

</details>


<details close>
<summary>DeliveryPosting.jsx</summary>

<br>

```js
import React, { useState, useEffect, lazy } from "react";
import FrontContent from "../../components/posting/FrontContent";
import ContentForm from "../../components/posting/ContentForm";
import { v4 as uuidv4 } from "uuid";
import AWS from "aws-sdk";
import axios from "../Request/RequestConfig";
import { useNavigate } from "react-router-dom";
import DeliveryDescription from "../../components/posting/DeliveryDescription";
import DeliverySoldByAndCategoryConfig from "../../components/posting/DeliverySoldByAndCategoryConfig";
import {Button} from "react-bootstrap";

const SettingForm = lazy(() => import("../../components/account/SettingForm"));
const PriceConfig = lazy(() => import("../../components/posting/PriceConfig"));

const DeliveryPosting = () => {
    const name = sessionStorage.getItem('userData');


    useEffect(() => {
        const userRole = sessionStorage.getItem('userRole');
        console.log(userRole);
        if(userRole==null){
            alert('판매자 기능입니다.');
            return navigate('/software');
        }
        if(!(userRole.match("ROLE_ADMIN")||userRole.match("ROLE_MANAGER"))){
            alert('판매자 기능입니다.');
            return navigate('/software');
        }
    },[])

    const [state, setState] = useState({
        imagePreview: "",
        isDeleting: false,
        title: "",
        highlights: "",
        description: "",
        loginError: "",
        deliveryFree: false,
        isNew: false,
        isHot: false,
        star: 5,
        price: "",
        originPrice: "",
        discountPrice: "",
        discountPercent: "",
        soldBy: name,
        category: "All"
    });

    const navigate = useNavigate();

    const saveProduct = () => {
        const {
            title,
            highlights,
            description,
            imagePreview,
            deliveryFree,
            isNew,
            isHot,
            star,
            price,
            originPrice,
            discountPrice,
            discountPercent,
            soldBy,
            category
        } = state;

        console.log(title);
        console.log(highlights);
        console.log(description);
        console.log(imagePreview);
        console.log(deliveryFree);
        console.log(isNew);
        console.log(isHot);
        console.log(star);
        console.log(price);
        console.log(originPrice);
        console.log(discountPrice);
        console.log(discountPercent);
        console.log(soldBy);
        console.log(category);

        const requestData = {
            title,
            highlights,
            description,
            imagePreview,
            deliveryFree,
            isNew,
            isHot,
            star,
            price,
            originPrice,
            discountPrice,
            discountPercent,
            soldBy,
            category
        };

        console.log("리퀘스트데이타");
        console.log(requestData.title);

        if (!requestData.title) {
            alert("제목이 없습니다.");
            return;
        } else if (!requestData.description) {
            alert("내용이 없습니다.");
            return;
        }

        const accessToken = localStorage.getItem("accessToken");
        const refreshToken = localStorage.getItem("refreshToken");
        const id = sessionStorage.getItem('userData2');
        console.log(accessToken);
        console.log(refreshToken);

        if (accessToken && refreshToken) {
            axios
                .post(`/manager/delivery/save/${id}`, JSON.stringify(requestData), {
                    headers: {
                        "Content-Type": "application/json",
                        Authorization: `Bearer ${accessToken}`,
                        RefreshToken: `Bearer ${refreshToken}`,
                    },
                })
                .then((response) => {
                    if (response.status === 200) {
                        const products = response.data.msg;
                        console.log(products);
                        alert("글 작성 완료");

                        navigate("/delivery");
                    } else {
                        console.log("인증된 유저만 접근 가능합니다.");
                        throw new Error("인증된 유저만 접근 가능합니다.");
                    }
                })
                .catch((error) => {
                    console.error("에러 발생", error);
                    throw new Error("에러 발생.");
                });
        } else {
            console.log("로그인이 필요합니다.");
            throw new Error("로그인이 필요합니다.");
        }
    };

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
                        setState((prevState) => ({ ...prevState, imagePreview: imageUrl }));
                    }
                });
        } else {
            this.setState({imagePreview: ""});
        }
    };

    const onTitleChange = async (title) => {
        if (title.length<=60) {
            console.log(title);
            setState((prevState) => ({ ...prevState, title }));
        }else {
            alert('제목 길이 초과');
        }
    };

    const onHighlightChange = async (highlights) => {
        if (highlights.length<=200) {
            const parser = new DOMParser();
            const doc = parser.parseFromString(highlights, "text/html");
            const plainText = doc.body.textContent;
            console.log(plainText);
            setState((prevState) => ({ ...prevState, highlights: plainText }));
        }else {
            alert('길이 초과');
        }
    };

    const onDescriptionChange = async (description) => {
        if (description) {
            console.log(description);
            setState((prevState) => ({ ...prevState, description: description }));
        }
    };

    const onDeliveryToggle = () => {
        setState((prevState) => ({
            ...prevState,
            deliveryFree: !prevState.deliveryFree,
        }));
        console.log(state.deliveryFree);
    };

    const onNewTagToggle = () => {
        setState((prevState) => ({ ...prevState, isNew: !prevState.isNew }));
        console.log(state.isNew);
    };

    const onHotTagToggle = () => {
        setState((prevState) => ({ ...prevState, isHot: !prevState.isHot }));
        console.log(state.isHot);
    };

    const setStar = async (value) => {

            console.log(value);
            setState((prevState) => ({ ...prevState, star: value }));

    };

    const setPrice = async (price) => {

            console.log(price);
            setState((prevState) => ({ ...prevState, price }));

    };

    const setOriginPrice = async (price) => {

            console.log(price);
            setState((prevState) => ({ ...prevState, originPrice: price }));

    };

    const setDiscountPrice = async (price) => {

            console.log(price);
            setState((prevState) => ({ ...prevState, discountPrice: price }));

    };

    const setDiscountPercent = async (percentage) => {

            console.log(percentage);
            setState((prevState) => ({ ...prevState, discountPercent: percentage }));

    };


    const setCategory = async (category) => {
        if (category) {
            console.log(category);
            setState((prevState) => ({ ...prevState, category: category }));
        }
    };

    const handleBack = () => {
        navigate('/delivery')
    }

    return (
        <div className="container-fluid my-3">
            <div className="row">
                <div className="col-md-4">
                    <FrontContent
                        onImageChange={onImageChange}
                        imagePreview={state.imagePreview}
                    />
                </div>
                <div className="col-md-8">
                    <ContentForm
                        onTitleChange={onTitleChange}
                        onHighlightChange={onHighlightChange}
                        title={state.title}
                        highlights={state.highlights}
                    />
                    <div style={{ marginTop: "-600px" }}>
                        <SettingForm
                            onDeliveryToggle={onDeliveryToggle}
                            deliveryEnabled={state.deliveryFree}
                            onNewTagToggle={onNewTagToggle}
                            newTagEnabled={state.isNew}
                            onHotTagToggle={onHotTagToggle}
                            hotTagEnabled={state.isHot}
                        />
                    </div>
                </div>
                <div>
                    <DeliveryDescription
                        onDescriptionChange={onDescriptionChange}
                        description={state.description}
                    />
                </div>
            </div>

            <div
                style={{
                    display: "flex",
                    justifyContent: "flex-start",
                    marginTop: "auto",
                    marginLeft: "0",
                    position: "relative",
                    top: "-180px",
                }}
            >
                <div style={{ marginRight: "auto" }}>
                    <PriceConfig
                        setPrice={setPrice}
                        price={state.price}
                        setOriginPrice={setOriginPrice}
                        originPrice={state.originPrice}
                        setDiscountPrice={setDiscountPrice}
                        discountPrice={state.discountPrice}
                        setDiscountPercent={setDiscountPercent}
                        discountPercent={state.discountPercent}
                        setStar={setStar}
                        star={state.star}
                    />
                </div>
                <div style={{ marginTop : '50px', marginRight: "10px"}}>
                    <DeliverySoldByAndCategoryConfig
                        name={name}
                        category={state.category}
                        setCategory={setCategory}
                    />
                </div>
            </div>

            <div
                style={{
                    display: "flex",
                    justifyContent: "flex-end",
                    marginTop: "auto",
                    marginRight: "10px",
                    position: "relative",
                    top: "-480px",
                }}
            >
                <Button
                    type="submit"
                    onClick={() => saveProduct()}
                    style={{ marginRight: "10px" }}
                >
                    완료
                </Button>
                <Button onClick={handleBack}>취소</Button>
            </div>
        </div>
    );
};

export default DeliveryPosting;


```

</details>



***
### 📷View

<details close>
<summary>Image</summary>

<br>

![2023-08-10 23 33 32](https://github.com/gamjagogi/hjStore/assets/110292164/e5c7871e-604b-437e-a4e8-04229272eef5)

![2023-08-10 23 32 15](https://github.com/gamjagogi/hjStore/assets/110292164/b3ec861b-8320-40d2-8a29-1cbf539103bb)

![2023-08-11 00 08 24](https://github.com/gamjagogi/hjStore/assets/110292164/41e9d08c-52e7-44c6-a76d-18b08aae6946)

</details>