# 📌Delivery Product

### ✔️배송 상품 페이지
- 카테고리 항목(All, Electronics, Clothes, Toy)별 글 정렬(default All)
- 글 작성은 판매자 권한(ROLE_MANAGER) User만 사용 가능. 그 외에는, 클라이언트 단과, 서버 단에서 사용못하게 시큐리티 및 권한 확인 로직 사용.

### ✔️소프트웨어 상품 페이지
- 카테고리 항목(All, Web Crawlung, Macro, Monitoring)별 글 정렬(default All)
- 글 작성은 판매자 권한(ROLE_MANAGER) User만 사용 가능. 그 외에는, 클라이언트 단과, 서버 단에서 사용못하게 시큐리티 및 권한 확인 로직 사용.
- 해당 카테고리는 로그인 후 접근 가능하게, 시큐리티 및 권한 설정됨.
- 검색창에 입력한 keyword가 포함된 게시글 제목, 내용에 해당하는 게시글을 DB에 꺼내온다.


### 💻 code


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
import com.macro.hjstore.model.softwareProduct.SoftwareJPQLRepository;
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

    private final SoftwareJPQLRepository softwareJPQLRepository;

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

    @MyLog
    @Transactional
    public List<SoftwareResponseDTO> 검색(String keyword) throws Exception{
        List<Software>softwareList = softwareJPQLRepository.findAllByKeyword(keyword);
        List<SoftwareResponseDTO>newList = softwareList.stream()
                .map(software -> new SoftwareResponseDTO(software)).collect(Collectors.toList());
        return newList;
    }
}



```

</details>



<details close>
<summary>SoftwareRepository.java</summary>

<br>

```java
package com.macro.hjstore.model.softwareProduct;

import com.macro.hjstore.model.deliveryProduct.Delivery;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.List;
import java.util.Optional;


public interface SoftwareRepository extends JpaRepository<Software,Long> {

    @Query("select b from Software b where b.id =:id")
    Optional<Software> findById(@Param("id") Long id);

    @Query("select b from Software b where b.category =:category order by b.id desc")
    List<Software> findByCategory(@Param("category") String category);

    @Query("select b from Software b order by b.id desc")
    List<Software>findByAllDesc();

    @Query("select b from Software b where b.userId =:userId order by b.id desc")
    List<Software>findByUserId(@Param("userId") Long userId);
}


```

</details>


<details close>
<summary>Software.java</summary>

<br>

```java
package com.macro.hjstore.model.softwareProduct;

import com.macro.hjstore.dto.shop.SoftwareRequestDTO;
import com.macro.hjstore.model.user.User;
import lombok.*;

import javax.persistence.*;
import java.time.LocalDateTime;

// 저장할 필요가 있는건 tb로 만든다.


@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Getter
@Table(name = "software_tb")
@Entity
public class Software {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "sku", nullable = true, length = 30)
    private String sku = "FAS-01";


    @Column(name = "title",nullable = false, length = 60)
    private String name;

    private String link = "/software/";


    @Column(name = "thumbnail", nullable = true)
    private String thumbnail;

    @Column(name = "img",nullable = true)
    private String img;

    @Column(name = "price",nullable = true)
    private Integer price;

    @Column(name = "originPrice",nullable = true)
    private Integer originPrice;

    @Column(name = "discountPrice",nullable = true)
    private Integer discountPrice;

    @Column(name = "discountPercent",nullable = true)
    private Integer discountPercent;

    @Column(name = "isNew",nullable = true)
    private boolean isNew;

    @Column(name = "isHot",nullable = true)
    private boolean isHot;

    @Column(name = "star",nullable = true)
    private Integer star;


    @Column(name = "isFreeShipping",nullable = true)
    private boolean isFreeShipping;


    @Column(name = "highlights", nullable = true)
    private String highlights;

    @Lob
    @Column(name = "description",nullable = false)
    private String description;

    private String uploadFile;

    @Column(name = "soldBy")
    private String soldBy;

    @Column(name = "category")
    private String category;

    private Long userId;

    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;

    @PrePersist
    protected void onCreate() {
        this.createdAt = LocalDateTime.now();
    }

    @PreUpdate
    protected void onUpdate() {
        this.updatedAt = LocalDateTime.now();
    }


    @Builder
    public Software(Long id, String name, String thumbnail, String img, Integer price, Integer originPrice, Integer discountPrice, Integer discountPercent, boolean isNew, boolean isHot, Integer star, boolean isFreeShipping, String highlights, String description,String uploadFile ,String soldBy, String category, Long userId,LocalDateTime createdAt, LocalDateTime updatedAt) {
        this.id = id;
        this.name = name;
        this.thumbnail = thumbnail;
        this.img = img;
        this.price = price;
        this.originPrice = originPrice;
        this.discountPrice = discountPrice;
        this.discountPercent = discountPercent;
        this.isNew = isNew;
        this.isHot = isHot;
        this.star = star;
        this.isFreeShipping = isFreeShipping;
        this.highlights = highlights;
        this.description = description;
        this.uploadFile = uploadFile;
        this.soldBy = soldBy;
        this.category = category;
        this.userId = userId;
        this.createdAt = createdAt;
        this.updatedAt = updatedAt;
    }

    public static Software toEntity(Long userId,SoftwareRequestDTO.Save savePS) {
        Software softwarePS = Software.builder()
                .name(savePS.getTitle())
                .thumbnail(savePS.getImagePreview())
                .price(savePS.getPrice())
                .originPrice(savePS.getOriginPrice())
                .discountPrice(savePS.getDiscountPrice())
                .discountPercent(savePS.getDiscountPercent())
                .isNew(savePS.isNew())
                .isHot(savePS.isHot())
                .star(savePS.getStar())
                .isFreeShipping(savePS.isDeliveryFree())
                .highlights(savePS.getHighlights())
                .description(savePS.getDescription())
                .soldBy(savePS.getSoldBy())
                .category(savePS.getCategory())
                .uploadFile(savePS.getUploadFile())
                .userId(userId)
                .build();
        return softwarePS;
    }

}


```

</details>



***



<details close>
<summary>DeliveryShopContoller.java</summary>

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
        Delivery deliveryPS = Delivery.toEntity(id,saveDTO);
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




<details close>
<summary>Delivery.java</summary>

<br>

```java
package com.macro.hjstore.model.deliveryProduct;

import com.macro.hjstore.dto.shop.DeliveryRequestDTO;
import com.macro.hjstore.dto.shop.SoftwareRequestDTO;
import lombok.*;

import javax.persistence.*;
import java.time.LocalDateTime;
import java.util.Optional;
// 저장할 필요가 있는건 tb로 만든다.


@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Getter
@Table(name = "delivery_tb")
@Entity
public class Delivery {

    @Id
    @Column(name = "delivery_id")
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "sku", nullable = true, length = 30)
    private String sku = "FAS-01";


    @Column(name = "title",nullable = false, length = 60)
    private String name;

    private String link = "/delivery/";


    @Column(name = "thumbnail", nullable = true)
    private String thumbnail;

    @Column(name = "img",nullable = true)
    private String img;

    @Column(name = "price",nullable = true)
    private Integer price;

    @Column(name = "originPrice",nullable = true)
    private Integer originPrice;

    @Column(name = "discountPrice",nullable = true)
    private Integer discountPrice;

    @Column(name = "discountPercent",nullable = true)
    private Integer discountPercent;

    @Column(name = "isNew",nullable = true)
    private boolean isNew;

    @Column(name = "isHot",nullable = true)
    private boolean isHot;

    @Column(name = "star",nullable = true)
    private Integer star;

    @Column(name = "isFreeShipping",nullable = true)
    private boolean isFreeShipping;

    @Column(name = "highlights", nullable = true)
    private String highlights;

    @Lob
    @Column(name = "description",nullable = false)
    private String description;

    @Column(name = "soldBy")
    private String soldBy;

    @Column(name = "userId")
    private Long userId;

    @Column(name = "category")
    private String category;


    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;

    @PrePersist
    protected void onCreate() {
        this.createdAt = LocalDateTime.now();
    }

    @PreUpdate
    protected void onUpdate() {
        this.updatedAt = LocalDateTime.now();
    }


    @Builder
    public Delivery(Long id, String sku, String name,Long userId, String thumbnail, String img, Integer price, Integer originPrice, Integer discountPrice, Integer discountPercent, boolean isNew, boolean isHot, Integer star, boolean isFreeShipping, String highlights, String description, String soldBy, String category, LocalDateTime createdAt, LocalDateTime updatedAt) {
        this.id = id;
        this.sku = sku;
        this.name = name;
        this.thumbnail = thumbnail;
        this.img = img;
        this.price = price;
        this.originPrice = originPrice;
        this.discountPrice = discountPrice;
        this.discountPercent = discountPercent;
        this.isNew = isNew;
        this.isHot = isHot;
        this.star = star;
        this.isFreeShipping = isFreeShipping;
        this.highlights = highlights;
        this.description = description;
        this.soldBy = soldBy;
        this.userId = userId;
        this.category = category;
        this.createdAt = createdAt;
        this.updatedAt = updatedAt;
    }

    // Getter 메서드
    public Integer getPrice() {
        return Optional.ofNullable(price).orElse(0);
    }

    public static Delivery toEntity(Long id,DeliveryRequestDTO.Save savePS) {
        Delivery deliveryPS = Delivery.builder()
                .name(savePS.getTitle())
                .thumbnail(savePS.getImagePreview())
                .price(savePS.getPrice())
                .originPrice(savePS.getOriginPrice())
                .discountPrice(savePS.getDiscountPrice())
                .discountPercent(savePS.getDiscountPercent())
                .isNew(savePS.isNew())
                .isHot(savePS.isHot())
                .star(savePS.getStar())
                .isFreeShipping(savePS.isDeliveryFree())
                .highlights(savePS.getHighlights())
                .description(savePS.getDescription())
                .soldBy(savePS.getSoldBy())
                .userId(id)
                .category(savePS.getCategory())
                .build();
        return deliveryPS;
    }

    public Delivery update(Long userId,DeliveryRequestDTO.Update updatePS){
        this.name = updatePS.getTitle();
        this.thumbnail = updatePS.getImagePreview();
        this.price = updatePS.getPrice();
        this.originPrice = updatePS.getOriginPrice();
        this.discountPrice = updatePS.getDiscountPrice();
        this.discountPercent = updatePS.getDiscountPercent();
        this.isHot = updatePS.isHot();
        this.isNew = updatePS.isNew();
        this.star = updatePS.getStar();
        this.isFreeShipping = updatePS.isDeliveryFree();
        this.highlights = updatePS.getHighlights();
        this.description = updatePS.getDescription();
        this.soldBy = updatePS.getSoldBy();
        this.userId = userId;
        this.category = updatePS.getCategory();
        return this;
    }
}

```

</details>


<details close>
<summary>DeliveryJPQLRepository.java</summary>

<br>

```java
package com.macro.hjstore.model.deliveryProduct;


import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Repository;

import javax.persistence.EntityManager;
import java.util.List;

@RequiredArgsConstructor
@Repository
public class DeliveryJPQLRepository {
    private final EntityManager em;

    public List<Delivery> findAllByKeyword(String keyword) {
        List<Delivery> deliveryListPS = em.createQuery("select b from Delivery b where b.name like :keyword or b.description like :keyword")
                .setParameter("keyword", "%" + keyword + "%")
                .getResultList();

        return deliveryListPS;
    }
}

```

</details>



***



<details close>
<summary>SoftwareList.jsx</summary>

<br>

```js

import React, { lazy, useEffect, useState } from "react";
import { FontAwesomeIcon } from "@fortawesome/react-fontawesome";
import { faTh, faBars, faPencilSquare } from "@fortawesome/free-solid-svg-icons";
import axios from "../Request/RequestConfig";
import {Link, useNavigate} from "react-router-dom";
import CategoryConfig from "./category/CategoryConfig";
import {Button} from "react-bootstrap";

const Paging = lazy(() => import("../../components/Paging"));
const FilterCategory = lazy(() => import("../../components/filter/SoftwareCategory"));
const FilterPrice = lazy(() => import("../../components/filter/Price"));
const FilterStar = lazy(() => import("../../components/filter/Star"));
const CardServices = lazy(() => import("../../components/card/CardServices"));
const CardProductGrid = lazy(() => import("../../components/card/CardProductGrid"));
const CardProductList = lazy(() => import("../../components/card/CardProductList"));



const ProductListView = () => {
    const [currentProducts, setCurrentProducts] = useState([]);
    const [currentPage, setCurrentPage] = useState(null);
    const [totalPages, setTotalPages] = useState(null);
    const [totalItems, setTotalItems] = useState(0);
    const [view, setView] = useState("list");
    const [category, setCategory] = useState('');
    const navigate = useNavigate();
    const userId = sessionStorage.getItem('userData2');
    const [keyword, setKeyword] = useState('');

    useEffect(() => {
        if(userId==null){
            alert('로그인이 필요합니다.');
            return navigate('/');
        }
        CategoryConfig(category)
            .then((products) => {
                console.log('처음 렌더링');
                setTotalItems(products.length);

                // 현재 페이지를 1로 설정하여 1페이지의 상품들만 보여줌
                setCurrentPage(1);

                // 1페이지의 상품들만 설정
                setCurrentProducts(products.slice(0, 9));
            })
            .catch((error) => {
                console.error("Error occurred while fetching products:", error);
                alert('로그인이 필요합니다.');
                return navigate('/');
            });
        return;
    }, []);


    useEffect(() => {
        CategoryConfig(category)
            .then((products) => {
                console.log('처음 렌더링');
                console.log(products);
                setTotalItems(products.length);

                // 현재 페이지를 1로 설정하여 1페이지의 상품들만 보여줌
                setCurrentPage(1);

                // 1페이지의 상품들만 설정
                setCurrentProducts(products.slice(0, 9));

            })
            .catch((error) => {
                console.error("Error occurred while fetching products:", error);
            });
        return;
    }, [category]);


    const onPageChanged = (page) => {
        CategoryConfig(category)
            .then((products) => {

                console.log(products);
                const { currentPage, totalPages, pageLimit } = page;
                console.log(currentPage, totalPages, pageLimit);
                const offset = (currentPage - 1) * pageLimit;
                console.log(offset);
                const currentProducts = products.slice(offset, offset + pageLimit);
                console.log(currentProducts);

                setCurrentPage(currentPage);
                setCurrentProducts(currentProducts);
                setTotalPages(totalPages);
            })
            .catch((error) => {
                console.error("Error occurred while fetching products:", error);
            });
    };

    const onChangeView = (view) => {
        setView(view);
    };

    const onChangeCategory = (props) => {
        console.log(props);
        setCategory(props);
    }



    const onSearching = (props) => {
        const value = props.target.value;
        console.log(value);
        setKeyword(value);
    }

    const handleSubmit = async (e) => {
        e.preventDefault();
        const accessToken = localStorage.getItem('accessToken');
        const refreshToken = localStorage.getItem('refreshToken');
        try {
            const response = await axios.get(`/auth/software/search?keyword=${keyword}`, {
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${accessToken}`,
                    'RefreshToken': `Bearer ${refreshToken}`,
                },
            });

            if (response.status == 200) {
                const data = await response.data.data;
                console.log(data);
                setCurrentProducts(data); // 검색 결과를 현재 페이지 데이터로 설정
                setTotalItems(data.length); // 총 아이템 개수 설정 (페이징 처리를 위해)

            } else {
                console.error('게시글을 가져오지 못했습니다.');
            }
        } catch (error) {
            console.error('에러발생..', error);
        }
    };

    return (
        <React.Fragment>
            <div
                className="p-5 bg-primary bs-cover"
                style={{
                    backgroundImage: "url(../../images/banner/50-Banner.webp)",
                }}
            >
                <div className="container text-center">
                    <span className="display-5 px-3 bg-white rounded shadow">Software</span>
                </div>
            </div>
            <br />

            <div className="container-fluid mb-3">
                <div className="row">
                    <div className="col-md-3">
                        <div style={{display: 'flex', marginBottom: '20px'}}>
                            <input className='col-7' type="text" placeholder="Search" name="search" onChange={onSearching}/>
                            <Button className='col-5' onClick={handleSubmit} style={{marginLeft: '0.5em'}}>Search</Button>
                        </div>
                        <FilterCategory
                            onChangeCategory={onChangeCategory}
                        />
                        <CardServices />
                    </div>

                    <div className="col-md-9">
                        <div className="row">
                            <div className="col-7">
                <span className="align-middle fw-bold">
                    results <span className="text">{totalItems}</span>
                </span>
                            </div>

                            <div className="col-5 d-flex justify-content-end">
                                <Link to="/posting" style={{ marginRight: '0.5em',marginTop:'5px' }}>
                                    <button aria-label="Grid" style={{ border: 'none', cursor: 'pointer' }}>
                                        <FontAwesomeIcon style={{scale:'150%'}} icon={faPencilSquare} />
                                    </button>
                                </Link>
                                <select className="form-select mw-180 float-start" aria-label="Default select">
                                    <option value={1}>Most Popular</option>
                                    <option value={2}>Latest items</option>
                                    <option value={3}>준비중..</option>
                                </select>
                                <div className="btn-group ms-3" role="group">
                                    <button
                                        aria-label="Grid"
                                        type="button"
                                        onClick={() => onChangeView("grid")}
                                        className={`btn ${view === "grid" ? "btn-primary" : "btn-outline-primary"}`}
                                    >
                                        <FontAwesomeIcon icon={faTh} />
                                    </button>
                                    <button
                                        aria-label="List"
                                        type="button"
                                        onClick={() => onChangeView("list")}
                                        className={`btn ${view === "list" ? "btn-primary" : "btn-outline-primary"}`}
                                    >
                                        <FontAwesomeIcon icon={faBars} />
                                    </button>
                                </div>
                            </div>
                        </div>
                        <hr />
                        <div className="row g-3">
                            {view === "grid" &&
                                currentProducts.map((product, idx) => {
                                    return (
                                        <div key={idx} className="col-md-4">
                                            <CardProductGrid data={product} />
                                        </div>
                                    );
                                })}
                            {view === "list" &&
                                currentProducts.map((product, idx) => {
                                    return (
                                        <div key={idx} className="col-md-12">
                                            <CardProductList data={product} />
                                        </div>
                                    );
                                })}
                        </div>
                        <hr />
                        <Paging
                            totalRecords={totalItems}
                            pageLimit={9}
                            pageNeighbours={3}
                            onPageChanged={onPageChanged}
                            sizing=""
                            alignment="justify-content-center"
                        />
                    </div>
                </div>
            </div>
        </React.Fragment>
    );
};

export default ProductListView;



```

</details>



<details close>
<summary>DeliveryList.jsx</summary>

<br>

```js
import React, { lazy, useEffect, useState } from "react";
import { FontAwesomeIcon } from "@fortawesome/react-fontawesome";
import { faTh, faBars, faPencilSquare } from "@fortawesome/free-solid-svg-icons";
import axios from "../Request/RequestConfig";
import { Link } from "react-router-dom";
import DeliveryCategoryConfig from "./category/DeliveryCategoryConfig";

const Paging = lazy(() => import("../../components/Paging"));
const FilterCategory = lazy(() => import("../../components/filter/DeliveryCategory"));
const FilterPrice = lazy(() => import("../../components/filter/Price"));
const FilterStar = lazy(() => import("../../components/filter/Star"));
const CardServices = lazy(() => import("../../components/card/CardServices"));
const CardProductGrid = lazy(() => import("../../components/card/CardProductGrid"));
const CardProductList = lazy(() => import("../../components/card/CardProductList"));



const ProductListView = () => {
    const [currentProducts, setCurrentProducts] = useState([]);
    const [currentPage, setCurrentPage] = useState(null);
    const [totalPages, setTotalPages] = useState(null);
    const [totalItems, setTotalItems] = useState(0);
    const [view, setView] = useState("list");
    const [category, setCategory] = useState('');

    useEffect(() => {
        DeliveryCategoryConfig(category)
            .then((products) => {
                // 상품들의 총 개수 설정
                setTotalItems(products.length);

                // 현재 페이지를 1로 설정하여 1페이지의 상품들만 보여줌
                setCurrentPage(1);

                // 1페이지의 상품들만 설정
                setCurrentProducts(products.slice(0, 9));
            })
            .catch((error) => {
                console.error("Error occurred while fetching products:", error);
            });
    }, []);


    useEffect(() => {
        DeliveryCategoryConfig(category)
            .then((products) => {
                console.log('처음 렌더링');
                console.log(products);
                setTotalItems(products.length);

                // 현재 페이지를 1로 설정하여 1페이지의 상품들만 보여줌
                setCurrentPage(1);

                // 1페이지의 상품들만 설정
                setCurrentProducts(products.slice(0, 9));

            })
            .catch((error) => {
                console.error("Error occurred while fetching products:", error);
            });
            return;
    }, [category]);


    const onPageChanged = (page) => {
        DeliveryCategoryConfig(category)
            .then((products) => {
                const { currentPage, totalPages, pageLimit } = page;
                const offset = (currentPage - 1) * pageLimit;
                const currentProducts = products.slice(offset, offset + pageLimit);

                setCurrentPage(currentPage);
                setCurrentProducts(currentProducts);
                setTotalPages(totalPages);
            })
            .catch((error) => {
                console.error("Error occurred while fetching products:", error);
            });
    };

    const onChangeView = (view) => {
        setView(view);
    };

    const onChangeCategory = (props) => {
        console.log(props);
        setCategory(props);
    }

    return (
        <React.Fragment>
            <div
                className="p-5 bg-primary bs-cover"
                style={{
                    backgroundImage: "url(../../images/banner/50-Banner.webp)",
                }}
            >
                <div className="container text-center">
                    <span className="display-5 px-3 bg-white rounded shadow">Delivery Product</span>
                </div>
            </div>
            <br />

            <div className="container-fluid mb-3">
                <div className="row">
                    <div className="col-md-3">
                        <FilterCategory
                            onChangeCategory={onChangeCategory}
                        />
                        <CardServices />
                    </div>
                    <div className="col-md-9">
                        <div className="row">
                            <div className="col-7">
                <span className="align-middle fw-bold">
                  results {totalItems}
                </span>
                            </div>

                            <div className="col-5 d-flex justify-content-end">
                                <Link to="/deliveryPosting" style={{ marginRight: '0.5em',marginTop:'5px' }}>
                                    <button aria-label="Grid" style={{ border: 'none', cursor: 'pointer' }}>
                                        <FontAwesomeIcon style={{scale:'150%'}} icon={faPencilSquare} />
                                    </button>
                                </Link>
                                <select className="form-select mw-180 float-start" aria-label="Default select">
                                    <option value={1}>Most Popular</option>
                                    <option value={2}>Latest items</option>
                                    <option value={3}>준비중..</option>
                                </select>
                                <div className="btn-group ms-3" role="group">
                                    <button
                                        aria-label="Grid"
                                        type="button"
                                        onClick={() => onChangeView("grid")}
                                        className={`btn ${view === "grid" ? "btn-primary" : "btn-outline-primary"}`}
                                    >
                                        <FontAwesomeIcon icon={faTh} />
                                    </button>
                                    <button
                                        aria-label="List"
                                        type="button"
                                        onClick={() => onChangeView("list")}
                                        className={`btn ${view === "list" ? "btn-primary" : "btn-outline-primary"}`}
                                    >
                                        <FontAwesomeIcon icon={faBars} />
                                    </button>
                                </div>
                            </div>
                        </div>
                        <hr />
                        <div className="row g-3">
                            {view === "grid" &&
                                currentProducts.map((product, idx) => {
                                    return (
                                        <div key={idx} className="col-md-4">
                                            <CardProductGrid data={product} />
                                        </div>
                                    );
                                })}
                            {view === "list" &&
                                currentProducts.map((product, idx) => {
                                    return (
                                        <div key={idx} className="col-md-12">
                                            <CardProductList data={product} />
                                        </div>
                                    );
                                })}
                        </div>
                        <hr />

                        <Paging
                            totalRecords={totalItems}
                            pageLimit={9}
                            pageNeighbours={3}
                            onPageChanged={onPageChanged}
                            sizing=""
                            alignment="justify-content-center"
                        />
                    </div>
                </div>
            </div>
        </React.Fragment>
    );
};

export default ProductListView;

```

</details>


***
### 📷View
<details close>
<summary>Image</summary>

<br>

![2023-08-10 23 26 21](https://github.com/gamjagogi/hjStore/assets/110292164/2dc64a85-489e-460a-852a-6bbf30d67f59)

![2023-08-10 23 27 01](https://github.com/gamjagogi/hjStore/assets/110292164/ed85fbc0-c2bf-4d48-9c49-5ba315f718dc)

![2023-08-10 23 34 21](https://github.com/gamjagogi/hjStore/assets/110292164/394664f7-cafe-45c9-a444-f56de8dc6c4d)

</details>