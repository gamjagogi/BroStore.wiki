# 📌OrderSheet

### ✔️주문서 페이지
- 회원이 주문한 상품 조회
- 주문상태 변경, 배송 중 -> 주문 취소 요청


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
<summary>OrderSheet.jsx</summary>

<br>

```js
import React, {lazy, useEffect, useState} from "react";
import { Link } from "react-router-dom";
import OrderSheetData from "./OrderSheetData";
import { ReactComponent as IconChevronRight } from "bootstrap-icons/icons/chevron-right.svg";
import { ReactComponent as IconChevronLeft } from "bootstrap-icons/icons/chevron-left.svg";
import { ReactComponent as IconTruck } from "bootstrap-icons/icons/truck.svg";
import axios from "../Request/RequestConfig";
import {useNavigate} from "react-router-dom";


const OrderSheet = () => {
    const navigate = useNavigate();
    const [orderList, setOrderList ] = useState([]);

    useEffect(()=>{
        const id = sessionStorage.getItem('userData2');
        if(id==null){
            alert('로그인이 필요합니다.');
            navigate('/');
        }
        onOrderSheetPage();
        return;
    },[])


    const onOrderSheetPage = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const id = sessionStorage.getItem('userData2'); // 현재 로그인중인 userId
            console.log(id);

            if (accessToken && refreshToken) {
                const response = await axios.get(`/auth/user/orders/${id}`, {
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
                    console.error('장바구니를 가져오는대 실패했습니다.');
                    throw new Error('장바구니를 가져오는대 실패했습니다.');
                }
            } else {
                console.error('인증되지 않은 사용자가 접근하려 합니다.');
                throw new Error('인증되지 않은 사용자가 접근하려 합니다.');
            }
        } catch (error) {
            console.error('에러발생..', error);
        }
    };

    const handleDelete = async (props) => {
        const orderId = props;
        console.log(orderId);

        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const id = sessionStorage.getItem('userData2');
            console.log("토큰확인전")

            if (accessToken && refreshToken) {
                const response = await axios.post(`/auth/order/delete/${id}`,JSON.stringify(orderId) ,{
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    console.log('주문목록 삭제 완료')
                    console.log(response.data);
                    alert('상품이 취소처리 될 예정입니다.');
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

    const handlePayments = async (props) => {
        console.log(props);
        navigate(`/payments?or=${props}`);
    }

    return (
        <React.Fragment>
            <div className="bg-secondary border-top p-4 text-white mb-3">
                <h1 className="display-6 text-center">OrderSheet</h1>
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
                                        <th scope="col" width={130} ></th>
                                    </tr>
                                    </thead>
                                    {orderList.map((order, idx) => {
                                        return (
                                            <tbody key={idx}>
                                            <OrderSheetData
                                                order={order}
                                                handleDelete={handleDelete}
                                                handlePayments={handlePayments}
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

export default OrderSheet;

```


</details>


<details close>
<summary>OrderSheetData.jsx</summary>

<br>

```js
import React, {useEffect, useState} from "react";
import {ReactComponent as IconTrash} from "bootstrap-icons/icons/trash.svg";


const OrderSheetData = (props) => {

    const {order, handleDelete,handlePayments} = props;
    let status;

    console.log(order.status);
    if(order.status=="SHIPPING_IN_PROGRESS"){
        status = "배송 중";
    }else if(order.status=="WAITE_PAYMENT") {
        status = "결제 대기중";
    }else if(order.status=="CANCELLATION_PROCESSING"){
        status = "취소 처리 중";
    }else if(order.status=="DELIVERY_COMPLETED"){
        status = "배송 완료"
    }else if(order.status=="CANCELLATION_COMPLETED"){
        status = "취소 완료"
    }



    const onClickDelete = async () => {
        // 확인 문구
        const shouldDelete = window.confirm('정말로 취소하시겠습니까?');

        if (!shouldDelete) {
            return; // 사용자가 "취소"를 선택한 경우 아무 작업도 하지 않고 종료
        }

        handleDelete(order.orderCode);
    }

    const onClickPayments = async () => {
        handlePayments(order.orderCode);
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
                    {order.orderName}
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
                        {order.userName}
                    </small>
                    <small className="d-block text-muted">
                        Tel:{order.tel}
                    </small>
                </div>
            </td>
            <td>
                <div className="row">
                    <small className="d-block text-muted">
                        <var className="price">{order.orderPrice}원</var>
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
                <div className="row">
                    {status=="배송 중"?(<button className="btn btn-sm btn-outline-danger"
                            style={{width:"50px"}} onClick={onClickDelete}>
                        <IconTrash className="i-va"/>
                    </button>):status=="결제 대기중"?
                        (<button className="btn btn-sm btn-outline-danger" style={{width:"50px"}} onClick={onClickPayments}>
                        <IconTrash className="i-va"/>
                    </button>):""}
                </div>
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

![2023-08-11 02 30 34](https://github.com/gamjagogi/hjStore/assets/110292164/72b3dbfc-db97-4970-9c4c-c677fe367695)


</details>