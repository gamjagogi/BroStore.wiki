# 📌Detail

### ✔️제품 상세 페이지

#### 소프트웨어 상품
- Download 버튼으로 상품 다운로드 버튼 클릭, Dropbox로 다운로드 사이트로 이동 ( 차후 결제 시스템 도입, 현재는 단순히 파일 공유 용도) 
- 수정, 삭제 버튼 (CRUD)

#### 배달 상품
- 장바구니 담기 기능
- Purchase버튼으로 바로 구매
- 제품 갯수 설정 (상품 옵션 관련 항목은 추후 추가할 예정)
- 수정, 삭제 버튼 없음. 해당 기능은 Seller페이지에서 지원

### 💻 code

<details close>
<summary>DeliveryShopContoller.jav</summary>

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


<details close>
<summary>SoftwareShopController.java</summary>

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



***



<details close>
<summary>SoftwareService.java</summary>

<br>

```java
package com.macro.hjstore.service;

import com.macro.hjstore.core.annotation.MyLog;
import com.macro.hjstore.core.exception.Exception404;
import com.macro.hjstore.dto.shop.DeliveryResponseDTO;
import com.macro.hjstore.dto.shop.SoftwareRequestDTO;
import com.macro.hjstore.dto.shop.SoftwareResponseDTO;
import com.macro.hjstore.model.deliveryProduct.Delivery;
import com.macro.hjstore.model.softwareProduct.Software;
import com.macro.hjstore.model.softwareProduct.SoftwareRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.stream.Collectors;

@Transactional(readOnly = true)
@RequiredArgsConstructor
@Service
public class SoftwareService {

    private final SoftwareRepository softwareRepository;

    @MyLog
    public List<SoftwareResponseDTO> 게시글목록보기(){
        List<Software> softwareList = softwareRepository.findByAllDesc();
        List<SoftwareResponseDTO>newList = softwareList.stream()
                .map(software -> new SoftwareResponseDTO(software)).collect(Collectors.toList());
        return newList;
    }

    @MyLog
    public List<SoftwareResponseDTO> category목록보기(String category) throws Exception404{

        try {
            List<Software> softwareList = softwareRepository.findByCategory(category);
            List<SoftwareResponseDTO> newList = softwareList.stream()
                    .map(software -> new SoftwareResponseDTO(software)).collect(Collectors.toList());
            return newList;
        }catch (Exception e) {
            throw new Exception404("게시글을 찾을 수 없습니다.");
        }
    }

    @MyLog
    public SoftwareResponseDTO.Detail 게시글상세보기(Long id){
        Software softwarePS = softwareRepository.findById(id)
                .orElseThrow(()-> new Exception404("게시글을 찾을 수 없습니다."));
        SoftwareResponseDTO.Detail detailPS = new SoftwareResponseDTO.Detail(softwarePS);
        return detailPS;
    }

    @MyLog
    public void 게시글저장하기(Long userId,SoftwareRequestDTO.Save saveDTO){
        Software savePS = Software.toEntity(userId,saveDTO);
        softwareRepository.save(savePS);
    }

    @MyLog
    public Software 상품찾기(Long itemId){
        Software softwarePS = softwareRepository.findById(itemId)
                .orElseThrow(() -> new Exception404("상품을 찾을 수 없습니다."));
        return softwarePS;
    }

    @MyLog
    public List<SoftwareResponseDTO> 판매상품가져오기(Long id){
        try {
            List<Software> sellingList = softwareRepository.findByUserId(id);
            List<SoftwareResponseDTO> newList = sellingList.stream()
                    .map(software -> new SoftwareResponseDTO(software)).collect(Collectors.toList());
            return newList;
        }catch (Exception e){
            throw new Exception404("판매상품을 찾지 못했습니다."+e.getMessage());
        }
    }

    @MyLog
    @Transactional
    public void 게시글수정하기(Software software){
        softwareRepository.save(software);
    }

    @MyLog
    @Transactional
    public void 글삭제하기(Long id){
        Software softwarePS = softwareRepository.findById(id)
                .orElseThrow(() -> new Exception404("해당 글을 찾을 수 없습니다."));
        softwareRepository.delete(softwarePS);
    }
}


```

</details>


<details close>
<summary>DeliveryService.java</summary>

<br>

```java
package com.macro.hjstore.service;

import com.macro.hjstore.core.annotation.MyLog;
import com.macro.hjstore.core.exception.Exception404;
import com.macro.hjstore.dto.shop.DeliveryRequestDTO;
import com.macro.hjstore.dto.shop.DeliveryResponseDTO;
import com.macro.hjstore.dto.shop.SoftwareRequestDTO;
import com.macro.hjstore.dto.shop.SoftwareResponseDTO;
import com.macro.hjstore.model.board.Board;
import com.macro.hjstore.model.deliveryProduct.Delivery;
import com.macro.hjstore.model.deliveryProduct.DeliveryRepository;
import com.macro.hjstore.model.softwareProduct.Software;
import com.macro.hjstore.model.softwareProduct.SoftwareRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.stream.Collectors;

@Transactional(readOnly = true)
@RequiredArgsConstructor
@Service
public class DeliveryService {

    private final DeliveryRepository deliveryRepository;

    @MyLog
    public List<DeliveryResponseDTO> 게시글목록보기(){
        List<Delivery> deliveryList = deliveryRepository.findByAllDesc();
        List<DeliveryResponseDTO>newList = deliveryList.stream()
                .map(delivery -> new DeliveryResponseDTO(delivery)).collect(Collectors.toList());
        return newList;
    }

    @MyLog
    public List<DeliveryResponseDTO> category목록보기(String category) throws Exception404{

        try {
            List<Delivery> deliveryList = deliveryRepository.findByCategory(category);
            List<DeliveryResponseDTO> newList = deliveryList.stream()
                    .map(delivery -> new DeliveryResponseDTO(delivery)).collect(Collectors.toList());
            return newList;
        }catch (Exception e) {
            throw new Exception404("게시글을 찾을 수 없습니다.");
        }
    }

    @MyLog
    public DeliveryResponseDTO.Detail 게시글상세보기(Long id){
        Delivery deliveryPS = deliveryRepository.findById(id)
                .orElseThrow(()-> new Exception404("게시글을 찾을 수 없습니다."));
        DeliveryResponseDTO.Detail detailPS = new DeliveryResponseDTO.Detail(deliveryPS);
        return detailPS;
    }

    @MyLog
    public void 게시글저장하기(Long id,DeliveryRequestDTO.Save saveDTO){
        System.out.println(saveDTO.isHot());
        System.out.println(saveDTO.isNew());
        Delivery deliveryPS = Delivery.toEntity(id,saveDTO);
        System.out.println(deliveryPS.isHot());
        System.out.println(deliveryPS.isNew());
        deliveryRepository.save(deliveryPS);
    }

    @MyLog
    @Transactional
    public void 게시글수정하기(Long userId, Delivery deliveryPS, DeliveryRequestDTO.Update updateDTO){
        Delivery deliveryUpdated = deliveryPS.update(userId,updateDTO);
        System.out.println(deliveryUpdated.getName());
        deliveryRepository.save(deliveryUpdated);
    }

    @MyLog
    public Delivery 상품찾기(Long itemId){
        Delivery deliveryPS = deliveryRepository.findById(itemId)
                .orElseThrow(() -> new Exception404("상품을 찾을 수 없습니다."));
        return deliveryPS;
    }

    @MyLog
    public List<DeliveryResponseDTO> 판매상품가져오기(Long id){
        try {
            List<Delivery> sellingList = deliveryRepository.findByUserId(id);
            List<DeliveryResponseDTO> newList = sellingList.stream()
                    .map(delivery -> new DeliveryResponseDTO(delivery)).collect(Collectors.toList());
            return newList;
        }catch (Exception e){
            throw new Exception404("판매상품을 찾지 못했습니다."+e.getMessage());
        }
    }


    @MyLog
    @Transactional
    public void 글삭제하기(Long id){
        Delivery deliveryPS = deliveryRepository.findById(id)
                .orElseThrow(() -> new Exception404("해당 글을 찾을 수 없습니다."));
        deliveryRepository.delete(deliveryPS);
    }
}


```

</details>



***




<details close>
<summary>SoftwareDetail.jsx</summary>

<br>

```js
import React, { useEffect, useState, lazy } from "react";
import { ReactComponent as IconStarFill } from "bootstrap-icons/icons/star-fill.svg";
import { FontAwesomeIcon } from "@fortawesome/react-fontawesome";
import {
  faHeart,
  faShoppingCart,
} from "@fortawesome/free-solid-svg-icons";
import { data } from "../../data";
import DataRequest from "./DataRequest";

import axios from "../Request/RequestConfig";
import {useNavigate, useParams} from "react-router-dom";
import Button from "react-bootstrap/Button";

const CardFeaturedProduct = lazy(() =>
    import("../../components/card/CardFeaturedProduct")
);
const CardServices = lazy(() => import("../../components/card/CardServices"));
const Description = lazy(() => import("../../components/posting/Description"));
const RatingsReviews = lazy(() =>
    import("../../components/others/RatingsReviews")
);
const QuestionAnswer = lazy(() =>
    import("../../components/others/QuestionAnswer")
);

const SoftwareDetail = () => {
  const [loginError, setLoginError] = useState('');
  const [productList, setProductList] = useState([]);
  const [name, setName] = useState('');
  const [imgSrc, setImgSrc] = useState('');
  const [isNew, setIsNew] = useState('');
  const [isHot, setIsHot] = useState('');
  const [price, setPrice] = useState('');
  const [originPrice,setOriginPrice] = useState('');
  const [discountPrice,setDiscountPrice] = useState('');
  const [highlights, setHighlights] = useState('');
  const [description, setDescription] = useState('');
  const [boardUserId,setBoardUserId] = useState('');
  const [soldBy, setSoldBy] = useState('');
  const [category, setCategory] = useState('');
  const [star, setStar] = useState(5);
  const [discountPercent, setDiscountPercent] = useState('');
  const [uploadFile, setUploadFile] = useState('');

  const { id } = useParams();
  const navigate = useNavigate();

  const commentRowStyle = {
    wordWrap: 'break-word', // 긴 텍스트를 자동으로 줄바꿈
    whiteSpace: 'pre-wrap', // 줄바꿈과 공백을 유지하도록 설정
  };



  useEffect(() => {
    fetchPost()
        .then((postData) => {
          console.log(postData.data);
          DataRequest("/auth/software").then((requestData) => {
            console.log(requestData.data);
            setProductList(requestData.data);
          })
          console.log('페치한 데이터 뿌리기!!');
          console.log(postData.data.discountPercent);

          setName(postData.data.name);
          setImgSrc(postData.data.thumbnail);
          setIsNew(postData.data.new);
          setIsHot(postData.data.hot);
          setPrice(postData.data.price);
          setOriginPrice(postData.data.originPrice);
          setDiscountPrice(postData.data.discountPrice);
          setHighlights(postData.data.highlights);
          setDescription(postData.data.description);

          setSoldBy(postData.data.soldBy);
          setCategory(postData.data.category);
          setBoardUserId(postData.data.userId);
          setStar(postData.data.star);
          setDiscountPercent(postData.data.discountPercent);
          setUploadFile(postData.data.uploadFile);
          console.log(postData.data.uploadFile);
        });
    return;
  }, []);

  const fetchPost = async () => {
    try {
      const accessToken = localStorage.getItem('accessToken');
      const refreshToken = localStorage.getItem('refreshToken');

      // Fetch post using `id`
      const response = await axios.get(`/auth/software/${id}`, {
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${accessToken}`,
          'RefreshToken': `Bearer ${refreshToken}`,
        },
      });

      if (response.status === 200) {
        const postData = response.data;
        console.log(postData.data);
        return postData;
      } else {
        console.error('게시글을 가져오는데 실패했습니다.');
        throw new Error('게시글을 가져오는데 실패했습니다.');
      }
    } catch (error) {
      console.error('인증되지 않은 사용자가 접근하려 합니다.', error);
      throw error;
    }
  };

  const onUpdatePosting = () => {
    const userId = sessionStorage.getItem('userData2');

    if(userId!=boardUserId){
      alert('권한이 없습니다.');
      return window.location.reload();
    }
    console.log(discountPercent);
    navigate(`/software/boardFix?softwareId=${id}&userId=${userId}&title=${name}&imgSrc=${imgSrc}&isNew=${isNew}&isHot=${isHot}&price=${price}&originPrice=${originPrice}&discountPrice=${discountPrice}&highlights=${highlights}&description=${description}&category=${category}&soldBy=${soldBy}&star=${star}&discountPercent=${discountPercent}&uploadFile=${uploadFile}`);
  }

  const handleDelete = async () => {
    const userId = sessionStorage.getItem('userData2');
    if (boardUserId != userId) {
      alert('권한이 없습니다.');
      return window.location.reload();
    }

    // 확인 문구
    const shouldDelete = window.confirm('정말로 삭제하시겠습니까?');

    if (!shouldDelete) {
      return; // 사용자가 "취소"를 선택한 경우 아무 작업도 하지 않고 종료
    }


    try {
      const accessToken = localStorage.getItem('accessToken');
      const refreshToken = localStorage.getItem('refreshToken');
      console.log(accessToken);
      console.log(refreshToken);

      if(accessToken && refreshToken){
        const response = await axios.post(`/auth/software/delete/${id}/${userId}`,JSON.stringify(""),{
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${accessToken}`,
            'RefreshToken': `Bearer ${refreshToken}`,
          }
        });

        if (response.status == 200) {
          // 응답 성공 시 처리할 작업
          alert('삭제 성공');
          navigate('/software');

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
      }else {
        setLoginError('인증 권한을 가진 유저만 접근 가능합니다.'); // 로그인되지 않은 경우 처리
      }
    } catch (error) {
      console.error("에러발생", error);
    }
  }


  const handleDownload = () => {
      window.location.href = uploadFile;
  }


  return (
      <div className="container-fluid mt-3">
        <div className="row">
          <div className="col-md-8">
            <div className="row mb-3">
              <div className="col-md-5 text-center">
                <img
                    src={imgSrc}
                    className="img-fluid mb-3"
                    alt=""
                />
              </div>
              <div className="col-md-7">
                <h1 className="h5 d-inline me-2" style={commentRowStyle}>
                  {name}
                </h1>
                <span className="badge bg-success me-2">{isNew==true?'New':''}</span>
                <span className="badge bg-danger me-2">{isHot==true?'Hot':''}</span>
                <div className="mb-3">
                  <div>
                    {star > 0 &&
                        Array.from({ length: 5 }, (_, key) => {
                          if (key <= star-1)
                            return (
                                <IconStarFill className="text-warning me-1" key={key} />
                            );
                          else
                            return (
                                <IconStarFill className="text-secondary me-1" key={key} />
                            );
                        })}
                  </div>
                </div>
                <dl className="row small mb-3">
                  <dt className="col-sm-3">Category</dt>
                  <dd className="col-sm-9">{category}</dd>
                  <dt className="col-sm-3">Sold by</dt>
                  <dd className="col-sm-9">{soldBy}</dd>
                </dl>

                <div className="mb-3">
                  <span className="fw-bold h5 me-2">{price}</span>
                  <del className="small text-muted me-2">{originPrice}</del>

                  {discountPrice?(<span className="rounded p-1 bg-warning  me-2 small">
                    {'-'+discountPrice}
                  </span>):''}

                </div>
                <div className="mb-3">
                  <div style={{ marginTop:'10px'}}>
                  <button
                      type="button"
                      className="btn btn-sm btn-warning me-2"
                      title="Buy now"
                      onClick={handleDownload}
                  >
                    <FontAwesomeIcon icon={faShoppingCart} /> Download
                  </button>
                  </div>
                </div>
                <div style={commentRowStyle}>
                  <p className="fw-bold mb-2 small">
                    Product Highlights
                  </p>
                  <ul className="small">
                    <li>
                      {highlights}
                    </li>
                  </ul>
                </div>
              </div>
            </div>
            <div className="row">
              <div className="col-md-12">
                <nav>
                  <div className="nav nav-tabs" id="nav-tab" role="tablist">
                    <a
                        className="nav-link active"
                        id="nav-details-tab"
                        data-bs-toggle="tab"
                        href="src/frontmain/reactfront/src/components/product#nav-details"
                        role="tab"
                        aria-controls="nav-details"
                        aria-selected="true"
                    >
                      Details
                    </a>
                    <a
                        className="nav-link"
                        id="nav-randr-tab"
                        data-bs-toggle="tab"
                        href="src/frontmain/reactfront/src/components/product#nav-randr"
                        role="tab"
                        aria-controls="nav-randr"
                        aria-selected="false"
                    >
                      Ratings & Reviews
                    </a>
                    <a
                        className="nav-link"
                        id="nav-faq-tab"
                        data-bs-toggle="tab"
                        href="src/frontmain/reactfront/src/components/product#nav-faq"
                        role="tab"
                        aria-controls="nav-faq"
                        aria-selected="false"
                    >
                      Questions and Answers
                    </a>
                    <Button style={{height:'40px', marginRight:'3px'}} onClick={onUpdatePosting}>
                      수정
                    </Button>
                    <Button style={{height:'40px'}} onClick={handleDelete}>
                      삭제
                    </Button>
                  </div>
                </nav>
                <div className="tab-content p-3 small" id="nav-tabContent">
                  <div
                      className="tab-pane fade show active"
                      id="nav-details"
                      role="tabpanel"
                      aria-labelledby="nav-details-tab"
                  >
                    <Description desc={description}/>
                  </div>
                  <div
                      className="tab-pane fade"
                      id="nav-randr"
                      role="tabpanel"
                      aria-labelledby="nav-randr-tab"
                  >
                    {Array.from({ length: 5 }, (_, key) => (
                        <RatingsReviews key={key} />
                    ))}
                  </div>
                  <div
                      className="tab-pane fade"
                      id="nav-faq"
                      role="tabpanel"
                      aria-labelledby="nav-faq-tab"
                  >
                    <dl>
                      {Array.from({ length: 5 }, (_, key) => (
                          <QuestionAnswer key={key} />
                      ))}
                    </dl>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div className="col-md-4">
            <CardFeaturedProduct data={productList} />
            <CardServices />
          </div>
        </div>
      </div>
  );
};

export default SoftwareDetail;


```

</details>


<details close>
<summary>DeliveryDetail.jsx</summary>

<br>

```js
import React, {useEffect, useState, lazy, Suspense} from "react";
import {ReactComponent as IconStarFill} from "bootstrap-icons/icons/star-fill.svg";
import {FontAwesomeIcon} from "@fortawesome/react-fontawesome";
import {
    faCartPlus,
    faHeart,
    faShoppingCart,
    faMinus,
    faPlus,
} from "@fortawesome/free-solid-svg-icons";
import DataRequest from "./DataRequest";

import axios from "../Request/RequestConfig";
import {useNavigate, useParams} from "react-router-dom";

const CardFeaturedProduct = lazy(() =>
    import("../../components/card/CardFeaturedProduct")
);
const CardServices = lazy(() => import("../../components/card/CardServices"));
const Description = lazy(() => import("../../components/posting/Description"));
const RatingsReviews = lazy(() =>
    import("../../components/others/RatingsReviews")
);
const QuestionAnswer = lazy(() =>
    import("../../components/others/QuestionAnswer")
);


const DeliveryDetail = () => {
    const [productList, setProductList] = useState([]);
    const [name, setName] = useState('');
    const [imgSrc, setImgSrc] = useState('');
    const [isNew, setIsNew] = useState('');
    const [isHot, setIsHot] = useState('');
    const [freeShipping, setFreeShipping] = useState(false);
    const [price, setPrice] = useState('');
    const [originPrice, setOriginPrice] = useState('');
    const [discountPrice, setDiscountPrice] = useState('');
    const [highlights, setHighlights] = useState('');
    const [description, setDescription] = useState('');
    const [discountPercent, setDiscountPercent] = useState('');
    const [soldBy, setSoldBy] = useState('');
    const [category, setCategory] = useState('');
    const [star, setStar] = useState(5);
    const [count, setCount] = useState(1);
    const navigate = useNavigate();

    const {id} = useParams();

    const commentRowStyle = {
        wordWrap: 'break-word', // 긴 텍스트를 자동으로 줄바꿈
        whiteSpace: 'pre-wrap', // 줄바꿈과 공백을 유지하도록 설정
    };



    useEffect(() => {
        fetchPost()
            .then((postData) => {
                console.log(postData.data);
                DataRequest("/delivery").then((requestData) => {
                    console.log(requestData.data);
                    setProductList(requestData.data);
                })

                setName(postData.data.name);
                setImgSrc(postData.data.thumbnail);
                setIsNew(postData.data.new);
                setIsHot(postData.data.hot);
                setPrice(postData.data.price);
                setOriginPrice(postData.data.originPrice);
                setDiscountPrice(postData.data.discountPrice);
                setHighlights(postData.data.highlights);
                setDescription(postData.data.description);
                setStar(postData.data.star);
                setSoldBy(postData.data.soldBy);
                setCategory(postData.data.category);
                setDiscountPercent(postData.data.discountPercent);
                setFreeShipping(postData.data.freeShipping);


            });
        return;
    }, []);

    const fetchPost = async () => {
        try {
            // Fetch post using `id`
            const response = await axios.get(`/delivery/${id}`, {
                headers: {
                    'Content-Type': 'application/json',
                },
            });

            if (response.status === 200) {
                const postData = response.data;
                console.log(postData.data);
                return postData;
            } else {
                console.error('게시글을 가져오는데 실패했습니다.');
            }
        } catch (error) {
            console.error('에러 발생.', error);
        }
    };

    const onCountUp = async () => {
        setCount(count + 1);
    }

    const onCountDown = async () => {
        if (count == 0) {
            setCount(0);
        } else {
            setCount(count - 1);
        }
    }

    const onChangeValue = async (event) => {
        setCount(event.target.value - 0);
    }


    const addCartItem = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            console.log(accessToken);
            console.log(refreshToken);


            if (accessToken && refreshToken) {
                // 요청 보내기
                console.log(count);
                const response = await axios.post(`/auth/cart/save/${id}`, JSON.stringify(count), {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    // 응답 성공 시 처리할 작업
                    const data = await response.data;
                    console.log(data); // 요청에 대한 응답 처리
                    alert('장바구니 담기 성공');
                    navigate(`/delivery/${id}`);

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
                alert('로그인 후 장바구니 사용이 가능합니다.');
            }
        } catch (error) {
            console.error('인증되지 않은 사용자가 접근하려 합니다..', error);
        }
    }

    const onPurchage = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            console.log(accessToken);
            console.log(refreshToken);


            if (accessToken && refreshToken) {
                // 요청 보내기
                console.log(count);
                const response = await axios.post(`/auth/cart/save/${id}`, JSON.stringify(count), {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    // 응답 성공 시 처리할 작업
                    const data = await response.data;
                    console.log(data); // 요청에 대한 응답 처리
                    navigate('/purchasePage');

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
                alert('로그인 후 구매가 가능합니다.');
            }
        } catch (error) {
            console.error('인증되지 않은 사용자가 접근하려 합니다..', error);
        }
    }

    return (
        <div className="container-fluid mt-3">
            <div className="row">
                <div className="col-md-8">
                    <div className="row mb-3">
                        <div className="col-md-5 text-center">
                            <img
                                src={imgSrc}
                                className="img-fluid mb-3"
                                alt=""
                            />
                        </div>
                        <div className="col-md-7">
                            <h1 className="h5 d-inline me-2" style={commentRowStyle}>
                                {name}
                            </h1>
                            <span className="badge bg-success me-2">{isNew==true?'New':''}</span>
                            <span className="badge bg-danger me-2">{isHot==true?'Hot':''}</span>
                            <span className="badge bg-info me-2">{freeShipping==true?'Delivery Free':''}</span>
                            <div className="mb-3">
                                <div>
                                    {star > 0 &&
                                        Array.from({length: 5}, (_, key) => {
                                            if (key <= star -1)
                                                return (
                                                    <IconStarFill className="text-warning me-1" key={key}/>
                                                );
                                            else
                                                return (
                                                    <IconStarFill className="text-secondary me-1" key={key}/>
                                                );
                                        })}
                                </div>
                            </div>
                            <dl className="row small mb-3">
                                <dt className="col-sm-3">Category</dt>
                                <dd className="col-sm-9">{category}</dd>
                                <dt className="col-sm-3">Sold by</dt>
                                <dd className="col-sm-9">{soldBy}</dd>
                            </dl>

                            <div className="mb-3">
                                <span className="fw-bold h5 me-2">{price + ' 원'}</span>
                                <del className="small text-muted me-2">{originPrice}원</del>
                                {discountPrice !== null && (
                                    <span className="rounded p-1 bg-warning me-2 small">
                                          {'-' + discountPrice}원
                                    </span>

                                )}
                                {discountPercent !== null && (
                                    <span className="rounded p-1 bg-warning me-2 small">
                                          -{discountPercent}%
                                    </span>

                                )}
                            </div>

                            <div className="mb-3">
                                <div className="d-inline float-start me-2">
                                    <div className="input-group input-group-sm mw-140">
                                        <button
                                            className="btn btn-primary text-white"
                                            type="button"
                                            onClick={onCountDown}
                                        >
                                            <FontAwesomeIcon icon={faMinus}/>
                                        </button>
                                        <input
                                            type="text"
                                            className="form-control"
                                            value={count}
                                            onChange={onChangeValue}
                                        />
                                        <button
                                            className="btn btn-primary text-white"
                                            type="button"
                                            onClick={onCountUp}
                                        >
                                            <FontAwesomeIcon icon={faPlus}/>
                                        </button>
                                    </div>
                                </div>
                                <button
                                    type="button"
                                    className="btn btn-sm btn-primary me-2"
                                    title="Add to cart"
                                    onClick={addCartItem}
                                >
                                    <FontAwesomeIcon icon={faCartPlus}/> Add to cart
                                </button>
                                <div style={{marginTop: '10px'}}>
                                    <button
                                        type="button"
                                        className="btn btn-sm btn-warning me-2"
                                        title="Buy now"
                                        onClick={onPurchage}
                                    >
                                        <FontAwesomeIcon icon={faShoppingCart}/> Purchase
                                    </button>
                                </div>
                            </div>
                            <div style={commentRowStyle}>
                                <p className="fw-bold mb-2 small">
                                    Product Highlights
                                </p>
                                <ul className="small">
                                    <li>
                                        {highlights}
                                    </li>
                                </ul>
                            </div>
                        </div>
                    </div>
                    <div className="row">
                        <div className="col-md-12">
                            <nav>
                                <div className="nav nav-tabs" id="nav-tab" role="tablist">
                                    <a
                                        className="nav-link active"
                                        id="nav-details-tab"
                                        data-bs-toggle="tab"
                                        href="src/frontmain/reactfront/src/components/product#nav-details"
                                        role="tab"
                                        aria-controls="nav-details"
                                        aria-selected="true"
                                    >
                                        Details
                                    </a>
                                    <a
                                        className="nav-link"
                                        id="nav-randr-tab"
                                        data-bs-toggle="tab"
                                        href="src/frontmain/reactfront/src/components/product#nav-randr"
                                        role="tab"
                                        aria-controls="nav-randr"
                                        aria-selected="false"
                                    >
                                        Ratings & Reviews
                                    </a>
                                    <a
                                        className="nav-link"
                                        id="nav-faq-tab"
                                        data-bs-toggle="tab"
                                        href="src/frontmain/reactfront/src/components/product#nav-faq"
                                        role="tab"
                                        aria-controls="nav-faq"
                                        aria-selected="false"
                                    >
                                        Questions and Answers
                                    </a>
                                </div>
                            </nav>
                            <div className="tab-content p-3 small" id="nav-tabContent">
                                <div
                                    className="tab-pane fade show active"
                                    id="nav-details"
                                    role="tabpanel"
                                    aria-labelledby="nav-details-tab"
                                >
                                    <Description desc={description}/>
                                </div>
                                <div
                                    className="tab-pane fade"
                                    id="nav-randr"
                                    role="tabpanel"
                                    aria-labelledby="nav-randr-tab"
                                >
                                    {Array.from({length: 5}, (_, key) => (
                                        <RatingsReviews key={key}/>
                                    ))}
                                </div>
                                <div
                                    className="tab-pane fade"
                                    id="nav-faq"
                                    role="tabpanel"
                                    aria-labelledby="nav-faq-tab"
                                >
                                    <dl>
                                        {Array.from({length: 5}, (_, key) => (
                                            <QuestionAnswer key={key}/>
                                        ))}
                                    </dl>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                <div className="col-md-4">
                    <CardFeaturedProduct data={productList}/>
                    <CardServices/>
                </div>
            </div>
        </div>
    );
};

export default DeliveryDetail;


```

</details>


***
### 📷View

<details close>
<summary>Image</summary>

<br>

![2023-08-10 23 26 33](https://github.com/gamjagogi/hjStore/assets/110292164/ca79a6b9-0cf1-4c8f-91a9-e1978c862fb3)

![2023-08-10 23 33 32](https://github.com/gamjagogi/hjStore/assets/110292164/5fa510b7-7c11-445e-a68f-4159b8309e73)

</details>