# 📌SellerPage

### ✔️판매자 페이지
- SellerPage 카테고리는 ROLE_MANAGER권한 유저로 로그인 시, 보이게 설정
- 본인이 판매 중인, Delivery 상품 리스트 최신 순으로 정렬
- 해당 페이지에서, 수정, 삭제 (CRUD) 가능
- 주문 내역 버튼 클릭시, 현재 요청받은 주문 확인 (상품 품목, 갯수, 고객 성함, 전화번호, 주소, 주문서ID, 주문 상태)
- 주문 상태 변경 (배송중 -> 취소 완료), (배송중 -> 배송 완료) 처리 시, 해당 버튼 disable처리
 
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
<summary>SellerController.java</summary>

<br>

```java
package com.macro.hjstore.controller;

import com.macro.hjstore.core.auth.session.MyUserDetails;
import com.macro.hjstore.dto.ResponseDTO;
import com.macro.hjstore.dto.pay.OrderDTO;
import com.macro.hjstore.dto.seller.SellerDTO;
import com.macro.hjstore.model.seller.Seller;
import com.macro.hjstore.service.SellerService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.validation.Errors;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.stream.Collectors;

@RequiredArgsConstructor
@RestController
public class SellerController {

    private final SellerService sellerService;


    @GetMapping("/manager/progressOrders/{id}")
    public ResponseEntity<?> sellersOrders(@PathVariable("id") Long id, @AuthenticationPrincipal MyUserDetails userDetails){
        if (userDetails.getUser().getId() == id) {
            // Errors errors 는 @RequestBody 뒤에 붙어야한다.
            try {

                List<Seller> sellerListPS = sellerService.판매자아이디로주문서찾기(id);

                List<SellerDTO.ResponseOrders>responseOrders = sellerListPS.stream().map(seller -> new SellerDTO.ResponseOrders(seller)).collect(Collectors.toList());
           ;
                ResponseDTO<?>responseDTO = new ResponseDTO<>(responseOrders);
                return ResponseEntity.ok().body(responseDTO);
            }catch (Exception e){
                return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
            }

        } else {
            return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
        }
    }

    @PostMapping("/manager/cancelOrder/{id}")
    public ResponseEntity<?> cancelOrder(@PathVariable("id") Long id, @RequestBody OrderDTO.DeleteOrder deleteOrder
            , @AuthenticationPrincipal MyUserDetails userDetails, Errors errors) {
        if (userDetails.getUser().getId() == id) {
            String orderCode = deleteOrder.getOrderId();

            System.out.println("주문id: "+orderCode);
            sellerService.주문취소완료처리(orderCode);
            ResponseDTO responseDTO = new ResponseDTO<>();
            return ResponseEntity.ok().body(responseDTO);
        } else {
            System.out.println(errors);
            return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
        }
    }

    @PostMapping("/manager/deliveryComplite/{id}")
    public ResponseEntity<?> deliveryComplite(@PathVariable("id") Long id, @RequestBody OrderDTO.DeleteOrder deleteOrder
            , @AuthenticationPrincipal MyUserDetails userDetails, Errors errors) {
        if (userDetails.getUser().getId() == id) {
            String orderCode = deleteOrder.getOrderId();

            System.out.println("주문id: "+orderCode);
            sellerService.주문배달완료처리(orderCode);
            ResponseDTO responseDTO = new ResponseDTO<>();
            return ResponseEntity.ok().body(responseDTO);
        } else {
            System.out.println(errors);
            return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
        }
    }
}


```

</details>


<details close>
<summary>SellerService.java</summary>

<br>

```java
package com.macro.hjstore.service;

import com.macro.hjstore.core.annotation.MyLog;
import com.macro.hjstore.core.exception.Exception404;
import com.macro.hjstore.model.cart.Cart;
import com.macro.hjstore.model.order.Order;
import com.macro.hjstore.model.order.OrderRepository;
import com.macro.hjstore.model.order.OrderStatus;
import com.macro.hjstore.model.seller.Seller;
import com.macro.hjstore.model.seller.SellerRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.stream.Collectors;

@RequiredArgsConstructor
@Service
public class SellerService {

    private final SellerRepository sellerRepository;

    private final OrderRepository orderRepository;

    @MyLog
    @Transactional
    public void 모든주문내역에추가(Cart cart, Order order){
        List<Seller>orderList = cart.orderList(order);
        sellerRepository.saveAll(orderList);
    }

    @MyLog
    @Transactional
    public List<Seller> 판매자아이디로주문서찾기(Long id){

         List<Seller>sellerList = sellerRepository.findBySellerId(id);
         sellerList.stream().map(seller -> {
             Order orderPS = orderRepository.findByOrderId(seller.getOrderCode())
                     .orElseThrow(() -> new Exception404("주문ID로 주문서를 찾을 수 없습니다."));
             seller.setState(orderPS.isState());
             seller.setStatus(orderPS.getStatus());
             return seller;
         }).collect(Collectors.toList());
        return sellerList;
    }

    @MyLog
    public void 주문취소완료처리(String orderCode){

        System.out.println("주문서찾기직전!");
        Order orderPS = orderRepository.findByOrderId(orderCode)
                .orElseThrow(()-> new Exception404("해당 주문목록을 찾을 수 없습니다."));
        orderPS.setStatus(OrderStatus.CANCELLATION_COMPLETED);
        orderRepository.save(orderPS);
    }

    @MyLog
    public void 주문배달완료처리(String orderCode){

        System.out.println("주문서찾기직전!");
        Order orderPS = orderRepository.findByOrderId(orderCode)
                .orElseThrow(()-> new Exception404("해당 주문목록을 찾을 수 없습니다."));
        orderPS.setStatus(OrderStatus.DELIVERY_COMPLETED);
        orderRepository.save(orderPS);
    }
}


```

</details>


<details close>
<summary>SellerDTO.java</summary>

<br>

```java
package com.macro.hjstore.dto.seller;

import com.macro.hjstore.model.order.OrderStatus;
import com.macro.hjstore.model.seller.Seller;
import lombok.Getter;
import lombok.NoArgsConstructor;

public class SellerDTO {

    @Getter
    public static class ResponseOrders{
        private Long id;

        private Long sellerUserId;

        private Integer count;

        private String productName;

        private String option;

        private Integer productTotalPrice;

        private String receiveAddress;

        private String customerEmail;

        private String customerTel;

        private String orderCode;

        private boolean state;

        private OrderStatus status;

        public ResponseOrders(Seller seller) {
            this.id = seller.getId();
            this.sellerUserId = seller.getSellerUserId();
            this.count = seller.getCount();
            this.productName = seller.getProductName();
            this.option = seller.getOption();
            this.productTotalPrice = seller.getProductTotalPrice();
            this.receiveAddress = seller.getReceiveAddress();
            this.customerEmail = seller.getCustomerEmail();
            this.customerTel = seller.getCustomerTel();
            this.orderCode = seller.getOrderCode();
            this.state = seller.isState();
            this.status = seller.getStatus();
        }
    }
}


```

</details>


<details close>
<summary>Seller.java</summary>

<br>

```java
package com.macro.hjstore.model.seller;

import com.macro.hjstore.model.order.OrderStatus;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;

import javax.persistence.*;
import javax.persistence.criteria.CriteriaBuilder;
import java.time.LocalDateTime;


@NoArgsConstructor
@Getter
@Entity
@Table(name = "seller_tb")
public class Seller {

    @Id
    @Column(name ="seller_id")
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Long sellerUserId;

    private Integer count;

    private String productName;

    private String option;

    private Integer productTotalPrice;

    private String receiveAddress;

    private String customerEmail;

    private String customerTel;

    private String orderCode;

    private boolean state;

    private OrderStatus status;

    private LocalDateTime createdAt;

    @PrePersist
    protected void onCreate(){
        this.createdAt = LocalDateTime.now();
    }

    public void setState(boolean state){
        this.state = state;
    }

    public void setStatus(OrderStatus status){
        this.status = status;
    }

    @Builder
    public Seller(Long sellerUserId, Integer count, Integer productTotalPrice,boolean state,String receiveAddress,String customerEmail,String customerTel, String orderCode,String productName, String option) {
        this.sellerUserId = sellerUserId;
        this.count = count;
        this.productTotalPrice = productTotalPrice;
        this.state = state;
        this.receiveAddress = receiveAddress;
        this.customerEmail = customerEmail;
        this.customerTel = customerTel;
        this.orderCode = orderCode;
        this.productName = productName;
    }
}


```

</details>


<details close>
<summary>SellerRepository.java</summary>

<br>

```java
package com.macro.hjstore.model.seller;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.List;
import java.util.Optional;

public interface SellerRepository extends JpaRepository<Seller,Long> {

    @Query("select s from Seller s where s.sellerUserId =:sellerUserId order by s.id desc")
    List<Seller> findBySellerId(@Param("sellerUserId") Long sellerUserId);
}


```

</details>



***


<details close>
<summary>SellerPage.jsx</summary>

<br>

```js
import React, { lazy, useEffect, useState } from "react";
import { FontAwesomeIcon } from "@fortawesome/react-fontawesome";
import { faTh, faBars, faPencilSquare } from "@fortawesome/free-solid-svg-icons";
import axios from "../Request/RequestConfig";
import {Link, useNavigate} from "react-router-dom";
import Button from 'react-bootstrap/Button';

const Paging = lazy(() => import("../../components/Paging"));
const CardProductListForSeller = lazy(() => import("./CardProductListForSeller"));
const CardProductGridForSeller = lazy(() => import("./CardProductGridForSeller"))



const SellingPage = () => {
    const navigate = useNavigate();
    const [sellingList, setSellingList ] = useState([]);
    const [currentProducts, setCurrentProducts] = useState([]);
    const [currentPage, setCurrentPage] = useState(null);
    const [totalPages, setTotalPages] = useState(null);
    const [totalItems, setTotalItems] = useState(0);
    const [view, setView] = useState("list");

    useEffect(()=>{
        onSellingPage();
    },[])



    const onSellingPage = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const id = sessionStorage.getItem('userData2'); // 현재 로그인중인 userId
            console.log(id);

            if (accessToken && refreshToken) {
                const response = await axios.get(`/manager/products/${id}`, {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    const data = await response.data.data;
                    console.log(data);
                    setTotalItems(data.length);
                    setCurrentPage(1);
                    setCurrentProducts(data.slice(0,9));
                    setSellingList(data);

                } else {
                    console.error('장바구니를 가져오는대 실패했습니다.');
                }
            } else {
                console.error('인증되지 않은 사용자가 접근하려 합니다.');
            }
        } catch (error) {
            console.error('에러발생..', error);
        }
    };





    const onPageChanged = (page) => {

                const { currentPage, totalPages, pageLimit } = page;
                const offset = (currentPage - 1) * pageLimit;
                const currentProducts = sellingList.slice(offset, offset + pageLimit);

                setCurrentPage(currentPage);
                setCurrentProducts(currentProducts);
                setTotalPages(totalPages);
    };

    const onChangeView = (view) => {
        setView(view);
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
                    <span className="display-5 px-3 bg-white rounded shadow">Selling Product</span>
                </div>
            </div>
            <br />

            <div className="container-fluid mb-3">
                <div className="row">
                    <div className="col-md-3" >
                        <Button href="/selling/orders">주문 내역</Button>
                    </div>
                    <div className="col-md-12">
                        <div className="row">
                            <div className="col-7">
                <span className="align-middle fw-bold" style={{marginLeft:"100px"}}>
                  판매중인 상품 : results {totalItems}
                </span>
                            </div>

                            <div className="col-5 d-flex justify-content-end">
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
                                            <CardProductGridForSeller data={product} />
                                        </div>
                                    );
                                })}
                            {view === "list" &&
                                currentProducts.map((product, idx) => {
                                    return (
                                        <div key={idx} className="col-md-12">
                                            <CardProductListForSeller data={product} />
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

export default SellingPage;


```

</details>


<details close>
<summary>SellingProductFix.jsx</summary>

<br>

```js
import React, { useState, useEffect, lazy } from "react";
import FrontContent from "../../components/posting/FrontContent";
import ContentForm from "../../components/posting/ContentForm";
import { v4 as uuidv4 } from "uuid";
import AWS from "aws-sdk";
import axios from "../Request/RequestConfig";
import {useNavigate, useSearchParams} from "react-router-dom";
import DeliveryDescription from "../../components/posting/DeliveryDescription";
import DeliverySoldByAndCategoryConfig from "../../components/posting/DeliverySoldByAndCategoryConfig";
import {Button} from "react-bootstrap";

const SettingForm = lazy(() => import("../../components/account/SettingForm"));
const PriceConfig = lazy(() => import("../../components/posting/PriceConfig"));

const SellingProductFix = () => {
    const [searchParams] = useSearchParams();


    const [state, setState] = useState({
        productId: searchParams.get("id"),
        imagePreview: searchParams.get("thumbnail"),
        isDeleting: false,
        title: searchParams.get("name"),
        highlights: searchParams.get("highlights"),
        description: searchParams.get("description"),
        loginError: "",
        deliveryFree: searchParams.get("freeShipping"),
        isNew: searchParams.get("isNew"),
        isHot: searchParams.get("isHot"),
        star: searchParams.get("star"),
        price: searchParams.get("price"),
        originPrice: searchParams.get("originPrice"),
        discountPrice: searchParams.get("discountPrice"),
        discountPercent: searchParams.get("discountPercent"),
        soldBy: searchParams.get("soldBy"),
        category: searchParams.get("category")?searchParams.get("category"):"All"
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
            productId
        } = state;

        console.log(productId);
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
            category,
            productId
        };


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
                .post(`/manager/delivery/update/${id}`, JSON.stringify(requestData), {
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
                        alert("글 수정 완료");

                        navigate("/selling");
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
        if (highlights) {
            const parser = new DOMParser();
            const doc = parser.parseFromString(highlights, "text/html");
            const plainText = doc.body.textContent;
            console.log(plainText);
            //setFixHighlights(plainText);
            setState((prevState) => ({ ...prevState, highlights: plainText }));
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
            setState((prevState) => ({ ...prevState, price: price }));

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

    const onClickBack = () => {
        navigate(`/selling`);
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
                        name={state.soldBy}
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
                <Button onClick={onClickBack}>취소</Button>
            </div>
        </div>
    );
};

export default SellingProductFix;


```

</details>


<details close>
<summary>CardProductListForSeller.jsx</summary>

<br>

```js
import React, {useState} from "react";
import {Link, useNavigate} from "react-router-dom";
import { ReactComponent as IconStarFill } from "bootstrap-icons/icons/star-fill.svg";
import { ReactComponent as IconTruckFill } from "bootstrap-icons/icons/truck.svg";
import axios from "../Request/RequestConfig";

const CardProductListForSeller = (props) => {
  const [loginError, setLoginError] = useState('');
  const product = props.data;
  console.log(product);
  const navigate = useNavigate();

  //----------------------
  const id = product.id;
  const category = product.category;
  const description = product.description;
  const discountPercent = product.discountPercent;
  const discountPrice = product.discountPrice;
  const freeShipping = product.freeShipping==true?product.freeShipping:false;
  const isHot = product.hot==true?product.hot:false;
  const name = product.name;
  const isNew = product.new==true?product.new:false;
  const originPrice = product.originPrice?product.originPrice:0;
  const price = product.price;
  const soldBy = product.soldBy;
  const star = product.star;
  const thumbnail = product.thumbnail;
  const highlights = product.highlights;
  const boardUserId = product.userId;
  //---------------------

  const parser = new DOMParser();
  const doc = parser.parseFromString(product.description, "text/html");
  console.log(doc);


  const plainText = doc.body.textContent;
  console.log(plainText);

  const onFixProduct = () => {

    navigate(`/selling/${product.id}?id=${id}&category=${category}&description=${description}&discountPercent=${discountPercent}&discountPrice=${discountPrice}&freeShipping=${freeShipping}&isHot=${isHot}&isNew=${isNew}&name=${name}&originPrice=${originPrice}&price=${price}&soldBy=${soldBy}&star=${star}&thumbnail=${thumbnail}&highlights=${highlights}`);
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
        const response = await axios.post(`/auth/delivery/delete/${id}/${userId}`,JSON.stringify(""),{
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${accessToken}`,
            'RefreshToken': `Bearer ${refreshToken}`,
          }
        });

        if (response.status == 200) {
          // 응답 성공 시 처리할 작업
          alert('삭제 성공');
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
      }else {
        setLoginError('인증 권한을 가진 유저만 접근 가능합니다.'); // 로그인되지 않은 경우 처리
      }
    } catch (error) {
      console.error("에러발생", error);
    }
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
            <span className="fw-bold h5">${product.price}</span>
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
          {product.isFreeShipping && (
            <p className="text-success small mb-2">
              <IconTruckFill /> Free shipping
            </p>
          )}

          <div className="btn-group d-flex" role="group" style={{width : '100%'}}>
            <button
              type="button"
              className="btn btn-sm btn-outline-secondary"
              title="Add to wishlist"
              onClick={onFixProduct}
            >
              <span>수정하기</span>
            </button>
            <button
                type="button"
                className="btn btn-sm btn-outline-secondary"
                title="Add to wishlist"
                onClick={handleDelete}
            >
              <span style={{color:'red'}}>삭제하기</span>
            </button>
          </div>
            <br />

            <div className="mb-2">
              <span className="fw-bold h9">Category : {product.category}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};

export default React.memo(CardProductListForSeller);


```

</details>


<details close>
<summary>CardProductGridForSeller.jsx</summary>

<br>

```js
import React, {useState} from "react";
import {Link, useNavigate} from "react-router-dom";
import { ReactComponent as IconStarFill } from "bootstrap-icons/icons/star-fill.svg";
import axios from "../Request/RequestConfig";


const CardProductGridForSeller = (props) => {
  const [loginError, setLoginError] = useState('');
  const navigate = useNavigate();
  const product = props.data;
  //----------------------
  const id = product.id;
  const category = product.category;
  const description = product.description;
  const discountPercentage = product.discountPercentage;
  const discountPrice = product.discountPrice;
  const freeShipping = product.isFreeShipping?true:false;
  const isHot = product.hot?true:false;
  const name = product.name;
  const isNew = product.new?true:false;
  const originPrice = product.originPrice?product.originPrice:0;
  const price = product.price;
  const soldBy = product.soldBy;
  const star = product.star;
  const thumbnail = product.thumbnail;
  const highlights = product.highlights;
  const boardUserId = product.userId;

  //---------------------
  const parser = new DOMParser();
  const doc = parser.parseFromString(product.description, "text/html");
  console.log(doc);
  console.log(product.id);

  const plainText = doc.body.textContent;
  console.log(plainText);

  const onFixProduct = () => {

    navigate(`/selling/${product.id}?id=${id}&category=${category}&description=${description}&discountPercentage=${discountPercentage}&discountPrice=${discountPrice}&freeShipping=${freeShipping}&isHot=${isHot}&isNew=${isNew}&name=${name}&originPrice=${originPrice}&price=${price}&soldBy=${soldBy}&star=${star}&thumbnail=${thumbnail}&highlights=${highlights}`);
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
        const response = await axios.post(`/auth/delivery/delete/${id}/${userId}`,JSON.stringify(""),{
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${accessToken}`,
            'RefreshToken': `Bearer ${refreshToken}`,
          }
        });

        if (response.status == 200) {
          // 응답 성공 시 처리할 작업
          alert('삭제 성공');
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
      }else {
        setLoginError('인증 권한을 가진 유저만 접근 가능합니다.'); // 로그인되지 않은 경우 처리
      }
    } catch (error) {
      console.error("에러발생", error);
    }
  }

  return (
    <div className="card">
      <img src={product.thumbnail} className="card-img-top" alt="..." />
      {product.isNew && (
        <span className="badge bg-success position-absolute mt-2 ms-2">
          New
        </span>
      )}
      {product.isHot && (
        <span className="badge bg-danger position-absolute r-0 mt-2 me-2">
          Hot
        </span>
      )}

      <div className="card-body">
        <h6 className="card-subtitle mb-2">
          <Link to={product.link + product.id} className="text-decoration-none">
            {product.name}
          </Link>
        </h6>
        <div className="my-2">
          <span className="fw-bold h5">${product.price}원</span>
          {product.originPrice > 0 && (
            <del className="small text-muted ms-2">${product.originPrice}원</del>
          )}
          <span className="ms-2">
            {Array.from({ length: product.star }, (_, key) => (
              <IconStarFill className="text-warning me-1" key={key} />
            ))}
          </span>
        </div>
        <div className="my-2">
          <span className="fw-bold h9">Category : {product.category}</span>
        </div>
        <div className="btn-group  d-flex" role="group">
          <button
              type="button"
              className="btn btn-sm btn-outline-secondary"
              title="Add to wishlist"
              onClick={onFixProduct}
          >
            <span>수정하기</span>
          </button>
          <button
              type="button"
              className="btn btn-sm btn-outline-secondary"
              title="Add to wishlist"
              onClick={handleDelete}
          >
            <span style={{color:'red'}}>삭제하기</span>
          </button>
        </div>
      </div>
    </div>
  );
};

export default CardProductGridForSeller;


```

</details>




***


<details close>
<summary>OrderSheetForSeller.jsx</summary>

<br>

```js
import React, {lazy, useEffect, useState} from "react";
import { Link } from "react-router-dom";
import OrderSheetDataForSeller from "./OrderSheetDataForSeller";
import { ReactComponent as IconChevronRight } from "bootstrap-icons/icons/chevron-right.svg";
import { ReactComponent as IconChevronLeft } from "bootstrap-icons/icons/chevron-left.svg";
import { ReactComponent as IconTruck } from "bootstrap-icons/icons/truck.svg";
import axios from "../Request/RequestConfig";
import {useNavigate} from "react-router-dom";


const OrderSheetForSeller = () => {
    const navigate = useNavigate();
    const [orderList, setOrderList ] = useState([]);

    useEffect(()=>{
        onOrderSheetPage();
    },[])


    const onOrderSheetPage = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const id = sessionStorage.getItem('userData2'); // 현재 로그인중인 userId
            console.log(id);

            if (accessToken && refreshToken) {
                const response = await axios.get(`/manager/progressOrders/${id}`, {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    const data = await response.data.data;
                    console.log(data);

                    setOrderList(data);

                } else {
                    console.error('판매상품이 존재하지않습니다..');
                }
            } else {
                console.error('인증되지 않은 사용자가 접근하려 합니다.');
            }
        } catch (error) {
            console.error('에러발생..', error);
        }
    };

    const handleCancelComplite = async (props) => {
        const orderId = props;
        console.log(orderId);

        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const id = sessionStorage.getItem('userData2');

            if (accessToken && refreshToken) {
                const response = await axios.post(`/manager/cancelOrder/${id}`,JSON.stringify(orderId) ,{
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    console.log('주문목록 삭제 완료')
                    console.log(response.data);
                    alert('상품이 취소완료 처리되었습니다.');
                    window.location.reload();
                }
            } else {
                console.error('인증되지 않은 사용자가 접근하려 합니다.');
                throw new Error('인증되지 않은 사용자가 접근하려 합니다.');
            }
        } catch (error) {
            console.error('에러발생..', error);
            alert('에러발생, 잠시 후 다시 진행해 주세요.');
            navigate('/');
        }
    }

    const handleDeliveryComplite = async (props) => {
        const orderId = props;
        console.log(orderId);

        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const id = sessionStorage.getItem('userData2');

            if (accessToken && refreshToken) {
                const response = await axios.post(`/manager/deliveryComplite/${id}`,JSON.stringify(orderId) ,{
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    console.log('주문목록 삭제 완료')
                    console.log(response.data);
                    alert('상품이 배송완료 처리했습니다.');
                    window.location.reload();
                }
            } else {
                console.error('인증되지 않은 사용자가 접근하려 합니다.');
                throw new Error('인증되지 않은 사용자가 접근하려 합니다.');
            }
        } catch (error) {
            console.error('에러발생..', error);
            alert('에러발생, 잠시 후 다시 진행해 주세요.');
            navigate('/');
        }
    }

    return (
        <React.Fragment>
            <div className="bg-secondary border-top p-4 text-white mb-3">
                <h1 className="display-6 text-center">OrderSheet For Seller</h1>
            </div>
            <div className="container mb-3">
                <div className="row">
                    <div className="col-md-12">
                        <div className="card">
                            <div className="table-responsive" >
                                <table className="table table-borderless">
                                    <thead className="text-muted">
                                    <tr className="small text-uppercase">
                                        <th scope="col" width={120}>Product</th>
                                        <th scope="col">Address</th>
                                        <th scope="col" width={120}>
                                            user
                                        </th>
                                        <th scope="col" width={150}>
                                            Price
                                        </th>
                                        <th scope="col" width={130}>state</th>
                                        <th scope="col" width={130} style={{fontSize:'11px'}}>취소완료/배송완료</th>
                                    </tr>
                                    </thead>
                                    {orderList.map((order, idx) => {
                                        return (
                                            <tbody key={idx}>
                                            <OrderSheetDataForSeller
                                                order={order}
                                                handleCancelComplite={handleCancelComplite}
                                                handleDeliveryComplite={handleDeliveryComplite}
                                            />
                                            </tbody>
                                        )
                                    })}
                                </table>
                            </div>
                            <div className="card-footer">
                                <Link to="/" className="btn btn-secondary">
                                    <IconChevronLeft className="i-va" /> Continue shopping
                                </Link>
                            </div>
                        </div>
                        <div className="alert alert-success mt-3">
                            <p className="m-0">
                                <IconTruck className="i-va me-2" /> Free Delivery within 1-2
                                weeks
                            </p>
                        </div>
                    </div>
                </div>
            </div>
        </React.Fragment>
    );
}

export default OrderSheetForSeller;

```

</details>


<details close>
<summary>OrderSheetDataForSeller.jsx</summary>

<br>

```js
import React, {useEffect, useState} from "react";
import {ReactComponent as IconTrash} from "bootstrap-icons/icons/trash.svg";
import {ReactComponent as IconTruck} from "bootstrap-icons/icons/truck.svg";
import {ReactComponent as IconBagXFill} from "bootstrap-icons/icons/bag-x-fill.svg";


const OrderSheetData = (props) => {

    const {order, handleCancelComplite,handleDeliveryComplite} = props;


    console.log("주문목록 진입");
    let status;
    console.log(order.status);
    if(order.status=="SHIPPING_IN_PROGRESS"){
        status = "배송 중";
    }else if(order.status=="CANCELLATION_PROCESSING"){
        status = "취소 요청";
    }else if(order.status=="DELIVERY_COMPLETED"){
        status = "배송 완료"
    }else if(order.status=="CANCELLATION_COMPLETED"){
        status = "취소 완료";
    }


    const onClickCancelComplite = async () => {
        handleCancelComplite(order.orderCode);
    }

    const onClickDeliveryComplite = async () => {
        handleDeliveryComplite(order.orderCode);
    }


    return (
        <tr>
            <td>
                <div className="row">
                    <small className="d-block text-muted">
                        {order.orderCode}
                    </small>
                </div>
                <small className="d-block text-muted" style={{fontWeight: 'bold'}}>
                    {order.productName}
                </small>
            </td>
            <td>
                <div className="row">
                    <small className="d-block text-muted">
                        {order.receiveAddress}
                    </small>
                </div>
            </td>
            <td>
                <div className="row">
                    <small className="d-block text-muted">
                        {order.customerEmail}
                    </small>
                    <small className="d-block text-muted">
                        Tel:{order.customerTel}
                    </small>
                </div>
            </td>
            <td>
                <div className="row">
                    <small className="d-block text-muted">
                        <var className="price">{order.productTotalPrice}원</var>
                        <var className="price">{order.count}개</var>
                    </small>
                </div>
            </td>
            <tb>
                <div className="row" style={{marginTop:"-10px"}}>
                    <small className="d-block text-muted">
                        {status}
                    </small>
                </div>
            </tb>
            <td>
                {order.status=="DELIVERY_COMPLETED"|order.status=="CANCELLATION_COMPLETED"?
                    (<div className="row">
                    <button className="btn btn-sm btn-outline-danger" disabled
                            style={{width:"50px", marginRight:'5px'}} onClick={onClickCancelComplite}>
                        <IconBagXFill className="i-va"/>
                    </button>
                    <button className="btn btn-sm btn-outline-success" disabled
                            style={{width:"50px"}} onClick={onClickDeliveryComplite}>
                        <IconTruck className="i-va"/>
                    </button>
                </div>):
                    (<div className="row">
                        <button className="btn btn-sm btn-outline-danger"
                                style={{width:"50px", marginRight:'5px'}} onClick={onClickCancelComplite}>
                            <IconBagXFill className="i-va"/>
                        </button>
                        <button className="btn btn-sm btn-outline-success"
                                style={{width:"50px"}} onClick={onClickDeliveryComplite}>
                            <IconTruck className="i-va"/>
                        </button>
                    </div>)}
            </td>
        </tr>
    )
}
export default OrderSheetData;

```

</details>





***
### 📷View

<details close>
<summary>Image</summary>

<br>

![2023-08-11 15 44 09](https://github.com/gamjagogi/hjStore/assets/110292164/fe22cab9-5bf5-4da4-a841-30d9bea56180)

![2023-08-11 16 00 38](https://github.com/gamjagogi/hjStore/assets/110292164/ea1c67c3-15ff-49db-a770-e954e06bc72e)

</details>