# 📌User Board

### ✔️유저 게시판
- 로그인 유저 글 작성(CRUD, Board객체 생성)
- 페이징, 최신 글이 가장 앞에 오게 정렬 (..order by board.id desc)
- 상세 페이지 수정, 삭제, 댓글 기능 구현 (Board객체 User, Comment 객체 Lazy전략 사용, 댓글 페이징, 최신 댓글 앞에 오게 정렬)

### 💻 code

<details close>
<summary>BoardController.java</summary>

<br>

```java
package com.macro.hjstore.controller;

import com.macro.hjstore.core.auth.session.MyUserDetails;
import com.macro.hjstore.core.exception.Exception400;
import com.macro.hjstore.core.exception.Exception404;
import com.macro.hjstore.dto.ResponseDTO;
import com.macro.hjstore.dto.board.BoardRequest;
import com.macro.hjstore.dto.board.BoardResponse;
import com.macro.hjstore.model.board.Board;
import com.macro.hjstore.model.comment.Comment;
import com.macro.hjstore.model.question.Question;
import com.macro.hjstore.model.user.User;
import com.macro.hjstore.service.BoardService;
import com.macro.hjstore.service.UserService;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.ui.Model;
import org.springframework.validation.Errors;
import org.springframework.validation.ObjectError;
import org.springframework.web.bind.annotation.*;

import javax.validation.Valid;
import java.util.ArrayList;
import java.util.List;

@RequiredArgsConstructor
@RestController
public class BoardController {

    private final BoardService boardService;

    private final UserService userService;

    @GetMapping("/board")
    public ResponseEntity<?> mainPage(){
            List<BoardResponse.UserBoard>userBoardList = boardService.게시글목록보기();
            ResponseDTO<?> responseDTO = new ResponseDTO<>(userBoardList);
            return ResponseEntity.ok().body(responseDTO);
    }

    @GetMapping("/board/detail/{id}")
    public ResponseEntity<?> detail(@PathVariable("id") Long id){
        BoardResponse.DetailDTO detailDTO = boardService.게시글상세보기(id);
        ResponseDTO responseDTO = new ResponseDTO(detailDTO);
        return ResponseEntity.ok().body(responseDTO);
    }

    @PostMapping("/auth/board/comment/save/{userId}/{boardId}")
    public ResponseEntity<?> createComment(@PathVariable("userId")Long userId,@PathVariable("boardId")Long boardId,@RequestBody BoardRequest.CreateComment comment,@AuthenticationPrincipal MyUserDetails userDetails,Errors errors){
        if (userDetails.getUser().getId() == userId) {
            System.out.println("댓글작성진입!!");
            User userPS = userService.회원찾기(userId);
            Board boardPS = boardService.보드ID로글찾기(boardId);
            Comment commentPS = comment.toEntity(userPS,boardPS);
            boardService.댓글저장하기(commentPS);
            return ResponseEntity.ok().build();
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @PostMapping("/auth/board/comment/update/{userId}/{boardId}/{commentId}")
    public ResponseEntity<?> updateComment(@PathVariable("userId")Long userId,@PathVariable("boardId")Long boardId,@PathVariable("commentId")Long commentId,@RequestBody BoardRequest.UpdateComment comment,@AuthenticationPrincipal MyUserDetails userDetails,Errors errors){
        if (userDetails.getUser().getId() == userId) {
            User userPS = userService.회원찾기(userId);
            Board boardPS = boardService.보드ID로글찾기(boardId);
            Comment commentPS = boardService.댓글찾기(commentId);
            Comment updatedCommentPS = comment.toEntity(commentPS,userPS,boardPS);
            boardService.댓글저장하기(updatedCommentPS);
            return ResponseEntity.ok().build();
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @GetMapping("/auth/board/comment/delete/{userId}/{commentId}")
    public ResponseEntity<?> deleteComment(@PathVariable("userId")Long userId,@PathVariable("commentId")Long commentId,@AuthenticationPrincipal MyUserDetails userDetails){
        if (userDetails.getUser().getId() == userId) {
            System.out.println("댓삭 진입!");
            Comment commentPS = boardService.댓글찾기(commentId);
            boardService.댓글삭제하기(commentPS);
            return ResponseEntity.ok().build();
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @PostMapping("/auth/board/save")
    public ResponseEntity<?> savePost(@RequestBody @Valid BoardRequest.SaveInDTO saveInDTO
            , @AuthenticationPrincipal MyUserDetails userDetails,Errors errors){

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
            Board boardPS = saveInDTO.toEntity(userPS);
            boardService.글작성하기(boardPS);
        }catch (Exception e){
            throw new Exception400("userDetails 아니면 글작성하기에서 문제될수도! ","MyUserDetails내에 user객체를 찾을 수가 없습니다.");
        }
        ResponseDTO<?>responseDTO = new ResponseDTO<>();
        return ResponseEntity.ok().body(responseDTO);
    }

    @PostMapping("/auth/board/update/{id}")
    public ResponseEntity<?> update(@PathVariable("id") Long id, @RequestBody @Valid BoardRequest.UpdateInDTO updateDTO, @AuthenticationPrincipal MyUserDetails userDetails, Errors errors) {
        if (userDetails.getUser().getId() == id) {
            try {
                Board boardPS = boardService.보드ID로글찾기(updateDTO.getBoardId());

                if (boardPS.getUser().getId() != id) {
                    return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
                }

                boardService.게시글수정하기(boardPS,id,updateDTO);
                System.out.println("수정완료!!");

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

    @PostMapping("/auth/board/delete/{id}/{userId}")
    public ResponseEntity<?> delete(@PathVariable("id") Long id,@PathVariable("userId")Long userId,@AuthenticationPrincipal MyUserDetails userDetails){

        if (userDetails.getUser().getId() == userId) {
            try {
                boardService.글삭제하기(id);
                return ResponseEntity.ok().build();
            }catch (Exception e){
                System.out.println(e.getMessage());
                return ResponseEntity.status(HttpStatus.BAD_REQUEST).build();
            }
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @GetMapping("/board/search")
    public ResponseEntity<?>search(@RequestParam("keyword")String keyword){
        try {
            List<BoardResponse.UserBoard>userBoardList = boardService.검색(keyword);
            ResponseDTO<?>responseDTO = new ResponseDTO<>(userBoardList);
            return ResponseEntity.ok().body(responseDTO);
        }catch (Exception e){
            System.out.println(e.getMessage());
            return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
        }
    }
}


```

</details>


<details close>
<summary>BoardService.java</summary>

<br>

```java
package com.macro.hjstore.service;

import com.macro.hjstore.core.annotation.MyLog;
import com.macro.hjstore.core.exception.Exception404;
import com.macro.hjstore.dto.board.BoardRequest;
import com.macro.hjstore.dto.board.BoardResponse;
import com.macro.hjstore.model.board.Board;
import com.macro.hjstore.model.board.BoardJPQLRepository;
import com.macro.hjstore.model.board.BoardRepository;
import com.macro.hjstore.model.comment.Comment;
import com.macro.hjstore.model.comment.CommentRepository;
import com.macro.hjstore.model.question.Question;
import com.macro.hjstore.model.user.User;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.bind.annotation.RequestBody;

import javax.validation.Valid;
import java.util.List;
import java.util.stream.Collectors;

@Transactional(readOnly = true)
@RequiredArgsConstructor
@Service
public class BoardService {

    private final BoardJPQLRepository boardJPQLRepository;

    private final BoardRepository boardRepository;

    private final UserService userService;

    private final CommentRepository commentRepository;

    @MyLog
    public List<BoardResponse.UserBoard> 게시글목록보기(){
        try {
            //Page<Board> boardPG = boardJPQLRepository.findAll(page);
            List<Board> boardList = boardRepository.findAllBySorted();
            List<BoardResponse.UserBoard>userBoardList = boardList.stream()
                    .map(board -> new BoardResponse.UserBoard(board)).collect(Collectors.toList());

            return userBoardList;
        }catch (Exception e){
            throw new Exception404("게시글이 존재하지 않습니다.");
        }
    }

    @MyLog
    public BoardResponse.DetailDTO 게시글상세보기(Long id){
        Board boardPS = boardRepository.findByIdFetchUser(id)
                .orElseThrow(() -> new Exception404("해당 게시글을 찾을 수가 없습니다."));
        List<BoardResponse.Comments>comments = boardPS.getCommentList().stream().map(comment -> new BoardResponse.Comments(comment)).collect(Collectors.toList());
        BoardResponse.DetailDTO detailDTO = new BoardResponse.DetailDTO(
                boardPS.getTitle(),boardPS.getContent(),boardPS.getThumbnail(),boardPS.getUser().getUsername(),boardPS.getUser().getId(),comments);
        return detailDTO;
    }

    @MyLog
    public void 글작성하기(Board board){
        boardRepository.save(board);

    }


    @MyLog
    public Board 보드ID로글찾기(Long boardId){
        Board boardPS = boardRepository.findById(boardId)
                .orElseThrow(() -> new Exception404("해당 글을 찾을 수 없습니다!"));
        return boardPS;
    }

    @MyLog
    @Transactional
    public void 게시글수정하기(Board board,Long userId, BoardRequest.UpdateInDTO update){
        User userPS =  userService.회원찾기(userId);
        System.out.println("수정한 게시글 제목: "+update.getTitle());
        Board boardPS = update.toUpdateEntity(board,userPS);
        boardRepository.save(boardPS);
    }

    @MyLog
    @Transactional
    public void 글삭제하기(Long id){
        Board boardPS = boardRepository.findById(id)
                .orElseThrow(() -> new Exception404("해당 글을 찾을 수 없습니다."));
        System.out.println("해당 글찾기 완료, 삭제직전!!!!!");
        boardRepository.delete(boardPS);
    }

    @MyLog
    @Transactional
    public List<BoardResponse.UserBoard>검색(String keyword) throws Exception404{
        List<Board> boardList = boardJPQLRepository.findAllByKeyword(keyword);
        List<BoardResponse.UserBoard>userBoardList = boardList.stream()
                .map(board -> new BoardResponse.UserBoard(board)).collect(Collectors.toList());
        return userBoardList;
    }

    @MyLog
    @Transactional
    public void 댓글저장하기(Comment comment){
        commentRepository.save(comment);
    }

    @MyLog
    @Transactional
    public Comment 댓글찾기(Long commentId){
        Comment commentPS = commentRepository.findById(commentId)
                .orElseThrow(() -> new Exception404("댓글을 찾을 수 없습니다."));
        return commentPS;
    }

    @MyLog
    @Transactional
    public void 댓글삭제하기(Comment comment){
        commentRepository.delete(comment);
    }
}


```

</details>


<details close>
<summary>BoardRequest.java</summary>

<br>

```java
package com.macro.hjstore.dto.board;

import com.macro.hjstore.model.board.Board;
import com.macro.hjstore.model.comment.Comment;
import com.macro.hjstore.model.comment.QuestionComment;
import com.macro.hjstore.model.question.Question;
import com.macro.hjstore.model.user.User;
import lombok.Getter;
import lombok.Setter;
import org.springframework.security.core.userdetails.UserDetails;

import javax.validation.constraints.NotEmpty;

public class BoardRequest {
    @Setter
    @Getter
    public static class SaveInDTO {
        @NotEmpty
        private String title;
        @NotEmpty
        private String content;

        private String thumbnail;

        public Board toEntity(User user) {
            return Board.builder()
                    .user(user)
                    .title(title)
                    .content(content)
                    .build();
        }

        public Board toEntityAddThumbail(User user) {
            return Board.builder()
                    .user(user)
                    .title(title)
                    .content(content)
                    .thumbnail(thumbnail)
                    .build();
        }

        public Question toQuestionEntity(User user) {
            return Question.builder()
                    .user(user)
                    .title(title)
                    .content(content)
                    .build();
        }
    }

    @Setter
    @Getter
    public static class UpdateInDTO {
        @NotEmpty
        private String title;
        @NotEmpty
        private String content;

        private Long boardId;

        public Board toUpdateEntity(Board board,User user){
            return Board.builder()
                    .user(user)
                    .title(title)
                    .content(content)
                    .id(boardId)
                    .createdAt(board.getCreatedAt())
                    .build();
        }
    }
    @Getter
    public static class CreateComment{

        private String content;


        public Comment toEntity(User user,Board board){
            return Comment.builder()
                    .username(user.getUsername())
                    .userId(user.getId())
                    .content(content)
                    .board(board)
                    .build();
        }

        public QuestionComment toQuestionEntity(User user, Question question){
            return QuestionComment.builder()
                    .username(user.getUsername())
                    .userId(user.getId())
                    .content(content)
                    .question(question)
                    .build();
        }
    }



    @Getter
    public static class UpdateComment{

        private String content;

        public Comment toEntity(Comment comment,User user,Board board){
            return Comment.builder()
                    .id(comment.getId())
                    .username(user.getUsername())
                    .userId(user.getId())
                    .content(content)
                    .createdAt(comment.getCreatedAt())
                    .board(board)
                    .build();
        }
        public QuestionComment toQuestionEntity(QuestionComment questionComment,User user, Question question){
            return QuestionComment.builder()
                    .id(questionComment.getId())
                    .username(user.getUsername())
                    .userId(user.getId())
                    .content(content)
                    .question(question)
                    .createdAt(questionComment.getCreatedAt())
                    .build();
        }
    }

    @Getter
    public static class QuestionSaveIn{
        @NotEmpty
        private String title;
        @NotEmpty
        private String content;

        private String thumbnail;

        private String category;


        public Question toQuestionEntity(User user) {
            return Question.builder()
                    .user(user)
                    .title(title)
                    .content(content)
                    .category(category)
                    .thumbnail(thumbnail)
                    .build();
        }
    }

    @Getter
    public static class QuestionUpdateIn{
        @NotEmpty
        private String title;
        @NotEmpty
        private String content;

        private String category;

        private Long boardId;


        public Question toQuestionUpdateEntity(Question question,User user) {
            return Question.builder()
                    .id(boardId)
                    .user(user)
                    .title(title)
                    .content(content)
                    .category(category)
                    .createdAt(question.getCreatedAt())
                    .build();
        }
    }


}

```

</details>


<details close>
<summary>BoardResponse.java</summary>

<br>

```java
package com.macro.hjstore.dto.board;

import com.macro.hjstore.model.board.Board;
import com.macro.hjstore.model.comment.Comment;
import com.macro.hjstore.model.comment.QuestionComment;
import com.macro.hjstore.model.question.Question;
import lombok.Getter;
import lombok.Setter;

import javax.validation.constraints.NotEmpty;
import javax.validation.constraints.NotNull;
import javax.validation.constraints.Size;
import java.time.LocalDateTime;
import java.util.List;

public class BoardResponse {

    @Getter
    @Setter
    public static class DetailDTO{

        @NotEmpty
        @Size( max = 60)
        private String title;

        @NotEmpty
        private String content;

        private String thumbnail;

        private String username;

        private Long userId;

        private List<BoardResponse.Comments>comments;

        public DetailDTO(String title, String content, String thumbnail, String username,Long userId,List<BoardResponse.Comments>comments) {
            this.title = title;
            this.content = content;
            this.thumbnail = thumbnail;
            this.username = username;
            this.userId = userId;
            this.comments = comments;
        }

    }

    @Getter
    public static class Comments{

        private Long commentId;

        private String username;

        private Long userId;

        private String content;

        private String createdAt;

        public Comments(Comment comment){
            this.commentId = comment.getId();
            this.username = comment.getUsername();
            this.content = comment.getContent();
            this.createdAt = comment.getCreatedAt().toString();
            this.userId = comment.getUserId();
        }

        public Comments(QuestionComment questionComment){
            this.commentId = questionComment.getId();
            this.username = questionComment.getUsername();
            this.content = questionComment.getContent();
            this.createdAt = questionComment.getCreatedAt().toString();
            this.userId = questionComment.getUserId();
        }
    }


    @Getter
    public static class UserBoard {

        @NotEmpty
        private Long id;
        @NotEmpty
        @Size( max = 60)
        private String title;

        @NotEmpty
        private String content;

        private String thumbnail;

        private String username;

        public UserBoard(Board board) {
            this.id = board.getId();
            this.title = board.getTitle();
            this.content = board.getContent();
            this.thumbnail = board.getThumbnail();
            this.username = board.getUser().getUsername();
        }

        public UserBoard(Question question) {
            this.id = question.getId();
            this.title = question.getTitle();
            this.content = question.getContent();
            this.thumbnail = question.getThumbnail();
            this.username = question.getUser().getUsername();
        }
    }

    @Getter
    public static class QuestionBoard {

        @NotEmpty
        private Long id;
        @NotEmpty
        @Size( max = 60)
        private String title;

        @NotEmpty
        private String content;

        private String thumbnail;

        private String username;

        private String category;

        public QuestionBoard(Question question) {
            this.id = question.getId();
            this.title = question.getTitle();
            this.content = question.getContent();
            this.thumbnail = question.getThumbnail();
            this.username = question.getUser().getUsername();
            this.category = question.getCategory();
        }
    }
    @Getter
    @Setter
    public static class QuestionDetail{

        @NotEmpty
        private Long id;

        @NotEmpty
        @Size( max = 60)
        private String title;

        @NotEmpty
        private String content;

        private String thumbnail;

        private String username;

        private String category;

        private Long userId;

        private List<BoardResponse.Comments>comments;

        public QuestionDetail(Long id,String title, String content, String thumbnail, String username,String category,Long userId,List<BoardResponse.Comments>comments) {
            this.id = id;
            this.title = title;
            this.content = content;
            this.thumbnail = thumbnail;
            this.username = username;
            this.category = category;
            this.userId = userId;
            this.comments = comments;
        }
    }
}


```

</details>


<details close>
<summary>Board.java</summary>

<br>

```java
package com.macro.hjstore.model.board;

import com.macro.hjstore.model.comment.Comment;
import com.macro.hjstore.model.user.User;
import lombok.*;

import javax.persistence.*;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

// 저장할 필요가 있는건 tb로 만든다.


@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Getter
@Table(name = "board_tb")
@Entity
public class Board {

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

    private String link = "/detail/";

    @OneToMany(mappedBy = "board",fetch = FetchType.LAZY, cascade = CascadeType.REMOVE, orphanRemoval = true)
    @OrderBy("createdAt DESC")
    private List<Comment>commentList = new ArrayList<>();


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
    public Board(Long id, User user, String title, String content, String thumbnail, LocalDateTime createdAt, LocalDateTime updatedAt) {
        this.id = id;
        this.user = user;
        this.title = title;
        this.content = content;
        this.thumbnail = thumbnail;
        this.createdAt = createdAt;
        this.updatedAt = updatedAt;
    }
}


```

</details>


<details close>
<summary>BoardJPQLRepository.java</summary>

<br>

```java
package com.macro.hjstore.model.board;

import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.PageRequest;
import org.springframework.stereotype.Repository;

import javax.persistence.EntityManager;
import java.util.List;

@RequiredArgsConstructor
@Repository
public class BoardJPQLRepository {
    private final EntityManager em;
    private final int size = 8;

    public Page<Board> findAll(int page) {
        int startPosition = page*size;
        List<Board> boardListPS = em.createQuery("select b from Board b join fetch b.user order by b.id asc")
                .setFirstResult(startPosition) // startPosition
                .setMaxResults(size) // size
                .getResultList();
        Long totalCount = em.createQuery("select count(b) from Board b", Long.class).getSingleResult();
        return new PageImpl<>(boardListPS, PageRequest.of(page, size), totalCount);
    }

    public List<Board> findAllByKeyword(String keyword) {
        List<Board> boardListPS = em.createQuery("select b from Board b where b.title like :keyword or b.content like :keyword")
                .setParameter("keyword", "%" + keyword + "%")
                .getResultList();
        return boardListPS;
    }
    
}

```

</details>


<details close>
<summary>BoardRepository.java</summary>

<br>

```java
package com.macro.hjstore.model.board;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;


public interface BoardRepository extends JpaRepository<Board,Long> {

    @Query("select b from Board b join fetch b.user where b.id = :id")
    Optional<Board> findByIdFetchUser(@Param("id") Long id);

    @Query("select b from Board b order by b.id desc")
    List<Board> findAllBySorted();
}


```

</details>


<details close>
<summary>Comment.java</summary>

<br>

```java
package com.macro.hjstore.model.comment;


import com.macro.hjstore.model.board.Board;
import lombok.AccessLevel;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;

import javax.persistence.*;
import java.time.LocalDateTime;

@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Getter
@Table(name = "comment_tb")
@Entity
public class Comment {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String username;

    private Long userId;

    @Lob
    private String content;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "board_id")
    private Board board;

    private LocalDateTime createdAt;

    private LocalDateTime updatedAt;

    @PrePersist
    protected void onCreate(){
        this.createdAt = LocalDateTime.now();
    }

    @PreUpdate
    protected void onUpdatedAt(){
        this.updatedAt = LocalDateTime.now();
    }

    @Builder
    public Comment(Long id, String username,Long userId ,String content, Board board, LocalDateTime createdAt, LocalDateTime updatedAt) {
        this.id = id;
        this.username = username;
        this.userId = userId;
        this.content = content;
        this.board = board;
        this.createdAt = createdAt;
        this.updatedAt = updatedAt;
    }
}


```

</details>


<details close>
<summary>CommentRepository.java</summary>

<br>

```java
package com.macro.hjstore.model.comment;

import org.springframework.data.jpa.repository.JpaRepository;

public interface CommentRepository extends JpaRepository<Comment,Long> {
}


```

</details>



***


<details close>
<summary></summary>

<br>

```java


```

</details>



***
### 📷View

<details close>
<summary>Image</summary>

<br>



</details>