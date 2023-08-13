# 📌Question

### ✔️QA 게시판
- 해당 게시판에서 판매자 권한 신청, 배송 관련 QA 등 로그인 유저 작성가능한 게시판
- 카테고리 All, 판매자 신청
- 페이징, 최신 글이 제일 앞으로 오게 정렬
- 상세 페이지, 댓글 기능 구현 ( 댓글 페이징, 최신 댓글이 제일 앞으로 오게 정렬, 댓글 수정, 삭제)
- 검색 기능 지원, DB에 저장된 게시글 객체의 제목에서, 검색 keyword가 포함된 글을 꺼내서 출력
- 판매자 권한은 DB를 통해 수정해서 줄 수 있다.

### 💻 code

<details close>
<summary>QuestionController.java</summary>

<br>

```java
package com.macro.hjstore.controller;

import com.macro.hjstore.core.auth.session.MyUserDetails;
import com.macro.hjstore.core.exception.Exception400;
import com.macro.hjstore.core.exception.Exception404;
import com.macro.hjstore.dto.ResponseDTO;
import com.macro.hjstore.dto.board.BoardRequest;
import com.macro.hjstore.dto.board.BoardResponse;
import com.macro.hjstore.dto.shop.DeliveryRequestDTO;
import com.macro.hjstore.dto.shop.DeliveryResponseDTO;
import com.macro.hjstore.model.board.Board;
import com.macro.hjstore.model.comment.Comment;
import com.macro.hjstore.model.comment.QuestionComment;
import com.macro.hjstore.model.deliveryProduct.Delivery;
import com.macro.hjstore.model.question.Question;
import com.macro.hjstore.model.user.User;
import com.macro.hjstore.service.BoardService;
import com.macro.hjstore.service.QuestionService;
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
public class QuestionController {

    private final QuestionService questionService;

    private final UserService userService;

    @GetMapping("/auth/question/{id}")
    public ResponseEntity<?> mainPage(
            @PathVariable("id") Long id, @AuthenticationPrincipal MyUserDetails userDetails) {
        if (userDetails.getUser().getId() == id) {

            List<BoardResponse.QuestionBoard> questionBoardList = questionService.게시글목록보기();
            ResponseDTO<?> responseDTO = new ResponseDTO<>(questionBoardList);
            return ResponseEntity.ok().body(responseDTO);
        } else {
            throw new Exception404("시큐리티 유저와 로그인 유저가 일치하지 않습니다.");
        }
    }

    @GetMapping("/auth/question/seller/{id}")
    public ResponseEntity<?> requestSeller(@PathVariable("id") Long id, @AuthenticationPrincipal MyUserDetails userDetails) {
        if (userDetails.getUser().getId() == id) {
            String category = "RequestSeller";
            List<BoardResponse.QuestionBoard> categoryList = questionService.category목록보기(category);
            System.out.println(categoryList);
            ResponseDTO<?> responseDTO = new ResponseDTO<>(categoryList);
            return ResponseEntity.ok().body(responseDTO);
        } else {
            throw new Exception404("시큐리티 유저와 로그인 유저가 일치하지 않습니다.");
        }
    }


    @GetMapping("/auth/question/detail/{id}")
    public ResponseEntity<?> detail(@PathVariable("id") Long id) {
        BoardResponse.QuestionDetail detailDTO = questionService.게시글상세보기(id);
        ResponseDTO responseDTO = new ResponseDTO(detailDTO);
        return ResponseEntity.ok().body(responseDTO);
    }

    @PostMapping("/auth/question/save")
    public ResponseEntity<?> savePost(@RequestBody @Valid BoardRequest.QuestionSaveIn saveInDTO
            , @AuthenticationPrincipal MyUserDetails userDetails, Errors errors) {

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

        try {
            User userPS = userDetails.getUser();
            Question questionPS = saveInDTO.toQuestionEntity(userPS);
            questionService.글작성하기(questionPS);
        } catch (Exception e) {
            throw new Exception400("userDetails 아니면 글작성하기에서 문제될수도! ", "MyUserDetails내에 user객체를 찾을 수가 없습니다.");
        }
        ResponseDTO<?> responseDTO = new ResponseDTO<>();
        return ResponseEntity.ok().body(responseDTO);
    }


    @PostMapping("/auth/question/update/{id}")
    public ResponseEntity<?> update(@PathVariable("id") Long id, @RequestBody @Valid BoardRequest.QuestionUpdateIn updateDTO, @AuthenticationPrincipal MyUserDetails userDetails, Errors errors) {
        if (userDetails.getUser().getId() == id) {
            try {
                Question questionPS = questionService.보드ID로글찾기(updateDTO.getBoardId());

                if (questionPS.getUser().getId() != id) {
                    return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
                }

                questionService.게시글수정하기(questionPS,id,updateDTO);


                ResponseDTO<?> responseDTO = new ResponseDTO<>();
                return ResponseEntity.ok().body(responseDTO);
            }catch (Exception e){
                System.out.println(e.getMessage());
                return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
            }
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @GetMapping("/auth/question/search")
    public ResponseEntity<?>search(@RequestParam("keyword")String keyword){
        try {
            List<BoardResponse.QuestionBoard>userBoardList = questionService.검색(keyword);
            ResponseDTO<?>responseDTO = new ResponseDTO<>(userBoardList);
            return ResponseEntity.ok().body(responseDTO);
        }catch (Exception e){
            System.out.println(e.getMessage());
            return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
        }
    }

    @PostMapping("/auth/question/delete/{id}/{userId}")
    public ResponseEntity<?> delete(@PathVariable("id") Long id,@PathVariable("userId")Long userId,@AuthenticationPrincipal MyUserDetails userDetails){

        if (userDetails.getUser().getId() == userId) {
            try {
                System.out.println("삭제 전!");
                questionService.글삭제하기(id);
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

    @PostMapping("/auth/question/comment/save/{userId}/{boardId}")
    public ResponseEntity<?> createComment(@PathVariable("userId")Long userId,@PathVariable("boardId")Long boardId,@RequestBody BoardRequest.CreateComment comment,@AuthenticationPrincipal MyUserDetails userDetails,Errors errors){
        if (userDetails.getUser().getId() == userId) {
            System.out.println("댓글작성진입!!");
            User userPS = userService.회원찾기(userId);
            Question questionPS = questionService.보드ID로글찾기(boardId);
            QuestionComment commentPS = comment.toQuestionEntity(userPS,questionPS);
            questionService.댓글저장하기(commentPS);
            return ResponseEntity.ok().build();
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @PostMapping("/auth/question/comment/update/{userId}/{boardId}/{commentId}")
    public ResponseEntity<?> updateComment(@PathVariable("userId")Long userId,@PathVariable("boardId")Long boardId,@PathVariable("commentId")Long commentId,@RequestBody BoardRequest.UpdateComment comment,@AuthenticationPrincipal MyUserDetails userDetails,Errors errors){
        if (userDetails.getUser().getId() == userId) {
            User userPS = userService.회원찾기(userId);
            Question questionPS = questionService.보드ID로글찾기(boardId);
            QuestionComment commentPS = questionService.댓글찾기(commentId);
            QuestionComment updatedCommentPS = comment.toQuestionEntity(commentPS,userPS,questionPS);
            questionService.댓글저장하기(updatedCommentPS);
            return ResponseEntity.ok().build();
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @GetMapping("/auth/question/comment/delete/{userId}/{commentId}")
    public ResponseEntity<?> deleteComment(@PathVariable("userId")Long userId,@PathVariable("commentId")Long commentId,@AuthenticationPrincipal MyUserDetails userDetails){
        if (userDetails.getUser().getId() == userId) {
            System.out.println("댓삭 진입!");
            QuestionComment commentPS = questionService.댓글찾기(commentId);
            questionService.댓글삭제하기(commentPS);
            return ResponseEntity.ok().build();
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }


}


```

</details>


<details close>
<summary>QuestionService.java</summary>

<br>

```java
package com.macro.hjstore.service;

import com.macro.hjstore.core.annotation.MyLog;
import com.macro.hjstore.core.exception.Exception404;
import com.macro.hjstore.dto.board.BoardRequest;
import com.macro.hjstore.dto.board.BoardResponse;
import com.macro.hjstore.dto.shop.DeliveryResponseDTO;
import com.macro.hjstore.model.board.Board;
import com.macro.hjstore.model.board.BoardJPQLRepository;
import com.macro.hjstore.model.board.BoardRepository;
import com.macro.hjstore.model.comment.Comment;
import com.macro.hjstore.model.comment.QuestionComment;
import com.macro.hjstore.model.comment.QuestionCommentRepository;
import com.macro.hjstore.model.deliveryProduct.Delivery;
import com.macro.hjstore.model.question.Question;
import com.macro.hjstore.model.question.QuestionJPQLRepository;
import com.macro.hjstore.model.question.QuestionRepository;
import com.macro.hjstore.model.user.User;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.stream.Collectors;

@Transactional(readOnly = true)
@RequiredArgsConstructor
@Service
public class QuestionService {

    private final QuestionJPQLRepository questionJPQLRepository;

    private final QuestionRepository questionRepository;

    private final UserService userService;

    private final QuestionCommentRepository questionCommentRepository;

    @MyLog
    public List<BoardResponse.QuestionBoard> 게시글목록보기(){
        try {
            List<Question> boardList = questionRepository.findAllBySorted();
            List<BoardResponse.QuestionBoard>userBoardList = boardList.stream()
                    .map(question -> new BoardResponse.QuestionBoard(question)).collect(Collectors.toList());

            return userBoardList;
        }catch (Exception e){
            System.out.println(e.getMessage());
            throw new Exception404("게시글이 존재하지 않습니다.");
        }
    }


    @MyLog
    public List<BoardResponse.QuestionBoard> category목록보기(String category) throws Exception404{

        try {
            List<Question> questionList = questionRepository.findByCategory(category);
            List<BoardResponse.QuestionBoard> newList = questionList.stream()
                    .map(question -> new BoardResponse.QuestionBoard(question)).collect(Collectors.toList());
            return newList;
        }catch (Exception e) {
            System.out.println(e.getMessage());
            throw new Exception404("게시글을 찾을 수 없습니다.");
        }
    }

    @MyLog
    public BoardResponse.QuestionDetail 게시글상세보기(Long id){
        Question boardPS = questionRepository.findByIdFetchUser(id)
                .orElseThrow(() -> new Exception404("해당 게시글을 찾을 수가 없습니다."));
        List<BoardResponse.Comments>comments = boardPS.getCommentList().stream().map(comment -> new BoardResponse.Comments(comment)).collect(Collectors.toList());
        BoardResponse.QuestionDetail detailDTO = new BoardResponse.QuestionDetail(id,
                boardPS.getTitle(),boardPS.getContent(),boardPS.getThumbnail(),boardPS.getUser().getUsername(),boardPS.getCategory(),boardPS.getUser().getId(),comments);
        return detailDTO;
    }

    @MyLog
    public void 글작성하기(Question question){
        questionRepository.save(question);
    }

    @MyLog
    public Question 보드ID로글찾기(Long boardId){
        Question questionPS = questionRepository.findById(boardId)
                .orElseThrow(() -> new Exception404("해당 글을 찾을 수 없습니다!"));
        return questionPS;
    }

    @MyLog
    @Transactional
    public void 게시글수정하기(Question question,Long userId, BoardRequest.QuestionUpdateIn update){
        User userPS =  userService.회원찾기(userId);
        System.out.println("수정한 게시글 제목: "+update.getTitle());
        Question questionPS = update.toQuestionUpdateEntity(question,userPS);
        questionRepository.save(questionPS);
    }

    @MyLog
    @Transactional
    public List<BoardResponse.QuestionBoard>검색(String keyword) throws Exception404{
        List<Question> boardList = questionJPQLRepository.findAllByKeyword(keyword);
        List<BoardResponse.QuestionBoard>userBoardList = boardList.stream()
                .map(board -> new BoardResponse.QuestionBoard(board)).collect(Collectors.toList());
        return userBoardList;
    }

    @MyLog
    @Transactional
    public void 글삭제하기(Long id){
        Question boardPS = questionRepository.findById(id)
                .orElseThrow(() -> new Exception404("해당 글을 찾을 수 없습니다."));
        System.out.println("해당 글찾기 완료, 삭제직전!!!!!");
        questionRepository.delete(boardPS);
    }

    @MyLog
    @Transactional
    public void 댓글저장하기(QuestionComment comment){
        questionCommentRepository.save(comment);
    }

    @MyLog
    @Transactional
    public QuestionComment 댓글찾기(Long commentId){
        QuestionComment commentPS = questionCommentRepository.findById(commentId)
                .orElseThrow(() -> new Exception404("댓글을 찾을 수 없습니다."));
        return commentPS;
    }


    @MyLog
    @Transactional
    public void 댓글삭제하기(QuestionComment comment){
        questionCommentRepository.delete(comment);
    }
}


```

</details>


<details close>
<summary>Question.java</summary>

<br>

```java
package com.macro.hjstore.model.question;

import com.macro.hjstore.model.comment.Comment;
import com.macro.hjstore.model.comment.QuestionComment;
import com.macro.hjstore.model.user.User;
import lombok.AccessLevel;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;

import javax.persistence.*;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

// 저장할 필요가 있는건 tb로 만든다.


@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Getter
@Table(name = "question_tb")
@Entity
public class Question {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private User user;

    @Column(nullable = false, length = 60)
    private String title;

    @Lob
    @Column(nullable = false)
    private String content;

    @Column(nullable = true)
    private String thumbnail;

    @Column(name = "category")
    private String category;


    @OneToMany(mappedBy = "question",fetch = FetchType.LAZY, cascade = CascadeType.REMOVE, orphanRemoval = true)
    @OrderBy("createdAt DESC")
    private List<QuestionComment> commentList = new ArrayList<>();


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
    public Question(Long id, User user, String title, String content, String thumbnail,String category ,LocalDateTime createdAt, LocalDateTime updatedAt) {
        this.id = id;
        this.user = user;
        this.title = title;
        this.content = content;
        this.thumbnail = thumbnail;
        this.createdAt = createdAt;
        this.updatedAt = updatedAt;
        this.category = category;
    }
}


```

</details>


<details close>
<summary>QuestionJPQLRepository.java</summary>

<br>

```java
package com.macro.hjstore.model.question;

import com.macro.hjstore.model.board.Board;
import com.macro.hjstore.model.question.Question;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.PageRequest;
import org.springframework.stereotype.Repository;

import javax.persistence.EntityManager;
import java.util.List;

@RequiredArgsConstructor
@Repository
public class QuestionJPQLRepository {
    private final EntityManager em;
    private final int size = 8;

    public Page<Question> findAll(int page) {
        int startPosition = page*size;
        List<Question> boardListPS = em.createQuery("select b from Question b join fetch b.user order by b.id asc")
                .setFirstResult(startPosition) // startPosition
                .setMaxResults(size) // size
                .getResultList();
        Long totalCount = em.createQuery("select count(b) from Question b", Long.class).getSingleResult();
        return new PageImpl<>(boardListPS, PageRequest.of(page, size), totalCount);
    }

    public Page<Question> findAllByKeyword(int page, String keyword) {
        int startPosition = page*size;
        List<Question> boardListPS = em.createQuery("select b from Question b join fetch b.user where b.title like :keyword order by b.id desc")
                .setParameter("keyword", "%" + keyword + "%")
                .setFirstResult(startPosition) // startPosition
                .setMaxResults(size) // size
                .getResultList();
        Long totalCount = em.createQuery("select count(b) from Question b where b.title like :keyword", Long.class)
                .setParameter("keyword", "%" + keyword + "%")
                .getSingleResult();
        return new PageImpl<>(boardListPS, PageRequest.of(page, size), totalCount);
    }


    public List<Question> findAllByKeyword(String keyword) {
        List<Question> questionListPS = em.createQuery("select b from Question b where b.title like :keyword or b.content like :keyword")
                .setParameter("keyword", "%" + keyword + "%")
                .getResultList();
        return questionListPS;
    }
}

```

</details>


<details close>
<summary>QuestionRepository.java</summary>

<br>

```java
package com.macro.hjstore.model.question;


import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.List;
import java.util.Optional;


public interface QuestionRepository extends JpaRepository<Question,Long> {

    @Query("select b from Question b join fetch b.user where b.id = :id")
    Optional<Question> findByIdFetchUser(@Param("id") Long id);

    @Query("select b from Question b order by b.id desc")
    List<Question> findAllBySorted();

    @Query("select b from Question b where b.category =:category order by b.id desc ")
    List<Question> findByCategory(@Param("category") String category);

}


```

</details>


<details close>
<summary>Question.java</summary>

<br>

```java
package com.macro.hjstore.model.question;

import com.macro.hjstore.model.comment.Comment;
import com.macro.hjstore.model.comment.QuestionComment;
import com.macro.hjstore.model.user.User;
import lombok.AccessLevel;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;

import javax.persistence.*;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

// 저장할 필요가 있는건 tb로 만든다.


@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Getter
@Table(name = "question_tb")
@Entity
public class Question {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private User user;

    @Column(nullable = false, length = 60)
    private String title;

    @Lob
    @Column(nullable = false)
    private String content;

    @Column(nullable = true)
    private String thumbnail;

    @Column(name = "category")
    private String category;


    @OneToMany(mappedBy = "question",fetch = FetchType.LAZY, cascade = CascadeType.REMOVE, orphanRemoval = true)
    @OrderBy("createdAt DESC")
    private List<QuestionComment> commentList = new ArrayList<>();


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
    public Question(Long id, User user, String title, String content, String thumbnail,String category ,LocalDateTime createdAt, LocalDateTime updatedAt) {
        this.id = id;
        this.user = user;
        this.title = title;
        this.content = content;
        this.thumbnail = thumbnail;
        this.createdAt = createdAt;
        this.updatedAt = updatedAt;
        this.category = category;
    }
}


```

</details>



***



<details close>
<summary>QuestionBoard.js</summary>

<br>

```js
import React, {useState, useEffect} from 'react';
import {Container} from "../../components/Styles/Container/Container.style";
import {useLocation, useNavigate} from "react-router-dom";
import Pagination from 'react-bootstrap/Pagination';
import ListGroup from 'react-bootstrap/ListGroup';
import Image from 'react-bootstrap/Image';
import axios from '../Request/RequestConfig.js';
import Paging from "../../components/Paging";
import QuestionBoardCategoryConfig from "./category/QuestionBoardCategoryConfig";


const QuestionBoard = () => {
    const [loginError, setLoginError] = useState('');
    const [currentPage, setCurrentPage] = useState(1);
    const [currentProducts, setCurrentProducts] = useState([]);
    const [totalPages, setTotalPages] = useState(null);
    const [totalItems, setTotalItems] = useState(0);
    const [selectedValue, setSelectedValue] = useState(1);
    const [keyword, setKeyword] = useState('');
    const navigate = useNavigate();
    const userId = sessionStorage.getItem('userData2');

    const commentRowStyle = {
        wordWrap: 'break-word', // 긴 텍스트를 자동으로 줄바꿈
        whiteSpace: 'pre-wrap', // 줄바꿈과 공백을 유지하도록 설정
    };

    useEffect(() => {
        handlePage().then((products) => {
            console.log(products.length);
            setTotalItems(products.length);

            // 현재 페이지를 1로 설정하여 1페이지의 상품들만 보여줌
            setCurrentPage(1);

            // 1페이지의 상품들만 설정
            setCurrentProducts(products.slice(0, 9));

        })
            .catch((error) => {
                console.error('Error occurred while fetching products:', error);
                alert('로그인이 필요합니다.');
                return navigate('/');
            })
        return;
    }, []);


    const onPageChanged = (page) => {
        handlePage().then((products) => {
            const {currentPage, totalPages, pageLimit} = page;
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

    const handlePage = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const userId = sessionStorage.getItem('userData2');
            console.log(userId);
            const id = userId;

            if (accessToken && refreshToken) {
                const response = await axios.get(`/auth/question/${id}`, {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    const data = await response.data.data;
                    console.log(data);
                    return data;
                } else {
                    console.error("게시글을 가져오지 못했습니다.");
                }
            } else {
                console.error("로그인이 필요합니다.");
                setLoginError('로그인이 필요합니다.');
            }
        } catch (error) {
            console.error('에러발생..', error);
            setLoginError('에러 발생.');
        }
    };

    const handlePosting = () => {
        navigate('/question/editor');
    }

    // 선택한 값을 처리하는 함수
    const handleSelectChange = (event) => {
        const selectedValue = event.target.value;
        setSelectedValue(selectedValue);

        // 여기서 특정 메서드를 실행하면 됩니다.
        if (selectedValue === "2") {
            // 판매자 신청을 선택했을 때 실행할 메서드를 호출
            QuestionBoardCategoryConfig("RequestSeller")
                .then((products) => {
                console.log(products.length);
                setTotalItems(products.length);

                // 현재 페이지를 1로 설정하여 1페이지의 상품들만 보여줌
                setCurrentPage(1);

                // 1페이지의 상품들만 설정
                setCurrentProducts(products.slice(0, 9));
            }).catch((error) => {
                console.error('Error occurred while fetching products:', error);
            });
        }else{
            handlePage().then((products) => {
                console.log(products.length);
                setTotalItems(products.length);

                // 현재 페이지를 1로 설정하여 1페이지의 상품들만 보여줌
                setCurrentPage(1);

                // 1페이지의 상품들만 설정
                setCurrentProducts(products.slice(0, 9));

            })
                .catch((error) => {
                    console.error('Error occurred while fetching products:', error);
                })
        }
    };


    const handleSubmit = async (e) => {
        e.preventDefault();
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const response = await axios.get(`/auth/question/search?keyword=${keyword}`, {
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


    const onSearching = (props) => {
        const value = props.target.value;
        console.log(value);
        setKeyword(value);
    }




    return (
        <Container fluid style={commentRowStyle}>
            <header style={{marginTop:'30px'}}>
                <h1 style={{fontSize:'80px'}}> QA게시판 </h1>
            </header>
            <div style={{display: 'flex', justifyContent: 'flex-end'}}>
                <input type="text" placeholder="Search" name="search" onChange={onSearching}/>
                <button onClick={handleSubmit} style={{marginLeft: '0.5em'}}>Search</button>

            </div>
            <div style={{display: 'flex', justifyContent: 'flex-end', marginTop: '0.5em',marginBottom:'1em'}}>
                <select className="form-select mw-180 float-start" aria-label="Default select" value={selectedValue} onChange={handleSelectChange}>
                    <option value={1}>All</option>
                    <option value={2} >판매자 신청</option>
                </select>
                    <button onClick={handlePosting} style={{marginLeft: '0.5em'}}>글작성</button>
            </div>

            <ListGroup as="ol" numbered={true} style={{margin:'20px'}}>
                {currentProducts.map((board) => (
                    <ListGroup.Item as="li" className="d-flex justify-content-between align-items-start"style={{minHeight:'130px'}} key={board.id}>
                        <div className="ms-3 me-auto col-4">
                            <h4 className="fw-bold">{board.title}</h4>

                        </div>
                        <div className="col-4"> <a style={{fontSize:'25px'}} href={`/question/detail/${board.id}`}>상세보기</a></div>
                        <div className="col-4">
                            <div>작성자 : {board.username}</div>
                            <div>카테고리 : {board.category=='RequestSeller'?'판매자신청':'All'}</div>
                        </div>
                        <hr/>
                    </ListGroup.Item>
                ))}
            </ListGroup>

            <div style={{display: "flex", justifyContent: "center", marginTop: "20px"}}>
                <Paging
                    totalRecords={totalItems}
                    pageLimit={9}
                    pageNeighbours={3}
                    onPageChanged={onPageChanged}
                    sizing=""
                    alignment="justify-content-center"
                />
            </div>
        </Container>
    );
}

export default QuestionBoard;


```

</details>


<details close>
<summary>QuestionPost.js</summary>

<br>

```js
import React, {useState, useEffect} from 'react';
import {useNavigate} from 'react-router-dom';

import ReactQuill from 'react-quill';
import 'react-quill/dist/quill.snow.css';
import {useRef, useMemo} from 'react';
import axios from '../Request/RequestConfig.js';
import AWS from 'aws-sdk';
import {v4 as uuidv4} from 'uuid';
import {Button, Dropdown, ListGroup} from "react-bootstrap";
import Card from "react-bootstrap/Card";


export default function QuestionPost() {
    const quillRef = useRef(null);

    const [title, setTitle] = useState('');
    const [content, setContent] = useState('');
    const [thumbnail, setThumbnail] = useState('');
    const [thumbnails, setThumbnails] = useState('');
    const [loginError, setLoginError] = useState('');
    const [imageSrc, setImageSrc] = useState('');

    const [index, setIndex] = useState('')

    const [urls, setUrls] = useState([]);
    const [updatedDomArray, setUpdatedDomArray] = useState([]);
    const [deleted, setDeleted] = useState('');
    const [selectedValue, setSelectedValue] = useState(1);
    const [category, setCategory] = useState('');

    const navigate = useNavigate();


    // 이미지 편집기에 추가 로직 *************************************v
    const imageHandler = () => {
        const input = document.createElement('input');
        input.setAttribute('type', 'file');
        input.setAttribute('accept', 'image/*');
        input.click();

        input.addEventListener('change', async () => {

            const ACCESS_KEY = 'AKIAUM5SAFCTKG4Z2PGC';
            const SECRET_ACCESS_KEY = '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';
            const REGION = "ap-northeast-2";
            const S3_BUCKET = 'image-gamja';
            const uuid = uuidv4();

            const file = input.files[0];
            const fileName = file.name;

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


                        // 여기서 Quill 편집기 폼에 이미지를 출력하는 로직을 실행할 수 있습니다.
                        const editor = quillRef.current.getEditor();
                        //커서 위치 받아오기 위함.
                        const range = editor.getSelection(true);
                        editor.insertEmbed(
                            range.index,
                            'image',
                            `${imageUrl}`,
                        );

                        console.log(range.index);

                        setIndex(range.index);
                        // 이미지소스 변수에 저장
                        setImageSrc(imageUrl);

                        // 이미지 업로드 후 커서 이미지 한칸 옆으로 이동.
                        editor.setSelection(range.index + 1);
                    }
                });
        });
    };
    // ***********************************************************^


    // 모듈 및, aws s3 연결 로직 *******************************v
    const modules = useMemo(
        () => ({
            toolbar: {
                container: [
                    [{'header': [1, 2, 3, 4, 5, 6, false]}],
                    [{'font': []}],
                    [{'align': []}],
                    ['bold', 'italic', 'underline', 'strike', 'blockquote'],
                    [{'list': 'ordered'}, {'list': 'bullet'}, 'link'],
                    [{'color': ['#000000', '#e60000', '#ff9900', '#ffff00', '#008a00', '#0066cc', '#9933ff', '#ffffff', '#facccc', '#ffebcc', '#ffffcc', '#cce8cc', '#cce0f5', '#ebd6ff', '#bbbbbb', '#f06666', '#ffc266', '#ffff66', '#66b966', '#66a3e0', '#c285ff', '#888888', '#a10000', '#b26b00', '#b2b200', '#006100', '#0047b2', '#6b24b2', '#444444', '#5c0000', '#663d00', '#666600', '#003700', '#002966', '#3d1466', 'custom-color']}, {'background': []}],
                    ['image', 'video'],
                    ['clean'],
                    [{'custom-button': '<i class="fas fa-bold"></i>'}]
                ],
                handlers: {image: imageHandler},
            },
            clipboard: {
                matchVisual: false,
            },
        }),
        [],
    );

    const formats = [
        'header',
        'font',
        'size',
        'bold',
        'italic',
        'underline',
        'strike',
        'blockquote',
        'list',
        'bullet',
        'align',
        'image',
        'div'
    ];


    const onChangeTitle = (event) => {
        const newTitle = event.target.value;
        if (newTitle.length <= 60) {
            setTitle(newTitle);
        } else {
            // 팝업을 띄우는 로직을 추가하거나 원하는 작업을 수행합니다.
            // 예시: alert을 사용하여 팝업을 띄움
            alert('제목은 60자 이하여야 합니다.');
        }
    };

    const onChangeContent = (content) => {
        setContent(content);
    };

    const handleSubmit = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            console.log(accessToken);
            console.log(refreshToken);
            const requestData = {title, content,category};

            if (thumbnails !== "") {
                requestData.thumbnail = thumbnail;
            }

            if (accessToken && refreshToken) {
                // 요청 보내기
                console.log(requestData);
                const response = await axios.post('/auth/question/save', JSON.stringify(requestData), {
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
                    navigate('/question');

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
    // **************************************************************


    //
    const crolling = () => {
        const editor = quillRef.current.getEditor();
        const range = editor.getSelection(true);
        const contents = editor.getContents();
        const psUrls = [];
        // Quill 컨텐츠의 각 블록을 순회하면서 이미지를 찾고, 식별자와 일치하는 이미지를 삭제
        contents.ops.forEach((block) => {
                if (block.insert && block.insert.image) {
                    const imageIndex = contents.ops.indexOf(block);
                    const libElement = {url: block.insert.image, index: imageIndex};
                    psUrls.push(libElement);
                }else {
                    setUrls([]);
                }
            }
        );
        console.log(psUrls);
        return psUrls;
    };


    // 이미지 라이브러리 로직 **********************************v
    useEffect(() => {
        setUrls(crolling());
    }, [imageSrc, index]);






    // urls배열의 요소를 하나씩 dom형태로 만들어, updatedDomArray배열에 넣는다. (기존 요소 초기화됨)
    useEffect(() => {
        const domArray = [urls.map((element) => {
            const itemIndex = element.index;
            const uniqueKey = uuidv4();
            return (
                <ListGroup.Item
                    as="li"
                    draggable="true"
                    data-log="lib.diplomat"
                    data-index={itemIndex}
                    key={uniqueKey}
                >
                    <Card style={{width: '5rem'}}>
                        <Card.Img variant="top" src={element.url}/>
                        <Card.Body>
                            <Button onClick={() => handleDelete(itemIndex)} variant="primary"
                                    style={{width: '3rem', fontSize: '11px'}}>
                                삭제
                            </Button>
                        </Card.Body>
                    </Card>
                </ListGroup.Item>
            );
        })];
        console.log(domArray);
        setUpdatedDomArray(domArray);
        return;
    }, [urls]);


    // 라이브로 특정 이미지 삭제
    const handleDelete = async (itemIndex) => {
        try {
            console.log(urls);
            console.log(itemIndex);
            // 편집기에서 삭제할 요소 전달
            deleteImage(itemIndex);
        } catch (error) {
            console.error('삭제 중 오류 발생.', error);
            setLoginError('삭제 중 오류가 발생했습니다.');
        }
    };

    // 이미지 편집기 삭제 로직 **********************************v
    // useEffect(() => {
    //     deleteImage(deleted);
    // }, [deleted]);

    const deleteImage = (itemIndex) => {
        const editor = quillRef.current.getEditor();
        //const range = editor.getSelection(true);
        const contents = editor.getContents();
        console.log('에디터');
        console.log(itemIndex);

        // Quill 컨텐츠의 각 블록을 순회하면서 이미지를 찾고, 식별자와 일치하는 이미지를 삭제
        contents.ops.forEach((block) => {
            if (block.insert && block.insert.image ) {
                const imageIndex = contents.ops.indexOf(block);
                if (imageIndex == itemIndex) {
                    // 이미지 삭제
                    console.log(block.insert.image);
                    console.log(imageIndex);
                    editor.deleteText(imageIndex,1);
                    console.log('삭제 성공!')
                    return;
                }
            }
        });
        setUrls(crolling());
    };
    //*********************************************************^


    // 라이브러리 열림,닫힘 초기화
    const [dropdownOpen, setDropdownOpen] = useState(false);

    const toggleDropdown = () => {
        setDropdownOpen(!dropdownOpen);
    };
    // ******************************************************************^


    const handleSelectChange = (event) => {
        const selectedValue = event.target.value;
        setSelectedValue(selectedValue);
        if(selectedValue==2){
            setCategory('RequestSeller');
        }else if(selectedValue==1){
            setCategory('')
        }
    }

    const onClickBack = () => {
        navigate('/question');
    }

    return (
        <div style={{display: 'flex', flexDirection: 'column', height: '100vh'}}>
            <input
                type="text"
                value={title}
                onChange={onChangeTitle}
                placeholder="제목"
                style={{flex: 'none', padding: '10px', fontSize: '18px'}}
            />


            <div style={{flex: '1', minHeight: '0', padding: '10px', fontSize: '14px', marginBottom: 'auto'}}>
                {/* <ReactQuill/> 컴포넌트를 감싸는 div */}
                <ReactQuill
                    ref={quillRef}
                    formats={formats}
                    modules={modules}
                    theme="snow"
                    onChange={onChangeContent}
                    style={{
                        flex: '1',
                        minHeight: '0',
                        padding: '10px',
                        fontSize: '14px',
                        width: '100%',
                        height: '80%'
                    }}
                />
                <div dangerouslySetInnerHTML={{__html: content}} style={{display: 'none'}}/>
            </div>
            <br/>
            <div className="footer" style={{marginTop: 'auto', padding: '10px', position: 'relative', top: '70px'}}>
                <div style={{
                    display: 'flex',
                    justifyContent: 'flex-end',
                    marginTop: 'auto',
                    marginRight: '10px',
                    position: 'relative',
                    top: '-200px'
                }}>
                    <label style={{marginRight:'10px',marginTop:'5px',fontWeight:'bold'}}>Category </label>
                    <select className="form-select mw-180 float-start" aria-label="Default select" value={selectedValue} onChange={handleSelectChange} style={{marginRight:'10px'}}>
                        <option value={1}>All</option>
                        <option value={2} >판매자 신청</option>
                    </select>


                    {/*<Dropdown show={dropdownOpen} onToggle={toggleDropdown}>*/}
                    {/*    <Dropdown.Toggle variant="primary" id="dropdown-basic-button">*/}
                    {/*        사진 라이브러리*/}
                    {/*    </Dropdown.Toggle>*/}

                    {/*    <Dropdown.Menu show={true} align="right">*/}
                    {/*        <Editor>*/}
                    {/*            <ListGroup as="ul" className="se-sidebar-list">*/}
                    {/*                {updatedDomArray}*/}
                    {/*            </ListGroup>*/}
                    {/*        </Editor>*/}
                    {/*    </Dropdown.Menu>*/}
                    {/*</Dropdown>*/}
                </div>

                <br/>
                <div style={{
                    display: 'flex',
                    justifyContent: 'flex-end',
                    marginTop: 'auto',
                    marginRight: '10px',
                    position: 'relative',
                    top: '-200px'
                }}>
                    <button onClick={handleSubmit} style={{marginRight: '10px'}}>완료</button>
                    <button onClick={onClickBack}>취소</button>
                </div>
            </div>
        </div>

    );
}


```

</details>


<details close>
<summary>QuestionPostFix.jsx</summary>

<br>

```js
import React, {useState, useEffect} from 'react';
import {useNavigate, useSearchParams} from 'react-router-dom';

import ReactQuill from 'react-quill';
import 'react-quill/dist/quill.snow.css';
import {useRef, useMemo} from 'react';
import axios from '../Request/RequestConfig.js';
import AWS from 'aws-sdk';
import {v4 as uuidv4} from 'uuid';



export default function QuestionPostFix() {
    const [searchParams] = useSearchParams();

    const [state,setState] = useState({
        title: searchParams.get("title"),
        content: searchParams.get("content"),
        category: searchParams.get("category"),
        boardId: searchParams.get("boardId")
    });

    //초기 카테고리값
    let initCategory;
    if(state.category=="RequestSeller"){
        initCategory = 2;
    }else {
        initCategory = 1;
    }

    const quillRef = useRef(null);

    const [thumbnail, setThumbnail] = useState('');
    const [loginError, setLoginError] = useState('');
    const [imageSrc, setImageSrc] = useState('');

    const [index, setIndex] = useState('')

    const [urls, setUrls] = useState([]);
    const [updatedDomArray, setUpdatedDomArray] = useState([]);
    const [deleted, setDeleted] = useState('');
    const [selectedValue, setSelectedValue] = useState(initCategory);

    const navigate = useNavigate();


    // 이미지 편집기에 추가 로직 *************************************v
    const imageHandler = () => {
        const input = document.createElement('input');
        input.setAttribute('type', 'file');
        input.setAttribute('accept', 'image/*');
        input.click();

        input.addEventListener('change', async () => {

            const ACCESS_KEY = 'AKIAUM5SAFCTKG4Z2PGC';
            const SECRET_ACCESS_KEY = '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';
            const REGION = "ap-northeast-2";
            const S3_BUCKET = 'image-gamja';
            const uuid = uuidv4();

            const file = input.files[0];
            const fileName = file.name;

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


                        // 여기서 Quill 편집기 폼에 이미지를 출력하는 로직을 실행할 수 있습니다.
                        const editor = quillRef.current.getEditor();
                        //커서 위치 받아오기 위함.
                        const range = editor.getSelection(true);
                        editor.insertEmbed(
                            range.index,
                            'image',
                            `${imageUrl}`,
                        );

                        console.log(range.index);

                        setIndex(range.index);
                        // 이미지소스 변수에 저장
                        setImageSrc(imageUrl);

                        // 이미지 업로드 후 커서 이미지 한칸 옆으로 이동.
                        editor.setSelection(range.index + 1);
                    }
                });
        });
    };
    // ***********************************************************^


    // 모듈 및, aws s3 연결 로직 *******************************v
    const modules = useMemo(
        () => ({
            toolbar: {
                container: [
                    [{'header': [1, 2, 3, 4, 5, 6, false]}],
                    [{'font': []}],
                    [{'align': []}],
                    ['bold', 'italic', 'underline', 'strike', 'blockquote'],
                    [{'list': 'ordered'}, {'list': 'bullet'}, 'link'],
                    [{'color': ['#000000', '#e60000', '#ff9900', '#ffff00', '#008a00', '#0066cc', '#9933ff', '#ffffff', '#facccc', '#ffebcc', '#ffffcc', '#cce8cc', '#cce0f5', '#ebd6ff', '#bbbbbb', '#f06666', '#ffc266', '#ffff66', '#66b966', '#66a3e0', '#c285ff', '#888888', '#a10000', '#b26b00', '#b2b200', '#006100', '#0047b2', '#6b24b2', '#444444', '#5c0000', '#663d00', '#666600', '#003700', '#002966', '#3d1466', 'custom-color']}, {'background': []}],
                    ['image', 'video'],
                    ['clean'],
                    [{'custom-button': '<i class="fas fa-bold"></i>'}]
                ],
                handlers: {image: imageHandler},
            },
            clipboard: {
                matchVisual: false,
            },
        }),
        [],
    );

    const formats = [
        'header',
        'font',
        'size',
        'bold',
        'italic',
        'underline',
        'strike',
        'blockquote',
        'list',
        'bullet',
        'align',
        'image',
        'div'
    ];


    const onChangeTitle = (event) => {
        const newTitle = event.target.value;
        if (newTitle.length <= 60) {
            setState((prevState) => ({...prevState,title:newTitle}));
        } else {
            // 팝업을 띄우는 로직을 추가하거나 원하는 작업을 수행합니다.
            // 예시: alert을 사용하여 팝업을 띄움
            alert('제목은 60자 이하여야 합니다.');
        }
    };

    const onChangeContent = (content) => {
        setState((prevState) => ({...prevState,content:content}));
    };

    const handleSubmit = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const id = sessionStorage.getItem('userData2');
            console.log(accessToken);
            console.log(refreshToken);
            const {title, content,category,boardId} = state;

            const requestData = { title,content,category,boardId};

            if (thumbnail !== "") {
                requestData.thumbnail = thumbnail;
            }
            console.log(requestData);

            if (accessToken && refreshToken) {
                // 요청 보내기
                const response = await axios.post(`/auth/question/update/${id}`, JSON.stringify(requestData), {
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
                    alert('수정완료!');
                    navigate('/question');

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
    
    // // **************************************************************
    //
    //
    // //
    // const crolling = () => {
    //     const editor = quillRef.current.getEditor();
    //     const range = editor.getSelection(true);
    //     const contents = editor.getContents();
    //     const psUrls = [];
    //     // Quill 컨텐츠의 각 블록을 순회하면서 이미지를 찾고, 식별자와 일치하는 이미지를 삭제
    //     contents.ops.forEach((block) => {
    //             if (block.insert && block.insert.image) {
    //                 const imageIndex = contents.ops.indexOf(block);
    //                 const libElement = {url: block.insert.image, index: imageIndex};
    //                 psUrls.push(libElement);
    //             }else {
    //                 setUrls([]);
    //             }
    //         }
    //     );
    //     console.log(psUrls);
    //     return psUrls;
    // };
    //
    //
    // // 이미지 라이브러리 로직 **********************************v
    // useEffect(() => {
    //     setUrls(crolling());
    // }, [imageSrc, index]);
    //
    //
    //
    //
    //
    //
    // // urls배열의 요소를 하나씩 dom형태로 만들어, updatedDomArray배열에 넣는다. (기존 요소 초기화됨)
    // useEffect(() => {
    //     const domArray = [urls.map((element) => {
    //         const itemIndex = element.index;
    //         const uniqueKey = uuidv4();
    //         return (
    //             <ListGroup.Item
    //                 as="li"
    //                 draggable="true"
    //                 data-log="lib.diplomat"
    //                 data-index={itemIndex}
    //                 key={uniqueKey}
    //             >
    //                 <Card style={{width: '5rem'}}>
    //                     <Card.Img variant="top" src={element.url}/>
    //                     <Card.Body>
    //                         <Button onClick={() => handleDelete(itemIndex)} variant="primary"
    //                                 style={{width: '3rem', fontSize: '11px'}}>
    //                             삭제
    //                         </Button>
    //                     </Card.Body>
    //                 </Card>
    //             </ListGroup.Item>
    //         );
    //     })];
    //     console.log(domArray);
    //     setUpdatedDomArray(domArray);
    // }, [urls]);
    //
    //
    // // 라이브로 특정 이미지 삭제
    // const handleDelete = async (itemIndex) => {
    //     try {
    //         console.log(urls);
    //         console.log(itemIndex);
    //         // 편집기에서 삭제할 요소 전달
    //         deleteImage(itemIndex);
    //     } catch (error) {
    //         console.error('삭제 중 오류 발생.', error);
    //         setLoginError('삭제 중 오류가 발생했습니다.');
    //     }
    // };
    //
    // // 이미지 편집기 삭제 로직 **********************************v
    // // useEffect(() => {
    // //     deleteImage(deleted);
    // // }, [deleted]);
    //
    // const deleteImage = (itemIndex) => {
    //     const editor = quillRef.current.getEditor();
    //     const range = editor.getSelection(true);
    //     const contents = editor.getContents();
    //     console.log('에디터');
    //     console.log(contents);
    //     console.log(itemIndex);
    //
    //     // Quill 컨텐츠의 각 블록을 순회하면서 이미지를 찾고, 식별자와 일치하는 이미지를 삭제
    //     contents.ops.forEach((block) => {
    //         if (block.insert && block.insert.image ) {
    //             const imageIndex = contents.ops.indexOf(block);
    //             console.log('quill내부');
    //
    //             if (imageIndex == itemIndex) {
    //                 // 이미지 삭제
    //                 editor.deleteText(contents.ops.indexOf(block), 1);
    //                 console.log('삭제 성공!')
    //             }
    //         }
    //     });
    //     setUrls(crolling());
    // };
    // //*********************************************************^
    //
    //
    // // 라이브러리 열림,닫힘 초기화
    // const [dropdownOpen, setDropdownOpen] = useState(false);
    //
    // const toggleDropdown = () => {
    //     setDropdownOpen(!dropdownOpen);
    // };
    // // ******************************************************************^


    const handleSelectChange = (event) => {
        const selectedValue = event.target.value;
        setSelectedValue(selectedValue);
        if(selectedValue==2){
            setState((prevState) => ({...prevState,category:'RequestSeller'}));
        }else if(selectedValue==1){
            setState((prevState) => ({...prevState,category:''}));
        }
    }

    const onClickBack = () => {
        navigate('/question');
    }

    return (
        <div style={{display: 'flex', flexDirection: 'column', height: '100vh'}}>
            <input
                type="text"
                defaultValue={state.title}
                onChange={onChangeTitle}
                placeholder="제목"
                style={{flex: 'none', padding: '10px', fontSize: '18px'}}
            />


            <div style={{flex: '1', minHeight: '0', padding: '10px', fontSize: '14px', marginBottom: 'auto'}}>
                {/* <ReactQuill/> 컴포넌트를 감싸는 div */}
                <ReactQuill
                    ref={quillRef}
                    formats={formats}
                    modules={modules}
                    theme="snow"
                    onChange={onChangeContent}
                    defaultValue={state.content}
                    style={{
                        flex: '1',
                        minHeight: '0',
                        padding: '10px',
                        fontSize: '14px',
                        width: '100%',
                        height: '80%'
                    }}
                />
                <div dangerouslySetInnerHTML={{__html: state.content}} style={{display: 'none'}}/>
            </div>
            <br/>
            <div className="footer" style={{marginTop: 'auto', padding: '10px', position: 'relative', top: '70px'}}>
                <div style={{
                    display: 'flex',
                    justifyContent: 'flex-end',
                    marginTop: 'auto',
                    marginRight: '10px',
                    position: 'relative',
                    top: '-200px'
                }}>
                    <label style={{marginRight:'10px',marginTop:'5px',fontWeight:'bold'}}>Category </label>
                    <select className="form-select mw-180 float-start" aria-label="Default select" value={selectedValue} onChange={handleSelectChange} style={{marginRight:'10px'}}>
                        <option value={1}>All</option>
                        <option value={2} >판매자 신청</option>
                    </select>

                </div>

                <br/>
                <div style={{
                    display: 'flex',
                    justifyContent: 'flex-end',
                    marginTop: 'auto',
                    marginRight: '10px',
                    position: 'relative',
                    top: '-200px'
                }}>
                    <button onClick={handleSubmit} style={{marginRight: '10px'}}>완료</button>
                    <button onClick={onClickBack}>취소</button>
                </div>
            </div>
        </div>

    );
}


```

</details>


<details close>
<summary>QuestionDetailPage.js</summary>

<br>

```js
import React, {useState, useEffect} from 'react';
import {useParams} from 'react-router-dom';
import {Container, Card, Col, Button, Row, Form} from 'react-bootstrap';
import {useNavigate} from 'react-router-dom';
import axios from '../Request/RequestConfig.js';
import Paging from "../../components/Paging";

import CommentStyle from "./comment/Comment.style";

export default function QuestionDetailPage() {
    const [loginError, setLoginError] = useState('');
    const [title, setTitle] = useState('');
    const [content, setContent] = useState('');
    const [boardUserId, setBoardUserId] = useState('');
    const [category, setCategory] = useState('');
    const [frontCategory, setFrontCategory] = useState('');
    const [comments, setComments] = useState([]);

    // 댓글 편집
    const [editCommentId, setEditCommentId] = useState(null);
    const [contentBuf,setContentsBuf] = useState(''); //실시간 댓글 input값
    const [updateBuf, setUpdateBuf] = useState('');

    // 페이징
    const [totalComments, setTotalComments] = useState(0);
    const [currentPage, setCurrentPage] = useState(1);
    const [totalPages, setTotalPages] = useState(null);
    const [currentComments, setCurrentComments] = useState([]);


    const navigate = useNavigate();
    const {id} = useParams();
    const boardId = id;
    const userId = sessionStorage.getItem('userData2');

    const commentRowStyle = {
        wordWrap: 'break-word', // 긴 텍스트를 자동으로 줄바꿈
        whiteSpace: 'pre-wrap', // 줄바꿈과 공백을 유지하도록 설정
    };

    useEffect(() => {
        fetchPost().then((comments) => {
            const offset = (currentPage - 1) * 9;
            const currentProducts = comments.slice(offset, offset + 9);
            setCurrentComments(currentProducts);
            setTotalComments(comments.length);

        }).catch((error) => {
            console.error("Error occurred while fetching products:", error);
        });

        return () => {
            console.log("Clean up");
        };
    }, []);


    //댓글 페이징
    const onPageChanged = (page) => {
        fetchPost().then((comments) => {
            const {currentPage, totalPages, pageLimit} = page;
            const offset = (currentPage - 1) * pageLimit;
            const currentProducts = comments.slice(offset, offset + pageLimit);

            setCurrentPage(currentPage);
            setCurrentComments(currentProducts);
            setTotalPages(totalPages);
        })
            .catch((error) => {
                console.error("Error occurred while fetching products:", error);
            });
    };


    const handleGoBack = () => {
        navigate('/question'); // 뒤로가기 버튼을 누를 때 이전 페이지로 이동
    };

    const handleUpdate = () => {

        if (boardUserId != userId) {
            alert('권한이 없습니다.');
            return window.location.reload();
        }
        navigate(`/question/editor/${userId}?title=${title}&content=${content}&category=${category}&boardId=${id}`);
    }

    // 게시글 ID를 URL 파라미터로부터 추출합니다.


    const fetchPost = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            console.log(accessToken);
            console.log(refreshToken);

            if (accessToken && refreshToken) {
                const response = await axios.get(`/auth/question/detail/${id}`, {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    const postData = await response.data;
                    console.log(postData.data);
                    setTitle(postData.data.title);
                    setContent(postData.data.content);
                    setBoardUserId(postData.data.userId);
                    setCategory(postData.data.category);

                    // 댓글 출력
                    const comments = postData.data.comments;
                    return comments;
                } else {
                    console.error('게시글을 가져오는데 실패했습니다.');
                }
            } else {
                setLoginError('인증되지않은 유저는 접근할 수 없습니다.'); // 로그인되지 않은 경우 처리
            }
        } catch (error) {
            console.error('인증되지 않은 사용자가 접근하려 합니다..', error);
            setLoginError('인증된 유저만 접근 가능합니다.');
        }
    };


// 이미지 리사이즈 함수
    const resizeImagesInContent = async (htmlContent) => {
        console.log(htmlContent);
        // HTML 문자열을 파싱하여 DOM 객체로 만듭니다.
        const domParser = new DOMParser();
        const doc = domParser.parseFromString(htmlContent, 'text/html');
        console.log(doc);

        // 모든 <img> 태그를 선택합니다.
        const imgTags = doc.querySelectorAll('img');

        console.log(imgTags);

        // 각 이미지에 대해 리사이징을 수행합니다.
        imgTags.forEach((imgTag) => {
            const originalWidth = imgTag.width; // 원본 이미지 너비
            const originalHeight = imgTag.height; // 원본 이미지 높이

            // 이미지 크기를 조정하는 로직을 여기에 추가합니다.
            // 예를 들어, 이미지를 50% 크기로 리사이즈하려면 다음과 같이 처리할 수 있습니다.
            const resizedWidth = originalWidth + 800;
            const resizedHeight = originalHeight + 700;

            // 이미지의 너비와 높이를 새로운 크기로 설정합니다.
            imgTag.width = resizedWidth;
            imgTag.height = resizedHeight;
        });

        // 리사이징이 적용된 DOM 객체를 다시 HTML 문자열로 변환하여 반환합니다.
        const resizedContent = new XMLSerializer().serializeToString(doc);
        console.log(resizedContent);
        return resizedContent;
    };


    // 컴포넌트에서 사용할 때
    const [resizedContent, setResizedContent] = useState('');

    useEffect(() => {
        const resizeContent = async () => {
            try {
                const resizedContent = await resizeImagesInContent(content);
                setResizedContent(resizedContent);
                if (category == "RequestSeller") {
                    setFrontCategory("판매자 신청");
                }
            } catch (error) {
                console.error('이미지 리사이징 중 오류 발생:', error);
            }
        };
        resizeContent();
        return;
    }, [content]);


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

            if (accessToken && refreshToken) {
                const response = await axios.post(`/auth/question/delete/${id}/${userId}`, JSON.stringify(""), {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    }
                });

                if (response.status == 200) {
                    // 응답 성공 시 처리할 작업
                    alert('삭제 성공');
                    navigate('/question');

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
            console.error("에러발생", error);
        }
    }




    const inputContent = (props) => {
        const value = props.target.value;
        console.log(value);
        if(value.length<=300){
            setContentsBuf(value);
        }else{
            alert('길이 초과');
        }
    }



    const createComment = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');

            console.log(accessToken);
            console.log(refreshToken);

            const requestData = {'content':contentBuf};

            if (accessToken && refreshToken) {
                // 요청 보내기
                console.log("댓글데이터!!!!!"+requestData);
                const response = await axios.post(`/auth/question/comment/save/${userId}/${boardId}`, JSON.stringify(requestData), {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    // 응답 성공 시 처리할 작업
                    console.log('댓글쓰기 성공'); // 요청에 대한 응답 처리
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



    const handleEditComment = (commentId,commentUserId) => {
        if(commentUserId!=userId){
            alert('권한이 없습니다.');
            return;
        }
        setEditCommentId(commentId);
    }

    const handleUpdateComment = async (commentId,content) => {
        try {
            // 수정된 댓글 내용 업데이트 요청을 보냅니다.
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const requestData = { 'content': updateBuf?updateBuf:content };

            if (accessToken && refreshToken) {
                const response = await axios.post(`/auth/question/comment/update/${userId}/${boardId}/${commentId}`, JSON.stringify(requestData), {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status === 200) {
                    console.log('댓글 수정 성공');
                    window.location.reload(); // 페이지 리로드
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
            console.error('에러발생 : ', error);
        }
    }


    const handleCancelEdit = () => {
        setEditCommentId(null);
    }

    const handleDeleteComment = async (commentId,commentUserId) => {
        if(commentUserId!=userId){
            alert('권한이 없습니다.');
            return;
        }
        // 확인 문구
        const shouldDelete = window.confirm('정말로 삭제하시겠습니까?');

        if (!shouldDelete) {
            return; // 사용자가 "취소"를 선택한 경우 아무 작업도 하지 않고 종료
        }


        try{
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            if(accessToken && refreshToken) {
                const response = await axios.get(`/auth/question/comment/delete/${commentUserId}/${commentId}`, {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });
                if(response.status === 200){
                    alert('삭제 성공');
                    return window.location.reload();
                } else {
                    console.error( response.status+'삭제 실패');
                    const errorMessages = await response.data;
                    console.log(errorMessages.errors);
                    const errors = errorMessages.errors;
                    for (const error of errors) {
                        console.log(error.defaultMessage);
                        alert(error.defaultMessage);
                    }
                }
            }else {
                setLoginError('인증 권한을 가진 유저만 접근 가능합니다.');
            }

        }catch (error){
            console.error(error);
        }
    }







    return (
        <div style={{height: '200vh', marginTop: '30px'}}>
            <Container fluid>
                <div className="col-3" style={{marginBottom: '10px'}}>
                    <label style={{fontWeight: 'bold', fontSize:'20px'}}>Category : {frontCategory}</label>
                </div>
                <Card border="primary">
                    <Card.Header style={{ fontSize: '30px'}}>
                        <Card.Text>
                        {title}
                        </Card.Text>
                    </Card.Header>
                    <Card.Body style={{minHeight: 'calc(100vh - 50px)'}}>
                        <Card.Text
                            dangerouslySetInnerHTML={{__html: resizedContent}}
                        />
                    </Card.Body>
                </Card>
                <div className="offset-md-8" style={{marginTop: '10px', display: 'flex'}}>
                    <button onClick={handleDelete} style={{marginRight: '10px', color: 'red'}}>
                        삭제하기
                    </button>
                    <button onClick={handleUpdate} style={{marginRight: '10px'}}>
                        수정하기
                    </button>
                    <button onClick={handleGoBack}>
                        뒤로가기
                    </button>
                </div>
            </Container>

            <div>
                <Form className="mb-4" onSubmit={createComment}>
                    <Form.Group controlId="commentText">
                        <Form.Label>댓글</Form.Label>
                        <Form.Control required as="textarea" rows={4} onChange={inputContent} value={contentBuf} />
                    </Form.Group>
                    <Button className="col-md offset-md-11" variant="primary" type="submit">
                        등록
                    </Button>
                </Form>
                {currentComments.map((comment) => (
                    <div className="comment border" key={comment.commentId}>
                        {editCommentId === comment.commentId ? (
                            <Row className="comment">
                                <Col xs={10} className="date" style={{ paddingRight: '10px' }}>
                                    <Form.Control as="textarea" rows={2} defaultValue={comment.content} onChange={(e) => setUpdateBuf(e.target.value)} />
                                </Col>
                                <Col xs={2} style={{ display: 'flex', justifyContent: 'center' }}>
                                    <Button variant="outline-primary" size="sm" style={CommentStyle.buttonStyle} onClick={() => handleUpdateComment(comment.commentId,comment.content)}>저장</Button>
                                    <Button variant="outline-secondary" size="sm" style={CommentStyle.buttonStyle} onClick={handleCancelEdit}>취소</Button>
                                </Col>
                            </Row>
                        ) : (
                            <Row className="comment">
                                <Col xs={2} className="date">작성 일자: {comment.createdAt}</Col>
                                <Col xs={2} className="date">작성자: {comment.username}</Col>
                                <Col xs={6} style={commentRowStyle}>{comment.content}</Col>
                                <Col xs={2} style={{ display: 'flex', justifyContent: 'center' }}>
                                    <Button variant="outline-primary" size="sm" style={CommentStyle.buttonStyle} onClick={() => handleEditComment(comment.commentId,comment.userId)}>수정</Button>
                                    <Button variant="outline-danger" size="sm" style={CommentStyle.buttonStyle} onClick={() => handleDeleteComment(comment.commentId,comment.userId)}>삭제</Button>
                                </Col>
                            </Row>
                        )}
                    </div>
                ))}
            </div>
            <div style={{display: "flex", justifyContent: "center", marginTop: "20px"}}>
                <Paging
                    totalRecords={totalComments}
                    pageLimit={9}
                    pageNeighbours={3}
                    onPageChanged={onPageChanged}
                    sizing=""
                    alignment="justify-content-center"
                />
            </div>

        </div>
    );
}


```

</details>


<details close>
<summary>QuestionBoardCategoryConfig.jsx</summary>

<br>

```js
import axios from "../../Request/RequestConfig";
import {useState} from "react";


const QuestionBoardCategoryConfig = (categoryName) => {

    const category = categoryName;
    console.log(category);
    const id = sessionStorage.getItem('userData2');

    const getAll = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const userId = sessionStorage.getItem('userData2');
            console.log(userId);
            const id = userId;

            if (accessToken && refreshToken) {
                const response = await axios.get(`/auth/question/${id}`, {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    const data = await response.data.data;
                    console.log(data);
                    return data;
                } else {
                    console.error('해당 게시글 목록이 존재하지않습니다.');
                }
            } else {
                console.error('로그인이 필요합니다.');
            }
        } catch (error) {
            console.error('에러발생..', error);
        }
    };

    const getRequestSeller = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            const userId = sessionStorage.getItem('userData2');
            console.log(userId);
            const id = userId;

            if (accessToken && refreshToken) {
                const response = await axios.get(`/auth/question/seller/${id}`, {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    const data = await response.data.data;
                    console.log(data);
                    return data;
                } else {
                    console.error('해당 게시글 목록이 존재하지않습니다.');
                }
            } else {
                console.error('로그인이 필요합니다.');
            }
        } catch (error) {
            console.error('에러발생..', error);
        }
    };



    if(category==''){
        return getAll();
    }else if (category == 'RequestSeller'){
        return getRequestSeller();
    }else{
        return getAll();
    }
}

export default QuestionBoardCategoryConfig;

```

</details>




***
### 📷View

<details close>
<summary>Image</summary>

<br>

![2023-08-11 17 25 11](https://github.com/gamjagogi/hjStore/assets/110292164/6eb69116-eb90-412c-8218-cd322b47eb85)

![2023-08-11 17 26 53](https://github.com/gamjagogi/hjStore/assets/110292164/b7fe2664-62eb-4bbe-a3d3-bd4df1b199a7)

![2023-08-11 17 38 38](https://github.com/gamjagogi/hjStore/assets/110292164/297bef1a-3580-4adb-93fa-57a1cba8885e)

![2023-08-11 17 38 49](https://github.com/gamjagogi/hjStore/assets/110292164/9bdfb787-3d37-48de-ad47-5ee955035462)

</details>