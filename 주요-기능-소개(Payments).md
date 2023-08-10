# 📌Payments

### ✔️결제 페이지
- Purchase 페이지에서, 주문자명, 전화번호, 주소 입력
- Purchase 페이지에서 결제 버튼을 누르면, 서버에 주문 정보를 가지고 post요청, OrderSheet객체 생성 (uuid로 OrderId 생성, 주문상태: 결제 대기 중)
- 클라이언트 사이드에서는, 결제 버튼을 누르면, 토스페이먼츠 위젯 페이지(Checkout.jsx)로 이동
- 서버에서 주문정보와 clientKey를 가지고 와서, 위젯에 정보를 넘긴다.
- 위젯을 통해 결제를 끝까지 진행할 경우, 결제가 정상적으로 이루어질 경우, SuccessPage로, 실패시, FailPage로 이동하게 된다.
- 결제가 정상적으로 이루어질 경우, SuccessPage에서, 주문정보와 일치하는지 확인 후, 최종적으로 토스 측에 결제 승인 요청을 하게 된다.
- 결제 승인까지 이루어질 경우, 주문상태를 결제 대기중 -> 배송 중으로 전환, 해당 장바구니 상품 삭제

### 💻 code

<details close>
<summary>OrderController.java</summary>

<br>

```java
package com.macro.hjstore.controller;


import com.macro.hjstore.core.auth.session.MyUserDetails;
import com.macro.hjstore.core.exception.Exception400;
import com.macro.hjstore.dto.ResponseDTO;
import com.macro.hjstore.dto.pay.OrderDTO;
import com.macro.hjstore.model.order.Order;
import com.macro.hjstore.model.user.User;
import com.macro.hjstore.service.OrderService;
import com.macro.hjstore.service.UserService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.validation.Errors;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.reactive.function.client.WebClient;
import java.util.List;
import java.util.Map;
import java.util.Timer;
import java.util.TimerTask;
import java.util.concurrent.ConcurrentHashMap;

@RequiredArgsConstructor
@RestController
public class OrderController {

    //WebClient webClient = WebClient.create();
    private final Map<String, Timer> orderTimers = new ConcurrentHashMap<>();

    private final UserService userService;
    private final OrderService orderService;

    @PostMapping("/auth/order/save/{id}")
    public ResponseEntity<?> createOrderSheet(@PathVariable Long id, @RequestBody OrderDTO.BeforePay beforePay
            , @AuthenticationPrincipal MyUserDetails userDetails, Errors errors) {

        if (userDetails.getUser().getId() == id) {
            User userPS = userService.회원찾기(id);
            String userEmail = userPS.getEmail();
            String orderId = orderService.주문목록만들기(userEmail, beforePay);

            // 주문에 대한 타이머 시작
//            Timer timer = new Timer();
//            timer.schedule(new TimerTask() {
//                @Override
//                public void run() {
//                    // getOrderSheet 메서드가 호출되지 않았을 경우 주문을 자동으로 삭제
//                    orderService.주문목록삭제(orderId);
//                    orderTimers.remove(orderId);
//                }
//            }, 1 * 60 * 1000); // 5분(밀리초 단위로 지정)
//
//            // 맵에 타이머 저장
//            orderTimers.put(orderId, timer);

            return ResponseEntity.ok().body(orderId);
        } else {
            System.out.println(errors);
            return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
        }
    }

    @GetMapping("/auth/user/{id}/order/{orderId}")
    public ResponseEntity<?> getOrderSheetWaitPayments(@PathVariable("id") Long id, @PathVariable("orderId") String orderId
            , @AuthenticationPrincipal MyUserDetails userDetails) {
        if (userDetails.getUser().getId() == id) {

            User userPS = userService.회원찾기(id);
            String customerKey = userPS.getCustomerKey();
            String orderCode = orderId;
            OrderDTO.ResponseOrderSheet responseOrderSheetPS = orderService.주문목록가져오기(orderCode,customerKey);
            ResponseDTO<?> responseDTO = new ResponseDTO<>(responseOrderSheetPS);

            // getOrderSheet 메서드가 호출되면 해당 주문에 대한 타이머 취소
//            Timer timer = orderTimers.get(orderId);
//            if (timer != null && responseOrderSheetPS!=null) {
//                timer.cancel();
//                orderTimers.remove(orderId);
//            }

            return ResponseEntity.ok().body(responseDTO);
        } else {
            return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
        }
    }

    @PostMapping("/auth/order/status/{userId}/{orderId}")
    public ResponseEntity<?> changOrderStatus(@PathVariable("userId")Long userId,@PathVariable("orderId")String orderId,
            @RequestBody Integer code,@AuthenticationPrincipal MyUserDetails userDetails){
        if (userDetails.getUser().getId() == userId) {
            try {
                String orderCode = orderId;
                orderService.주문상태변경(orderCode, code);
                return ResponseEntity.ok().build();
            }catch (Exception e){
                throw new Exception400("에러발생",e.getMessage());
            }
        } else {
            return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
        }
    }



    @PostMapping("/auth/order/delete/{id}")
    public ResponseEntity<?> cancelOrder(@PathVariable("id") Long id, @RequestBody OrderDTO.DeleteOrder deleteOrder
            , @AuthenticationPrincipal MyUserDetails userDetails, Errors errors) {
        System.out.println("본인확인!!");
        if (userDetails.getUser().getId() == id) {
            System.out.println("진입!!");
            String orderCode = deleteOrder.getOrderId();

            System.out.println("주문id: "+orderCode);
            orderService.주문취소(orderCode);
            ResponseDTO responseDTO = new ResponseDTO<>();
            return ResponseEntity.ok().body(responseDTO);
        } else {
            System.out.println(errors);
            return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
        }
    }

    @GetMapping("/auth/user/orders/{id}")
    public ResponseEntity<?> getOrders(@PathVariable("id") Long id
            , @AuthenticationPrincipal MyUserDetails userDetails) {
        if (userDetails.getUser().getId() == id) {
            User userPS = userService.회원찾기(id);

            List<OrderDTO.ResponseOrders>orderListPS = orderService.주문서(userPS.getEmail());

            ResponseDTO<?>responseDTO = new ResponseDTO<>(orderListPS);
            return ResponseEntity.ok().body(responseDTO);
        } else {
            return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
        }
    }
}


```

</details>


<details close>
<summary>OrderService.java</summary>

<br>

```java
package com.macro.hjstore.service;

import com.macro.hjstore.core.annotation.MyLog;
import com.macro.hjstore.core.exception.Exception404;
import com.macro.hjstore.dto.pay.OrderDTO;
import com.macro.hjstore.model.order.Order;
import com.macro.hjstore.model.order.OrderRepository;
import com.macro.hjstore.model.order.OrderStatus;
import com.macro.hjstore.model.user.User;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.stream.Collectors;

@RequiredArgsConstructor
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    @MyLog
    public String 주문목록만들기(String userEmail, OrderDTO.BeforePay beforePay){

        Order orderPS = beforePay.toEntity(userEmail);
        String orderId = orderPS.getOrderCode();

        orderRepository.save(orderPS);
        return orderId;
    }

    @MyLog
    public OrderDTO.ResponseOrderSheet 주문목록가져오기(String orderCode,String customerKey){

        Order orderPS = orderRepository.findByOrderId(orderCode)
                .orElseThrow(()-> new Exception404("해당 주문목록을 찾을 수 없습니다."));

        System.out.println("인코딩전");
        OrderDTO.ResponseOrderSheet responseOrderSheet = new OrderDTO.ResponseOrderSheet(orderPS,customerKey);
        System.out.println("인코딩완료");
        return responseOrderSheet;
    }

    @MyLog
    @Transactional
    public Order 판매자페이지주문서가져오기(String orderCode){

        Order orderPS = orderRepository.findByOrderId(orderCode)
                .orElseThrow(()-> new Exception404("해당 주문목록을 찾을 수 없습니다."));

        return orderPS;
    }


    @MyLog
    public void 주문목록삭제(String orderCode){

        Order orderPS = orderRepository.findByOrderId(orderCode)
                .orElseThrow(()-> new Exception404("해당 주문목록을 찾을 수 없습니다."));
        orderRepository.delete(orderPS);
    }

    @MyLog
    public void 주문상태변경(String orderCode,Integer code) throws Exception{
        Order orderPS = orderRepository.findByOrderId(orderCode)
                .orElseThrow(()-> new Exception404("해당 주문목록을 찾을 수 없습니다."));
        if(code==10){
            orderPS.setStatus(OrderStatus.WAITE_PAYMENT);
            orderRepository.save(orderPS);
        }else if(code==11){
            orderPS.setStatus(OrderStatus.SHIPPING_IN_PROGRESS);
            orderRepository.save(orderPS);
        }else if(code==100){
            orderPS.setStatus(OrderStatus.DELIVERY_COMPLETED);
            orderRepository.save(orderPS);
        }else if(code==101){
            orderPS.setStatus(OrderStatus.CANCELLATION_PROCESSING);
            orderRepository.save(orderPS);
        }else if(code==111){
            orderPS.setStatus(OrderStatus.CANCELLATION_COMPLETED);
            orderRepository.save(orderPS);
        }
    }

    @MyLog
    public void 주문취소(String orderCode){

        Order orderPS = orderRepository.findByOrderId(orderCode)
                .orElseThrow(()-> new Exception404("해당 주문목록을 찾을 수 없습니다."));
        orderPS.setState(false);
        orderPS.setStatus(OrderStatus.CANCELLATION_PROCESSING);
        orderRepository.save(orderPS);
    }

    @MyLog
    public List<OrderDTO.ResponseOrders> 주문서(String email){
        try {
            List<Order> orderList = orderRepository.findByUserEmail(email);
            List<OrderDTO.ResponseOrders>orders = orderList.stream().map(order -> new OrderDTO.ResponseOrders(order)).collect(Collectors.toList());
            System.out.println(orders.get(0).getOrderName());
            System.out.println("주문상태 테스트: "+orders.get(0).getStatus());
            return orders;
        }catch(Exception e) {
            System.out.println(e.getMessage());
            throw new Exception404("주문목록을 가져올 수 없습니다.");
        }
    }

}


```

</details>


<details close>
<summary>OrderDTO.java</summary>

<br>

```java
package com.macro.hjstore.dto.pay;


import com.macro.hjstore.model.order.Order;
import com.macro.hjstore.model.order.OrderStatus;
import com.macro.hjstore.model.user.User;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

import javax.persistence.Column;
import java.time.LocalDateTime;
import java.util.List;
import java.util.UUID;

public class OrderDTO {


    @Getter
    public static class BeforePay{

        private List<OrderItem> itemList;

        private Integer orderPrice;

        private String receiveAddress;

        private String userName;

        private String tel;

        public Order toEntity(String userEmail){

            // 주문 id
            String orderCode = "ID_"+UUID.randomUUID().toString();
            System.out.println(orderCode);

            String name = this.itemList.get(0).name;
            System.out.println("orderDTO에서 첫번째 아이템이름:"+name);
            Integer itemCount = this.itemList.size() -1;
            // 주문 명
            String orderName = name+" 외, "+itemCount+"개";


            Order orderPS = Order.builder()
                    .orderCode(orderCode)
                    .orderName(orderName)
                    .userName(this.userName)
                    .userEmail(userEmail)
                    .tel(this.tel)
                    .receiveAddress(this.receiveAddress)
                    .orderPrice(this.orderPrice)
                    .orderStatus(OrderStatus.WAITE_PAYMENT)
                    .state(true)
                    .build();
            return orderPS;
        }
    }


    @Getter
    public static class OrderItem{

        private Long id;

        private String sku;

        private String link;

        private String name; // 상품 명
        private String thumbnail;

        private Integer price;
        private Integer originPrice;
        private Integer discountPrice;
        private Integer discountPercentage;
        private boolean isNew;
        private boolean isHot;
        private Integer star;
        private boolean isFreeShipping;

        private String description;

        private String soldBy;

        private String category;

        private Long cartItemId;

        private Integer count; // cartItem 갯수(장바구니 상품 갯수)

        public OrderItem(Long id, String sku, String link, String name, String thumbnail, Integer price, Integer originPrice, Integer discountPrice, Integer discountPercentage, boolean isNew, boolean isHot, Integer star, boolean isFreeShipping, String description, String soldBy, String category, Long cartItemId, Integer count) {
            this.id = id;
            this.sku = sku;
            this.link = link;
            this.name = name;
            this.thumbnail = thumbnail;
            this.price = price;
            this.originPrice = originPrice;
            this.discountPrice = discountPrice;
            this.discountPercentage = discountPercentage;
            this.isNew = isNew;
            this.isHot = isHot;
            this.star = star;
            this.isFreeShipping = isFreeShipping;
            this.description = description;
            this.soldBy = soldBy;
            this.category = category;
            this.cartItemId = cartItemId;
            this.count = count;
        }
    }

    @Getter
    public static class ResponseOrderSheet{ // 결제 중 필요한 주문내역

        private String orderCode;

        private String orderName;

        private String customerName;

        private String customerEmail;

        private String customerKey;

        private Integer price;

        public ResponseOrderSheet(Order order,String customerKey){

            this.orderCode = order.getOrderCode();
            this.orderName = order.getOrderName();
            this.customerName = order.getUserName();
            this.customerEmail = order.getUserEmail();
            this.price = order.getOrderPrice();
            this.customerKey = customerKey;
        }
    }
    @Getter
    public static class ResponseOrders{ // 유저가 주문내역 확인을 할떄 필요한 응답
        private Long id;

        private String orderCode;

        private String orderName;

        private String userName;

        private String userEmail;

        private String tel;

        private String receiveAddress;

        private Integer orderPrice;

        private boolean state;

        private OrderStatus status;

        private LocalDateTime createdAt;

        public ResponseOrders(Order order) {
            this.id = order.getId();
            this.orderCode = order.getOrderCode();
            this.orderName = order.getOrderName();
            this.userName = order.getUserName();
            this.userEmail = order.getUserEmail();
            this.tel = order.getTel();
            this.receiveAddress = order.getReceiveAddress();
            this.orderPrice = order.getOrderPrice();
            this.state = order.isState();
            this.status = order.getStatus();
            this.createdAt = order.getCreatedAt();
        }
    }

    @Getter
    public static class DeleteOrder{

        private String orderId;

        public DeleteOrder(String orderId) {
            this.orderId = orderId;
        }
    }
}


```

</details>


<details close>
<summary>Order.java</summary>

<br>

```java
package com.macro.hjstore.model.order;


import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;

import javax.persistence.*;
import java.time.LocalDateTime;


@NoArgsConstructor
@Getter
@Entity
@Table(name = "order_tb")
public class Order {

    @Id
    @Column(name ="order_id")
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String orderCode;

    @Column(name = "orderName")
    private String orderName;


    @Column(name = "username")
    private String userName;

    @Column(name = "userEmail")
    private String userEmail;

    @Column(name = "tel")
    private String tel;

    @Column(name = "address")
    private String receiveAddress;

    @Column(name = "price")
    private Integer orderPrice;

    @Column(name = "state")
    private boolean state;

    @Enumerated(EnumType.STRING)
    @Column(nullable = true)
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
    public Order(Long id, String orderCode, String orderName, String userName,String userEmail, String tel, String receiveAddress, Integer orderPrice,OrderStatus orderStatus, boolean state,LocalDateTime createdAt) {
        this.id = id;
        this.orderCode = orderCode;
        this.orderName = orderName;
        this.userName = userName;
        this.userEmail = userEmail;
        this.tel = tel;
        this.receiveAddress = receiveAddress;
        this.orderPrice = orderPrice;
        this.status = orderStatus;
        this.state = state;
        this.createdAt = createdAt;
    }
}


```

</details>


<details close>
<summary>OrderRepository.java</summary>

<br>

```java
package com.macro.hjstore.model.order;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.List;
import java.util.Optional;


public interface OrderRepository extends JpaRepository<Order,Long> {

    @Query("select o from Order o where o.userEmail =:userEmail order by o.id desc")
    List<Order> findByUserEmail(@Param("userEmail") String userEmail);


    @Query("select o from Order o where o.orderCode =:orderCode")
    Optional<Order> findByOrderId(@Param("orderCode") String orderCode);


}


```

</details>


<details close>
<summary>OrderStatus.java</summary>

<br>

```java
package com.macro.hjstore.model.order;

public enum OrderStatus {
    SHIPPING_IN_PROGRESS,DELIVERY_COMPLETED,CANCELLATION_PROCESSING,CANCELLATION_COMPLETED,WAITE_PAYMENT
}


```

</details>



***



<details close>
<summary>PurchasePage.jsx</summary>

<br>

```js
import React, {lazy, useEffect, useState} from "react";

import {ReactComponent as IconTruck} from "bootstrap-icons/icons/truck.svg";
import {useNavigate} from "react-router-dom";

import Button from 'react-bootstrap/Button';
import Form from 'react-bootstrap/Form';
import InputGroup from 'react-bootstrap/InputGroup';
import PopupDom from "./PopupDom";
import PopupPostCode from "./PopupPostCode";
import axios from "../Request/RequestConfig";
import Timer from "../toss/Timer";
//const SuccessPage = lazy(() => import("../toss/SuccessPage"));
//const Timer = lazy(() => import("../toss/Timer"));
const PurchaseProduct = lazy(() => import("./PurchaseProduct"));
const CouponApplyForm = lazy(() => import("../../components/others/CouponApplyForm"));

const Purchase = () => {
    const navigate = useNavigate();
    const [itemList, setItemList] = useState([]);
    const [totalCount, setTotalCount] = useState(0);
    const [totalPrice, setTotalPrice] = useState(0);
    const [discountTotalPrice, setDiscountTotalPrice] = useState(totalPrice);

    // 주소 입력 상태 관리
    const [address, setAddress] = useState('');
    const [detailAddress, setDetailAddress] = useState('');
    const [isPopupOpen, setIsPopupOpen] = useState(false);

    // 이름, 전번
    const [tel, setTel] = useState('');
    const [filterTel,setFilterTel] = useState('');
    const [userName, setUserName] = useState('');

    //const [state,setState] = useState({defaultUserName:'',defaultTel:'',defaultAddress:'',defaultDetailAddress:''});



    useEffect(() =>{
        onPurchasePage();
        return;
    },[])

    const onPurchasePage = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const userData = sessionStorage.getItem('userData'); // 현재 로그인중인 username
            const userData2 = sessionStorage.getItem('userData2'); // 현재 로그인중인 userId
            console.log(userData);
            console.log(userData2);

            const id = userData2;

            if (accessToken && refreshToken) {
                const response = await axios.get(`/auth/cart/${id}`, {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    const data = await response.data.data;
                    console.log(data);
                    console.log(data.deliveryList);


                    setItemList(data.deliveryList);
                    setTotalCount(data.totalCount); // orderName: db에서 아이템리스트 첫번째 아이템 title명 외 totalCount-1
                    setTotalPrice(data.totalPrice);

                    setUserName(data.userName);
                    setTel(data.tel);
                    setAddress(data.address);
                    setDetailAddress(data.detailAddress);


                } else {
                    console.error('장바구니를 가져오는대 실패했습니다.');
                    throw new Error('장바구니를 가져오는대 실패했습니다.');
                }
            } else {
                console.error('인증되지 않은 사용자가 접근하려 합니다.');
                throw new Error('인증되지 않은 사용자가 접근하려 합니다.');
            }
        } catch (error) {
            console.error('에러발생..', error);
            alert('장바구니가 비어있습니다.');
            navigate('/');
        }
    };



    // 팝업창 열기
    const openPostCode = () => {
        setIsPopupOpen(true);
    };

    // 팝업창 닫기
    const closePostCode = () => {
        setIsPopupOpen(false);
    };

    const handleAddressChange = (event) => {
        setAddress(event.target.value);
    };

    const handleSubmit = (event) => {
        event.preventDefault();
        // 여기서 주소 입력 처리를 원하는 대로 구현합니다.
        console.log('주소 입력 값:', address);
        // 주소 입력 후에 다른 로직을 수행하거나 상태를 업데이트할 수 있습니다.
    };

    const handleDetailAddressChange = (event) => {
        setDetailAddress(event.target.value);
    };


    //--------- 결제 정보 서버에 전송---------------------------------------

    const handlePayment = async () => {

        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const userId = sessionStorage.getItem('userData2'); // 현재 로그인중인 userId
            console.log(userId);
            // itemList , totalPrice, address+''+detailAddress, tel, userName
            const orderPrice = discountTotalPrice? discountTotalPrice:totalPrice;
            const receiveAddress = address+' '+detailAddress;
            const requestData = {itemList , orderPrice, receiveAddress,userName,tel}
            console.log(requestData);

            const id = userId;


            if (accessToken && refreshToken) {
                const response = await axios.post(`/auth/order/save/${id}`,JSON.stringify(requestData) ,{
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    console.log('결제 정보 전송 완료')
                    console.log(response.data);
                    const orderId = response.data; // orderId
                    //const state = 'start';
                    //navigate(`/payments/timer?orderId=${orderId}&state=${state}`);
                    //Timer(orderId,"wait");
                    navigate(`/payments?or=${orderId}`);

                } else {
                    console.error('결제를 실패하였습니다.');
                    alert('결제를 실패하였습니다.');
                    navigate('/cart');
                }
            } else {
                console.error('인증되지 않은 사용자가 접근하려 합니다.');
                throw new Error('인증되지 않은 사용자가 접근하려 합니다.');
            }
        } catch (error) {
            console.error('에러발생..', error);
            alert('결제 실패. 잠시 후 다시 진행해 주세요.');
            navigate('/cart');
        }
    }

    // --------------------------------------------------------------------------


    const handleChangeTel = (event) => {
        const value = event.target.value;

        // 정규표현식을 사용하여 숫자인지 확인
        const regex = /^[0-9]*$/;

        if (regex.test(value) && value.length<=20) {
            setTel(value);
        }
    };


    const handleChangeName = (event) => {
        setUserName(event.target.value);
    }
    return (
        <React.Fragment>
            <div className="bg-secondary border-top p-4 text-white mb-3">
                <h1 className="display-6 text-center">Purchase</h1>
            </div>
            <div className="container mb-3">
                <div className="row">
                    <div className="col-md-9">
                        <div className="card">
                            <div className="table-responsive">
                                <table className="table table-borderless">
                                    <thead className="text-muted">
                                    <tr className="small text-uppercase">
                                        <th scope="col">Product</th>
                                        <th scope="col" width={120}>
                                            Quantity
                                        </th>
                                        <th scope="col" width={150}>
                                            Price
                                        </th>
                                        <th scope="col" className="text-end" width={130}></th>
                                    </tr>
                                    </thead>
                                    {itemList.map((item, idx) => {
                                        return (
                                            <tbody key={idx}>
                                            <PurchaseProduct item={item}/>
                                            </tbody>
                                        );
                                    })}
                                </table>
                            </div>
                        </div>
                        <div className="alert alert-success mt-3">
                            <p className="m-0">
                                <IconTruck className="i-va me-2"/> Free Delivery within 1-2 weeks
                            </p>
                        </div>
                    </div>
                    <div className="col-md-3">
                        <div className="card">
                            <div className="card-body">
                                <dl className="row">
                                    <dt className="col-6">Total:</dt>
                                    <dd className="col-6 text-end h5">
                                        <strong>{discountTotalPrice? discountTotalPrice:totalPrice}</strong>
                                    </dd>
                                </dl>
                                <hr/>
                                <p className="text-center">
                                    <img src="../../images/payment/payments.webp" alt="..." height={26} width={120}/>
                                </p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <div className='container mb-3'
                 style={{
                     border: "20px solid #ccc", padding: 30
                     , borderRadius: 5, marginBottom: '30px'
                 }}>
                <InputGroup className="mb-3">
                    <Button variant="outline-secondary" id="button-addon1" disabled
                            style={{fontWeight: 'bold', color: "black"}}>
                        이름
                    </Button>
                    <Form.Control
                        aria-label="Recipient's username"
                        aria-describedby="basic-addon2"
                        onChange={handleChangeName}

                        defaultValue={userName}
                    />

                    <Button variant="outline-secondary" id="button-addon1" disabled
                            style={{fontWeight: 'bold', color: "black"}}>
                        전화번호
                    </Button>
                    <Form.Control
                        placeholder="-제외, 전화번호를 입력해주세요."
                        aria-label="Phone Number"
                        aria-describedby="basic-addon2"
                        onChange={handleChangeTel}
                        value={tel}
                        defaultValue={tel}
                        style={{ width: "calc(30% - 50px)", marginRight: "30px" }}
                    />
                </InputGroup>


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
                        onChange={handleAddressChange}
                        defaultValue={address}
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
            </div>
            <div className="container mb-3">
              <div className = "offset-md-11">
                  <Button style={{width :'120%'}} variant="primary" onClick={handlePayment}>결 제</Button>

              </div>
            </div>
        </React.Fragment>
    );
};

export default Purchase;


```

</details>


<details close>
<summary>PurchaseProduct.jsx</summary>

<br>

```js
import React, {useEffect, useState} from "react";
import {Link} from "react-router-dom";


const PurchaseProduct = (props) => {

    const {item, handleDelete} = props;
    const [count, setCount] = useState(item.count);
    const [cartItemId, setCartItemId ] = useState(item.cartItemId);
    console.log("카트 프로덕트 진입");

    console.log(item);


        return (
            <tr>
                <td>
                    <div className="row">
                        <div className="col-3 d-none d-md-block">
                            <img
                                src={item.thumbnail}
                                width="70"
                                alt="..."
                            />
                        </div>
                        <div className="col" style={{width: '200px'}}>
                            <Link
                                to={item.link + item.id}
                                className="text-decoration-none"
                            >
                                {item.name}
                            </Link>
                            <p className="small text-muted">
                                Option
                            </p>
                        </div>
                    </div>
                </td>
                <td>
                    <span>{count}</span>
                </td>
                <td>
                    <var className="price">{item.price}</var>
                    <small className="d-block text-muted">
                        {item.discountPrice}
                    </small>
                </td>
            </tr>
        )
}
export default PurchaseProduct;

```

</details>


<details close>
<summary>Checkout.jsx</summary>

<br>

```js
import React, { useEffect, useRef, useState } from "react";
import {
    PaymentWidgetInstance,
    loadPaymentWidget,
    ANONYMOUS,
} from "@tosspayments/payment-widget-sdk";
import "../../App.css";
import axios from "../Request/RequestConfig";
import { useSearchParams } from "react-router-dom";
const selector = "#payment-widget";
const clientKey = "test_ck_Z0RnYX2w532mRnklB6P8NeyqApQE";
//const customerKey = "@YbX2HuSlsC9uVJW6NMRMj"; // 회원가입시 생성되게끔 하자. user db에 항상 보관.

// 클라이언트 페이지.
export function CheckoutPage() {

    const [searchParams] = useSearchParams();
    const checkingOrderId = searchParams.get("or");

    const paymentWidgetRef = useRef(null);
    const paymentMethodsWidgetRef = useRef(null);
    const [price, setPrice] = useState(0);
    const [orderId, setOrderId ] = useState('');
    const [orderName, setOrderName] = useState('');
    const [customerName, setCustomerName] = useState('');
    const [customerEmail, setCustomerEmail] = useState('');
    const [customerKey, setCustomerKey] = useState('');


    const getOrderSheet = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const id = sessionStorage.getItem('userData2');
            const orderId = checkingOrderId;
            console.log(orderId);
            console.log(accessToken);
            console.log(refreshToken);

            if (accessToken && refreshToken) {
                const response = await axios.get(`/auth/user/${id}/order/${orderId}`, {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    const orderSheetData = await response.data;
                    console.log(orderSheetData);

                    setOrderName(orderSheetData.data.orderName);
                    setCustomerName(orderSheetData.data.customerName);
                    setCustomerEmail(orderSheetData.data.customerEmail);
                    setPrice(orderSheetData.data.price);
                    setOrderId(orderSheetData.data.orderCode);
                    setCustomerKey(orderSheetData.data.customerKey);

                } else {
                    console.error('결제내역을 가져오는대 실패하였습니다.');
                }
            } else {
                console.error('인증되지않은 유저는 접근할 수 없습니다.'); // 토큰 인증 실패
            }
        } catch (error) {
            console.error('에러 발생.', error);
            alert('잠시 후 다시 결제를 진행해 주세요.');
        }
    };

    useEffect(() => {
        getOrderSheet();
        return;
    },[])

    useEffect(() => {

        (async () => {
            // ------  결제위젯 초기화 ------
            // 비회원 결제에는 customerKey 대신 ANONYMOUS를 사용하세요.
            const paymentWidget = await loadPaymentWidget(clientKey, customerKey); // 회원 결제
            // const paymentWidget = await loadPaymentWidget(clientKey, ANONYMOUS); // 비회원 결제

            // ------  결제위젯 렌더링 ------
            // https://docs.tosspayments.com/reference/widget-sdk#renderpaymentmethods선택자-결제-금액-옵션
            const paymentMethodsWidget = await paymentWidget.renderPaymentMethods(
                selector,
                { value: price }
            );

            // ------  이용약관 렌더링 ------
            // https://docs.tosspayments.com/reference/widget-sdk#renderagreement선택자
            paymentWidget.renderAgreement("#agreement");

            paymentWidgetRef.current = paymentWidget;
            paymentMethodsWidgetRef.current = paymentMethodsWidget;
        })();
        return;
    }, [getOrderSheet()]);

    useEffect(() => {
        const paymentMethodsWidget = paymentMethodsWidgetRef.current;

        if (paymentMethodsWidget == null) {
            return;
        }

        // ------ 금액 업데이트 ------
        // https://docs.tosspayments.com/reference/widget-sdk#updateamount결제-금액
        paymentMethodsWidget.updateAmount(
            price,
            paymentMethodsWidget.UPDATE_REASON.COUPON
        );
        return;
    }, [price]);

    return (
        <div>
            <h1>주문서</h1>
            <span>{`${price.toLocaleString()}원`}</span>
            <div>
                <label>
                    <input
                        type="checkbox"
                        onChange={(event) => {
                            setPrice(event.target.checked ? price - 100 : price + 100);
                        }}
                    />
                    1,00원 할인 쿠폰 적용
                </label>
            </div>
            <div id="payment-widget" />
            <div id="agreement" />
            <button
                onClick={async () => {
                    const paymentWidget = paymentWidgetRef.current;

                    try {
                        // ------ '결제하기' 버튼 누르면 결제창 띄우기 ------
                        // https://docs.tosspayments.com/reference/widget-sdk#requestpayment결제-정보
                        await paymentWidget?.requestPayment({
                            orderId: orderId,
                            orderName: orderName,
                            customerName: customerName,
                            customerEmail: customerEmail,
                            successUrl: `${window.location.origin}/success`,
                            failUrl: `${window.location.origin}/fail`,
                        });
                    } catch (error) {
                        // 에러 처리하기
                        console.error(error);

                    }
                }}
            >
                결제하기
            </button>
        </div>
    );
}


```

</details>


<details close>
<summary>SuccessPage.jsx</summary>

<br>

```js
import { useSearchParams } from "react-router-dom";
import React, {useEffect, useState} from "react";
import {useNavigate} from "react-router-dom";
import axios from "../Request/RequestConfig";

export function SuccessPage() {

    const [searchParams] = useSearchParams();
    const navigate = useNavigate();

    const secretKey = 'test_sk_7XZYkKL4MrjAX4ly9JAV0zJwlEWR';
    const encoder = new TextEncoder();
    const data = encoder.encode(`${secretKey}:`);
    const basicToken = btoa(String.fromCharCode(...data));

    //const basicToken = Buffer.from(`${secretKey}:`,"utf-8").toString("base64");
    const paymentKey = searchParams.get("paymentKey");
    const orderId = searchParams.get("orderId");
    const amount = searchParams.get("amount");

    console.log(searchParams.get("paymentKey"));
    console.log(basicToken);

    // 토스에 결제 승인 요청을 보낸다. 토스 결제승인요청url: https://api.tosspayments.com/v1/payments/confirm
    // basicToken을 만든다. 시크릿키: base64로 인코딩
    // headers: Authorization: `Basic #{basicToken}`, 을 넣어서 토스에 post요청을 보낸다.
    // post요청시 orderId도 같이 보내도록한다. url에 쿼리스트링으로 전달하자.
    const DeleteCart = async () => {

        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const id = sessionStorage.getItem("userData2");

            if (accessToken && refreshToken) {
                const response = await axios.get(`/auth/cart/delete/${id}/order/${orderId}`,{
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    console.log('결제 성공, 장바구니 삭제 완료')
                    navigate("/account/orders");
                }
            } else {
                console.error('인증되지 않은 사용자가 접근하려 합니다.');
                throw new Error('인증되지 않은 사용자가 접근하려 합니다.');
            }
        } catch (error) {
            console.error('에러발생..', error);
            alert('결제 실패 및 에러발생, 잠시 후 다시 진행해 주세요.');
        }
    }




    const RequestOrderSheet = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const id = sessionStorage.getItem('userData2');
            console.log(accessToken);
            console.log(refreshToken);
            console.log(orderId);

            if (accessToken && refreshToken) {
                const response = await axios.get(`/auth/user/${id}/order/${orderId}`, {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    const orderSheetData = await response.data;
                    console.log(orderSheetData);

                    if(orderSheetData.data.orderCode==orderId){
                        requestApproval();
                    }else {
                        console.error('DB 내, 주문번호가 일차하는 주문번호가 아닙니다.');
                    }

                } else {
                    console.error('결제내역을 가져오는대 실패하였습니다.');
                }
            } else {
                console.error('인증되지않은 유저는 접근할 수 없습니다.'); // 토큰 인증 실패
            }
        } catch (error) {
            console.error('에러 발생.', error);
            alert('잠시 후 다시 결제를 진행해 주세요.');
        }
    }


    useEffect( () => {
       RequestOrderSheet();
       return;
    }, []);





    const requestApproval = async () => {
        try{
            const response = await fetch('https://api.tosspayments.com/v1/payments/confirm',{
                method: 'POST',
                headers: {
                    'Authorization': `Basic ${basicToken}`,
                    'Content-Type': 'application/json'
                },
                body: JSON.stringify({
                    amount: amount,
                    orderId: orderId,
                    paymentKey: paymentKey
            })
            });
            if(response.status==200){
                console.log('성공');
                console.log(response);
                changeOrderStatus();

            }else {
                console.log('실패');
                console.log(response);
                alert('결제 승인 실패.');
                navigate('/');
            }

        }catch (error){
            alert(error);
        }
    }

    const changeOrderStatus = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const userId = sessionStorage.getItem('userData2');
            let code = 11;
            console.log(accessToken);
            console.log(refreshToken);
            console.log(orderId);

            if (accessToken && refreshToken) {
                const response = await axios.post(`/auth/order/status/${userId}/${orderId}`
                    ,JSON.stringify(code) ,{
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    console.log('결제완료');
                    DeleteCart();

                } else {
                    console.error('결제 실패');
                }
            } else {
                console.error('인증되지않은 유저는 접근할 수 없습니다.'); // 토큰 인증 실패
            }
        } catch (error) {
            console.error('에러 발생.', error);
            alert('잠시 후 다시 결제를 진행해 주세요.');
        }
    }

    return (
        <div>
            <h1>결제 성공</h1>
            <div>{`주문 아이디: ${searchParams.get("orderId")}`}</div>
            <div>{`결제 금액: ${Number(
                searchParams.get("amount")
            ).toLocaleString()}원`}</div>
        </div>
    );
}

```

</details>


<details close>
<summary>FailPage.jsx</summary>

<br>

```js
import { useSearchParams } from "react-router-dom";
import React, {useEffect} from "react";
import axios from "../Request/RequestConfig";
import {useNavigate} from "react-router-dom";

export function FailPage(id) {
    const [searchParams] = useSearchParams();
    const orderId = id?id:searchParams.get("orderId");
    const navigate = useNavigate();

    useEffect(() => {
        deleteOrderSheet();
        return;
    }, []);


    const deleteOrderSheet = async () => {

        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const id = sessionStorage.getItem('userData2');
            console.log(orderId);

            if (accessToken && refreshToken) {
                const response = await axios.post(`/auth/order/delete/${id}`,JSON.stringify(orderId) ,{
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    console.log('결제 실패, 주문목록 삭제 완료')
                    console.log(response.data);
                    navigate("/");
                }
            } else {
                console.error('인증되지 않은 사용자가 접근하려 합니다.');
                throw new Error('인증되지 않은 사용자가 접근하려 합니다.');
            }
        } catch (error) {
            console.error('에러발생..', error);
            alert('결제 실패 및 에러발생, 잠시 후 다시 진행해 주세요.');
            navigate('/cart');
        }
    }


    return (
        <div>
            <h1>결제 실패</h1>
            <div>{`사유: ${searchParams.get("message")}`}</div>
        </div>
    );
}

```

</details>


<details close>
<summary>DeleteCart.jsx</summary>

<br>

```js
import axios from "../Request/RequestConfig";


const DeleteCart = async () => {

    try {
        const accessToken = localStorage.getItem('accessToken');
        const refreshToken = localStorage.getItem('refreshToken');
        const id = sessionStorage.getItem("userData2");

        if (accessToken && refreshToken) {
            const response = await axios.get(`/auth/cart/delete/${id}`,{
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${accessToken}`,
                    'RefreshToken': `Bearer ${refreshToken}`,
                },
            });

            if (response.status == 200) {
                console.log('결제 성공, 장바구니 삭제')
                console.log(response.data);
            }
        } else {
            console.error('인증되지 않은 사용자가 접근하려 합니다.');
            throw new Error('인증되지 않은 사용자가 접근하려 합니다.');
        }
    } catch (error) {
        console.error('에러발생..', error);
        alert('결제 실패 및 에러발생, 잠시 후 다시 진행해 주세요.');
    }
}

export default DeleteCart;

```

</details>



***
### 📷View

<details close>
<summary>Image</summary>

<br>

![2023-08-11 01 56 54](https://github.com/gamjagogi/hjStore/assets/110292164/dc754324-ea4d-484d-b905-bd544d316842)

![2023-08-11 02 51 57](https://github.com/gamjagogi/hjStore/assets/110292164/2a8ccd7a-1480-43bc-8c2e-ee648d16f3aa)

![2023-08-11 02 52 14](https://github.com/gamjagogi/hjStore/assets/110292164/16764a58-b6dc-4287-abd4-f8f2123a8cfe)



</details>