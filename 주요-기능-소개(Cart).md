# 📌Cart

### ✔️장바구니 페이지
- 배달 상품 페이지에서 장바구니 담기 버튼(Add Cart)을 누르면, Cart객체 생성, Cart객체 내에, CartItem객체가 내부적으로 생성된다. 
- Cart 내에, CartItem, User 객체는 Lazy전략을 사용.
- 무한 참조 방지를 위해, 모든 응답은 DTO객체로 전달.

### 💻 code

<details close>
<summary>CartController.java</summary>

<br>

```java
package com.macro.hjstore.controller;

import com.macro.hjstore.core.auth.session.MyUserDetails;
import com.macro.hjstore.core.exception.Exception404;
import com.macro.hjstore.dto.ResponseDTO;
import com.macro.hjstore.dto.shop.CartResponseDTO;
import com.macro.hjstore.model.cart.Cart;
import com.macro.hjstore.model.cart.CartItem;
import com.macro.hjstore.model.deliveryProduct.Delivery;
import com.macro.hjstore.model.order.Order;
import com.macro.hjstore.model.seller.Seller;
import com.macro.hjstore.model.softwareProduct.Software;
import com.macro.hjstore.model.user.User;
import com.macro.hjstore.service.*;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.ui.Model;
import org.springframework.validation.Errors;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RequiredArgsConstructor
@RestController
public class CartController {

    private final CartService cartService;

    private final UserService userService;

    private final DeliveryService deliveryService;

    private final SellerService sellerService;

    private final OrderService orderService;

    // 장바구니에 물건 넣기
    // post요청받을시 body데이터에 있어야하는것: 상품 id, 상품 갯수
    @PostMapping("/auth/cart/save/{itemId}")
    public ResponseEntity<?> addCartItem(@PathVariable("itemId") Long itemId, @RequestBody Integer count, @AuthenticationPrincipal MyUserDetails userDetails) {

        User userPS = userDetails.getUser();
        Delivery deliveryPS = deliveryService.상품찾기(itemId);


        cartService.addCart(userPS, deliveryPS, count);

        ResponseDTO<?>responseDTO = new ResponseDTO<>();
        return ResponseEntity.ok().body(responseDTO);
    }

    // 장바구니 페이지 접속
    @GetMapping("/auth/cart/{id}")
    public ResponseEntity<?> userCartPage(@PathVariable("id") Long id,  @AuthenticationPrincipal MyUserDetails principalDetails) {

        // 로그인이 되어있는 유저의 id와 장바구니에 접속하는 id가 같아야 함
        if (principalDetails.getUser().getId() == id) {

                try {
                    User userPS = userService.회원찾기(id);
                    // 로그인 되어 있는 유저에 해당하는 장바구니 가져오기
                    Cart userCart = userPS.getCart();

                    System.out.println(userCart);


                    // 장바구니에 들어있는 아이템 모두 가져오기
                    List<CartItem> cartItemList = cartService.모든장바구니상품가져오기(userCart);


                    System.out.println(cartItemList);

                    // 장바구니에 들어있는 상품들의 총 가격
                    Integer totalPrice = 0;
                    for (CartItem cartitem : cartItemList) {
                        System.out.println(cartitem.getCount());
                        totalPrice += cartitem.getCount() * cartitem.getDelivery().getPrice();
                    }


                    CartResponseDTO cartResponseDTO = new CartResponseDTO(cartItemList, totalPrice, userCart.getCount(), userPS);


                    ResponseDTO<?> responseDTO = new ResponseDTO<>(cartResponseDTO);

                    return ResponseEntity.ok().body(responseDTO);
                }catch (Exception e){
                    System.out.println(e.getMessage());
                    return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
                }
        }
        // 로그인 id와 장바구니 접속 id가 같지 않는 경우
        else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }


    // 장바구니에서 물건 삭제
// 삭제하고 남은 상품의 총 개수
    @GetMapping("/auth/cart/delete/{id}/{cartItemId}")
    public ResponseEntity<?> deleteCartItem(@PathVariable("id") Long id, @PathVariable("cartItemId") Long cartItemId, @AuthenticationPrincipal MyUserDetails principalDetails) {
        // 로그인 유저 id와 장바구니 유저의 id가 같아야 함
        if (principalDetails.getUser().getId() == id) {
            // itemId로 장바구니 상품 찾기
            CartItem cartItemPS = cartService.카트상품찾기(cartItemId);
            cartService.카트상품삭제(cartItemId);

            User userPS = userService.회원찾기(id);

            Cart userCart = cartService.유저ID로카트찾기(id);
            // 장바구니에 들어있는 아이템 모두 가져오기
            List<CartItem> cartItemList = cartService.모든장바구니상품가져오기(userCart);

            // 갱신 된 장바구니에 들어있는 상품들의 총 가격
            Integer totalPrice = 0;
            Integer totalCount = 0;
            for (CartItem cartitem : cartItemList) {
                System.out.println(cartitem.getCount());
                totalPrice += cartitem.getCount() * cartitem.getDelivery().getPrice();
                totalCount += cartitem.getCount();
            }
            cartService.카트총수량수정(userCart,totalCount);

            System.out.println(userCart.getCount());

            CartResponseDTO cartResponseDTO = new CartResponseDTO(cartItemList, totalPrice, userCart.getCount(), userPS);

            ResponseDTO responseDTO = new ResponseDTO(cartResponseDTO);

            return ResponseEntity.ok().body(responseDTO);
        }
        // 로그인 id와 장바구니 삭제하려는 유저의 id가 같지 않는 경우
        else {
            ResponseDTO<?> responseDTO = new ResponseDTO<>(HttpStatus.NOT_FOUND,"로그인 유저정보가 세션 유저가 일치하지않습니다.",id);
            return ResponseEntity.status(HttpStatus.NOT_FOUND).body(responseDTO);
        }
    }


    @PostMapping("/auth/cart/change/{id}/{cartItemId}")
    public ResponseEntity<?> changeCountCartItem(@PathVariable("id") Long id, @PathVariable("cartItemId") Long cartItemId
            ,@RequestBody Integer count ,@AuthenticationPrincipal MyUserDetails principalDetails) {
        // 로그인 유저 id와 장바구니 유저의 id가 같아야 함
        if (principalDetails.getUser().getId() == id) {
            // itemId로 장바구니 상품 찾기

            System.out.println(count);

            cartService.카트아이템수량수정(cartItemId,count);

            CartItem cartItemPS = cartService.카트상품찾기(cartItemId);
            User userPS = userService.회원찾기(id);


            Cart userCart = cartService.유저ID로카트찾기(id);
            // 장바구니에 들어있는 아이템 모두 가져오기
            List<CartItem> cartItemList = cartService.모든장바구니상품가져오기(userCart);

            // 갱신 된 장바구니에 들어있는 상품들의 총 가격
            Integer totalPrice = 0;
            Integer totalCount = 0;
            for (CartItem cartitem : cartItemList) {
                System.out.println(cartitem.getCount());
                totalPrice += cartitem.getCount() * cartitem.getDelivery().getPrice();
                totalCount += cartitem.getCount();
            }
            // 해당 카트 아이템과 카트 아이템 총 수량 수정


            cartService.카트총수량수정(userCart,totalCount);

            Cart userCartPS = cartService.유저ID로카트찾기(id);

            System.out.println("보내기 직전 총 갯수: "+ userCartPS.getCount());
            CartResponseDTO cartResponseDTO = new CartResponseDTO(cartItemList, totalPrice, userCartPS.getCount(), userPS);

            ResponseDTO responseDTO = new ResponseDTO(cartResponseDTO);

            return ResponseEntity.ok().body(responseDTO);
        }
        // 로그인 id와 장바구니 삭제하려는 유저의 id가 같지 않는 경우
        else {
            ResponseDTO<?> responseDTO = new ResponseDTO<>(HttpStatus.NOT_FOUND,"로그인 유저정보가 세션 유저가 일치하지않습니다.",id);
            return ResponseEntity.status(HttpStatus.NOT_FOUND).body(responseDTO);
        }
    }

    @GetMapping("/auth/cart/delete/{id}/order/{orderId}")
    public ResponseEntity<?>deleteCart(@PathVariable("id") Long id,@PathVariable("orderId")String orderId
            , @AuthenticationPrincipal MyUserDetails userDetails) {
        if (userDetails.getUser().getId() == id) {
            String orderCode = orderId;
            User userPS = userService.회원찾기(id);
            System.out.println("카트삭제 전에 판매페이지용 주문서 등록");
            Order orderPS = orderService.판매자페이지주문서가져오기(orderCode);
            System.out.println(orderPS.getUserEmail());
            Cart userCart = userPS.getCart();


            sellerService.모든주문내역에추가(userCart,orderPS);
            cartService.카트삭제(userCart);
            ResponseDTO<?> responseDTO = new ResponseDTO<>();
            return ResponseEntity.ok().body(responseDTO);

        } else {
            ResponseDTO<?> responseDTO = new ResponseDTO<>(HttpStatus.NOT_FOUND, "로그인 유저정보가 세션 유저가 일치하지않습니다.", id);
            return ResponseEntity.status(HttpStatus.NOT_FOUND).body(responseDTO);
        }
    }

}


```

</details>


<details close>
<summary>CartService.java</summary>

<br>

```java
package com.macro.hjstore.service;


import com.macro.hjstore.core.annotation.MyLog;
import com.macro.hjstore.core.exception.Exception404;
import com.macro.hjstore.model.cart.Cart;
import com.macro.hjstore.model.cart.CartItem;
import com.macro.hjstore.model.cart.CartItemRepository;
import com.macro.hjstore.model.cart.CartRepository;
import com.macro.hjstore.model.deliveryProduct.Delivery;
import com.macro.hjstore.model.deliveryProduct.DeliveryRepository;
import com.macro.hjstore.model.softwareProduct.Software;
import com.macro.hjstore.model.softwareProduct.SoftwareRepository;
import com.macro.hjstore.model.user.User;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@RequiredArgsConstructor
@Service
public class CartService {

    private final CartRepository cartRepository;

    private final DeliveryRepository deliveryRepository;

    private final CartItemRepository cartItemRepository;

    // 장바구니 담기
    @Transactional
    public void addCart(User user, Delivery delivery, Integer count) {

        // 유저 id로 해당 유저의 장바구니 찾기
        Cart cart = cartRepository.findByUserId(user.getId()).orElse(null);
        // 장바구니가 존재하지 않는다면
        if (cart == null) {
            cart = Cart.createCart(user);
            cartRepository.save(cart);
        }

        Delivery deliveryPS = deliveryRepository.findById(delivery.getId())
                .orElseThrow(() -> new Exception404("상품을 찾을 수 없습니다."));

        System.out.println("상품 찾기 성공");


        CartItem cartItem = cartItemRepository.findByCartIdAndItemId(cart.getId(), deliveryPS.getId())
                .orElse(null);

        // 상품이 장바구니에 존재하지 않는다면 카트상품 생성 후 추가
        if (cartItem == null) {
            cartItem = CartItem.createCartItem(cart, deliveryPS, count);
            cartItemRepository.save(cartItem);
        }
        // 상품이 장바구니에 이미 존재한다면 수량만 증가
        else {
            CartItem update = cartItem;
            update.setCart(cartItem.getCart());
            update.setDelivery(cartItem.getDelivery());
            update.addCount(count);
            update.setCount(update.getCount());
            cartItemRepository.save(update);
        }
        System.out.println(cart.getCount()+" "+ count);
        System.out.println(cart.getCount() instanceof Integer);

        // 카트 상품 총 개수 증가
        cart.setCount(cart.getCount() + count);

    }

    @MyLog
    public List<CartItem> 모든장바구니상품가져오기(Cart cart) {
        List<CartItem>cartItemList = cartItemRepository.findByCartId(cart.getId());
        return cartItemList;
    }

    @MyLog
    public CartItem 카트상품찾기(Long cartItemId){
        CartItem cartItemPS = cartItemRepository.findById(cartItemId)
                .orElseThrow(() -> new Exception404("장바구니 상품을 찾을 수 없습니다."));
        return cartItemPS;
    }

    @MyLog
    public void 카트상품삭제(Long cartItemId){
        cartItemRepository.deleteById(cartItemId);
    }

    @MyLog
    public Cart 유저ID로카트찾기(Long userId){
        Cart cartPS = cartRepository.findByUserId(userId)
                .orElseThrow(() -> new Exception404("해당 유저의 장바구니를 찾을 수 없습니다."));
        return cartPS;
    }

    @MyLog
    public void 카트아이템수량수정(Long cartItemId, Integer count){
        CartItem cartItemPS = cartItemRepository.findById(cartItemId)
                .orElseThrow(() -> new Exception404("장바구니 상품을 찾을 수 없습니다."));
        System.out.println("변경전 : "+cartItemPS.getCount());
        cartItemPS.setCount(count);
        System.out.println("변경후 : "+cartItemPS.getCount());
        cartItemRepository.save(cartItemPS);
    }

    @MyLog
    public void 카트총수량수정(Cart userCart,Integer totalCount){
        userCart.setCount(totalCount);
        cartRepository.save(userCart);
    }

    @MyLog
    public void 카트삭제(Cart cart){
        System.out.println("카트삭제직전!!");
        cartRepository.delete(cart);
    }
}


```

</details>


<details close>
<summary>Cart.java</summary>

<br>

```java
package com.macro.hjstore.model.cart;

import com.macro.hjstore.model.order.Order;
import com.macro.hjstore.model.seller.Seller;
import com.macro.hjstore.model.user.User;
import lombok.*;

import javax.persistence.*;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Collectors;

@Builder
@NoArgsConstructor
@AllArgsConstructor
@Getter
@Setter
@Entity
@Table(name = "cart_tb")
public class Cart {


    @Id
    @Column(name = "cart_id")
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @OneToOne(fetch = FetchType.LAZY)
    @JoinColumn(name="user_id") // 무한 참조
    private User user; // 구매자

    @Column(name = "count")
    private Integer count; // 카트에 담긴 총 상품 개수

    @OneToMany(mappedBy = "cart",fetch = FetchType.EAGER, cascade = CascadeType.REMOVE, orphanRemoval = true)
    private List<CartItem> cartItems = new ArrayList<>();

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

    public static Cart createCart(User user) {
        Cart cart = new Cart();
        cart.setCount(0);
        cart.setUser(user);
        return cart;
    }

    public List<Seller> orderList(Order order){
        List<Seller>orders = this.cartItems
                .stream().map(cartItem -> new Seller(
                        cartItem.getDelivery().getUserId()
                        ,cartItem.getCount()
                        ,cartItem.getDelivery().getPrice()*cartItem.getCount()
                        ,true
                        ,order.getReceiveAddress()
                        ,order.getUserEmail()
                        ,order.getTel()
                        ,order.getOrderCode()
                        ,cartItem.getDelivery().getName()
                        ,cartItem.getOption()))
                .collect(Collectors.toList());
        return orders;
    }

}

```

</details>


<details close>
<summary>CartItem.java</summary>

<br>

```java
package com.macro.hjstore.model.cart;

import com.macro.hjstore.model.deliveryProduct.Delivery;
import lombok.*;

import javax.persistence.*;

@Builder
@NoArgsConstructor
@AllArgsConstructor
@Getter
@Setter
@Entity
@Table(name = "cart_item_tb")
public class CartItem {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.EAGER)
    @JoinColumn(name="cart_id")
    private Cart cart;

    @ManyToOne(fetch = FetchType.EAGER)
    @JoinColumn(name="delivery_id")
    private Delivery delivery;

    private String option;

    @Column(name = "count")
    private Integer count; // 상품 개수

    public static CartItem createCartItem(Cart cart, Delivery delivery, Integer amount) {
        CartItem cartItem = new CartItem();
        cartItem.setCart(cart);
        cartItem.setDelivery(delivery);
        cartItem.setCount(amount);
        return cartItem;
    }

    // 이미 담겨있는 물건 또 담을 경우 수량 증가
    public void addCount(Integer count) {
        this.count += count;
    }

}

```

</details>


<details close>
<summary>CartRepository.java</summary>

<br>

```java
package com.macro.hjstore.model.cart;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.Optional;


public interface CartRepository extends JpaRepository<Cart, Long> {

    @Query("select c from Cart c where c.user.id = :userId")
    Optional<Cart> findByUserId(@Param("userId") Long userId);
}


```

</details>


<details close>
<summary>CartItemRepository.java</summary>

<br>

```java
package com.macro.hjstore.model.cart;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.List;
import java.util.Optional;

public interface CartItemRepository extends JpaRepository<CartItem,Long> {

    @Query("select ci from CartItem ci where ci.cart.id = :cartId and ci.delivery.id = :deliveryId " )
    Optional<CartItem> findByCartIdAndItemId(@Param("cartId") Long cartId, @Param("deliveryId") Long deliveryId);

    @Query("select ci from CartItem ci where ci.cart.id = :cartId order by ci.id desc")
    List<CartItem> findByCartId(@Param("cartId") Long cartId);


}


```

</details>



***


<details close>
<summary>Cart.jsx</summary>

<br>

```js
import React, {lazy, useEffect, useState} from "react";
import { Link } from "react-router-dom";

import { ReactComponent as IconChevronRight } from "bootstrap-icons/icons/chevron-right.svg";
import { ReactComponent as IconChevronLeft } from "bootstrap-icons/icons/chevron-left.svg";
import { ReactComponent as IconTruck } from "bootstrap-icons/icons/truck.svg";
import {useNavigate} from "react-router-dom";

import axios from "../Request/RequestConfig";


const CartProduct = lazy(() => import("./CartProduct"))

const CouponApplyForm = lazy(() =>
    import("../../components/others/CouponApplyForm")
);

const CartView = () => {
  const navigate = useNavigate();
  const [itemList, setItemList] = useState([]);
  const [totalCount, setTotalCount] = useState(0);
  const [totalPrice, setTotalPrice] = useState(0);
  const [discountTotalPrice, setDiscountTotalPrice] = useState(totalPrice);

  const onSubmitApplyCouponCode = async (values) => {
    alert(JSON.stringify(values));
  };

  useEffect(() => {
    onCartPage();
  }, []);




  const handleCountChange = async(cartItem, count) => {

    try {
      const accessToken = localStorage.getItem('accessToken');
      const refreshToken = localStorage.getItem('refreshToken');
      const userId = sessionStorage.getItem('userData2'); // 현재 로그인중인 userId
      console.log(userId);

      const id = userId;
      const cartItemId = cartItem;
      const changeCount = count;

      console.log(cartItemId,changeCount);

      if (accessToken && refreshToken) {
        const response = await axios.post(`/auth/cart/change/${id}/${cartItemId}`,JSON.stringify(changeCount) ,{
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${accessToken}`,
            'RefreshToken': `Bearer ${refreshToken}`,
          },
        });

        if (response.status == 200) {
          const data = await response.data.data;
          setItemList(data.deliveryList);
          console.log(data.totalCount);
          setTotalCount(data.totalCount);
          setTotalPrice(data.totalPrice);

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
      alert('삭제가 정상적으로 동작하지 않았습니다..');
      navigate('/cart');
    }
  }


  const handleDelete = async(event) => {

    try {
      const accessToken = localStorage.getItem('accessToken');
      const refreshToken = localStorage.getItem('refreshToken');
      const userId = sessionStorage.getItem('userData2'); // 현재 로그인중인 userId
      console.log(userId);

      const id = userId;
      const cartItemId = event;

      if (accessToken && refreshToken) {
        const response = await axios.get(`/auth/cart/delete/${id}/${cartItemId}`, {
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${accessToken}`,
            'RefreshToken': `Bearer ${refreshToken}`,
          },
        });

        if (response.status == 200) {
          const data = await response.data.data;
          alert('삭제성공');
          setItemList(data.deliveryList);
          setTotalCount(data.totalCount);
          setTotalPrice(data.totalPrice);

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
      alert('삭제가 정상적으로 동작하지 않았습니다..');
      navigate('/cart');
    }
  }




  const onCartPage = async () => {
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
          setTotalCount(data.totalCount);
          setTotalPrice(data.totalPrice);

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


  return (
      <React.Fragment>
        <div className="bg-secondary border-top p-4 text-white mb-3">
          <h1 className="display-6 text-center">Shopping Cart</h1>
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
                          <CartProduct
                              item={item}
                              handleDelete={handleDelete}
                              handleCountChange={handleCountChange}
                          />
                          </tbody>
                      )
                    })}
                  </table>
                </div>
                <div className="card-footer">
                  <Link to="/purchasePage" className="btn btn-primary float-end">
                    Make Purchase <IconChevronRight className="i-va" />
                  </Link>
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
            <div className="col-md-3">
              <div className="card mb-3">
                <div className="card-body">
                  <CouponApplyForm onSubmit={onSubmitApplyCouponCode} />
                </div>
              </div>
              <div className="card">
                <div className="card-body">
                  <dl className="row border-bottom">
                    <dt className="col-6">Total price:</dt>
                    <dd className="col-6 text-end">{totalPrice}</dd>

                    <dt className="col-6 text-success">Total product:</dt>
                    <dd className="col-6 text-success text-end">{totalCount}</dd>
                    <dt className="col-6 text-success">
                      Coupon:{" "}
                      <span className="small text-muted">EXAMPLECODE</span>{" "}
                    </dt>
                    <dd className="col-6 text-success text-end">""</dd>
                  </dl>
                  <dl className="row">
                    <dt className="col-6">Total:</dt>
                    <dd className="col-6 text-end  h5">
                      <strong>{discountTotalPrice? discountTotalPrice:totalPrice}</strong>
                    </dd>
                  </dl>
                  <hr />
                  <p className="text-center">
                    <img
                        src="../../images/payment/payments.webp"
                        alt="..."
                        height={26}
                        width={120}
                    />
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
        <div className="bg-light border-top p-4">
          <div className="container">
            <h6>Payment and refund policy</h6>
            <p>
              대금 결제 및 정산 방식 관련 전자금융거래법, 여신전문금융업법, 외국환거래법 등 규제의 준수(특히, 판매법인과 쇼핑몰운영법인이 다른 경우나 해외법인이 관련되어 있는 경우, 전자금융업 license 및/또는 외국환업무 license 필요 여부를 포함하여 보다 면밀한 검토가 필요함)
              제3자의 결제서비스(전자지급결제대행, 에스크로, 통신과금 등)를 이용하는 경우 제3자의 license 구비 여부 및 관련 규제 준수 여부 등 검토
              포인트 등을 지급하는 경우, 선불전자지급수단 license 필요 여부 등 검토
            </p>
            <p>
              온라인 쇼핑몰 회원가입 및 고객안내 등 과정에서 개인정보를 수집·이용하거나 수집된 개인정보를 제3자에 제공 또는 처리위탁하는 업무, 고객에 대한 광고성 정보 전송, 휴면고객 정보 관리 등을 처리하는 과정에서 통상적으로 다음의 규제 준수 여부가 문제가 됩니다.

              개인정보 수집·이용, 제공, 위탁 등에 필요한 고지 및 동의취득 준수 여부(선택동의·필수동의 항목의 구분 포함)
              행태정보1 처리 및 온라인 맞춤형 광고 관련 유의사항
              광고성 정보 전송 시 준수하여야 하는 절차 점검
              개인정보 처리방침 및 이용약관 고지
              장기 미이용 고객의 개인정보 분리보관 내지 파기 의무 준수여부
              매출액 및 이용자 규모에 따라 정보보호관리체계(ISMS) 인증 필요 여부 검토
              정보보호최고책임자(CISO) 및 개인정보보호책임자(CPO) 자격요건 검토 및 지정∙신고
            </p>
          </div>
        </div>
      </React.Fragment>
  );
};

export default CartView;


```

</details>


<details close>
<summary>CartProduct.jsx</summary>

<br>

```js
import React, {useEffect, useState} from "react";
import {Link} from "react-router-dom";
import {FontAwesomeIcon} from "@fortawesome/react-fontawesome";
import {faMinus, faPlus} from "@fortawesome/free-solid-svg-icons";
import {ReactComponent as IconHeartFill} from "bootstrap-icons/icons/heart-fill.svg";
import {ReactComponent as IconTrash} from "bootstrap-icons/icons/trash.svg";


const CartProduct = (props) => {

    const {item, handleDelete, handleCountChange} = props;
    const [count, setCount] = useState(item.count);
    const [cartItemId, setCartItemId] = useState(item.cartItemId);
    console.log("카트 프로덕트 진입");

    console.log(item);

    useEffect(() => {
        if(count==0){
            handleDelete(cartItemId);
        }else{
            handleCountChange(cartItemId, count);
        }
    }, [count])

    const onCountUp = async () => {
        setCount(count + 1);
    }

    const onCountDown = async () => {
        setCount(count - 1);
    }

    const onChangeValue = async (event) => {
        setCount(event.target.value - 0);
    }

    const onClickDelete = async () => {
        handleDelete(cartItemId);
    }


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
            </td>
            <td>
                <var className="price">{item.price}</var>
                <small className="d-block text-muted">
                    {item.discountPrice}
                </small>
            </td>
            <td className="text-end">
                <button className="btn btn-sm btn-outline-danger" onClick={onClickDelete}>
                    <IconTrash className="i-va"/>
                </button>
            </td>
        </tr>
    )
}
export default CartProduct;

```

</details>



***
### 📷View

<details close>
<summary>Image</summary>

<br>

![2023-08-11 01 56 54](https://github.com/gamjagogi/hjStore/assets/110292164/3cb3a0a5-b3c4-4d1b-8f56-4a8920e05341)


</details>