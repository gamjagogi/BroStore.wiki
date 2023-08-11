# 📌Notice

### ✔️공지사항 페이지
- ROLE_ADMIN 권한 유저만 글 작성, 수정, 삭제 가능 (클라이언트 사이드에서 권한 확인, 서버 사이드에서는, 시큐리티 설정)
- 페이징, 최신글 순으로 정렬

### 💻 code

<details close>
<summary>NoticeController.java</summary>

<br>

```java
package com.macro.hjstore.controller;

import com.macro.hjstore.core.auth.session.MyUserDetails;
import com.macro.hjstore.core.exception.Exception400;
import com.macro.hjstore.dto.ResponseDTO;
import com.macro.hjstore.dto.board.BoardRequest;
import com.macro.hjstore.dto.board.BoardResponse;
import com.macro.hjstore.dto.notice.NoticeDTO;
import com.macro.hjstore.model.board.Board;
import com.macro.hjstore.model.notice.Notice;
import com.macro.hjstore.model.user.User;
import com.macro.hjstore.service.NoticeService;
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
public class NoticeController {

    private final NoticeService noticeService;

    @GetMapping("/notice")
    public ResponseEntity<?> getBoard(){
        List<NoticeDTO.NoticeElement> userBoardList = noticeService.게시글목록보기();
        ResponseDTO<?> responseDTO = new ResponseDTO<>(userBoardList);
        return ResponseEntity.ok().body(responseDTO);
    }

    @GetMapping("/notice/detail/{id}")
    public ResponseEntity<?> detail(@PathVariable("id") Long id){
        NoticeDTO.Detail detailDTO = noticeService.게시글상세보기(id);
        ResponseDTO responseDTO = new ResponseDTO(detailDTO);
        return ResponseEntity.ok().body(responseDTO);
    }

    @PostMapping("/admin/notice/save")
    public ResponseEntity<?> savePost(@RequestBody @Valid NoticeDTO.SaveInDTO saveInDTO
            , @AuthenticationPrincipal MyUserDetails userDetails, Errors errors){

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
            Notice noticePS = saveInDTO.toEntity(userPS);
            noticeService.글작성하기(noticePS);
        }catch (Exception e){
            throw new Exception400("에러발생 : ",e.getMessage());
        }
        return ResponseEntity.ok().build();
    }

    @PostMapping("/admin/notice/update/{id}")
    public ResponseEntity<?> update(@PathVariable("id") Long id, @RequestBody @Valid NoticeDTO.UpdateInDTO updateDTO, @AuthenticationPrincipal MyUserDetails userDetails, Errors errors) {
        if (userDetails.getUser().getId() == id) {
            try {
                Notice noticePS = noticeService.보드ID로글찾기(updateDTO.getBoardId());

                if (noticePS.getUser().getId() != id) {
                    return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
                }

                noticeService.게시글수정하기(noticePS,id,updateDTO);


                return ResponseEntity.ok().build();
            }catch (Exception e){
                System.out.println(e.getMessage());
                return ResponseEntity.status(HttpStatus.NOT_FOUND).build();
            }
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @PostMapping("/admin/notice/delete/{id}/{userId}")
    public ResponseEntity<?> delete(@PathVariable("id") Long id,@PathVariable("userId")Long userId,@AuthenticationPrincipal MyUserDetails userDetails){

        if (userDetails.getUser().getId() == userId) {
            try {
                noticeService.글삭제하기(id);
                return ResponseEntity.ok().build();
            }catch (Exception e){
                System.out.println(e.getMessage());
                return ResponseEntity.status(HttpStatus.BAD_REQUEST).build();
            }
        } else {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }

    @GetMapping("/notice/search")
    public ResponseEntity<?>search(@RequestParam("keyword")String keyword){
        try {
            List<NoticeDTO.NoticeElement>userBoardList = noticeService.검색(keyword);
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
<summary>NoticeService.java</summary>

<br>

```java
package com.macro.hjstore.service;

import com.macro.hjstore.core.annotation.MyLog;
import com.macro.hjstore.core.exception.Exception404;
import com.macro.hjstore.dto.board.BoardRequest;
import com.macro.hjstore.dto.board.BoardResponse;
import com.macro.hjstore.dto.notice.NoticeDTO;
import com.macro.hjstore.model.board.Board;
import com.macro.hjstore.model.notice.Notice;
import com.macro.hjstore.model.notice.NoticeJPQLRepository;
import com.macro.hjstore.model.notice.NoticeRepository;
import com.macro.hjstore.model.user.User;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.stream.Collectors;


@Transactional(readOnly = true)
@RequiredArgsConstructor
@Service
public class NoticeService {

    private final NoticeRepository noticeRepository;

    private final NoticeJPQLRepository noticeJPQLRepository;

    private final UserService userService;

    @MyLog
    public List<NoticeDTO.NoticeElement> 게시글목록보기(){
        try {
            List<Notice> noticeList = noticeRepository.findAllBySorted();
            System.out.println("공지 리스트 찾음! 이제 공지 하나하나, 응답을 위해 필터링!");
            List<NoticeDTO.NoticeElement>userBoardList = noticeList.stream()
                    .map(notice -> new NoticeDTO.NoticeElement(notice)).collect(Collectors.toList());
            System.out.println("응답준비 완료!");
            return userBoardList;
        }catch (Exception e){
            throw new Exception404("게시글이 존재하지 않습니다.  에러내용: "+e.getMessage());
        }
    }

    @MyLog
    public NoticeDTO.Detail 게시글상세보기(Long id){
        Notice noticePS = noticeRepository.findByIdFetchUser(id)
                .orElseThrow(() -> new Exception404("해당 게시글을 찾을 수가 없습니다."));
        NoticeDTO.Detail detailDTO = new NoticeDTO.Detail(noticePS);
        return detailDTO;
    }

    @MyLog
    public void 글작성하기(Notice board){
        noticeRepository.save(board);
    }


    @MyLog
    public Notice 보드ID로글찾기(Long boardId){
        Notice boardPS = noticeRepository.findById(boardId)
                .orElseThrow(() -> new Exception404("해당 글을 찾을 수 없습니다!"));
        return boardPS;
    }

    @MyLog
    @Transactional
    public void 게시글수정하기(Notice notice,Long userId, NoticeDTO.UpdateInDTO update){
        User userPS =  userService.회원찾기(userId);
        System.out.println("수정한 게시글 제목: "+update.getTitle());
        Notice boardPS = update.toUpdateEntity(notice,userPS);
        noticeRepository.save(boardPS);
    }

    @MyLog
    @Transactional
    public void 글삭제하기(Long id){
            Notice boardPS = noticeRepository.findById(id)
                .orElseThrow(() -> new Exception404("해당 글을 찾을 수 없습니다."));
        System.out.println("해당 글찾기 완료, 삭제직전!!!!!");
        noticeRepository.delete(boardPS);
    }

    @MyLog
    @Transactional
    public List<NoticeDTO.NoticeElement>검색(String keyword) throws Exception404{
        List<Notice> boardList = noticeJPQLRepository.findAllByKeyword(keyword);
        List<NoticeDTO.NoticeElement>userBoardList = boardList.stream()
                .map(board -> new NoticeDTO.NoticeElement(board)).collect(Collectors.toList());
        return userBoardList;
    }
}


```

</details>


<details close>
<summary>Notice.java</summary>

<br>

```java
package com.macro.hjstore.model.notice;

import com.macro.hjstore.model.user.User;
import lombok.*;

import javax.persistence.*;
import java.time.LocalDateTime;


@NoArgsConstructor
@Getter
@Table(name = "notice_tb")
@Entity
public class Notice {
    @Id
    @Column(name = "notice_id")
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

    private String link = "/notice/";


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
    public Notice(Long id, User user, String title, String content, String link, LocalDateTime createdAt, LocalDateTime updatedAt) {
        this.id = id;
        this.user = user;
        this.title = title;
        this.content = content;
        this.link = link;
        this.createdAt = createdAt;
        this.updatedAt = updatedAt;
    }
}


```

</details>


<details close>
<summary>NoticeJPQLRepository.java</summary>

<br>

```java
package com.macro.hjstore.model.notice;

import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Repository;

import javax.persistence.EntityManager;
import java.util.List;

@RequiredArgsConstructor
@Repository
public class NoticeJPQLRepository {

    private final EntityManager em;


    public List<Notice> findAllByKeyword(String keyword) {
        List<Notice> boardListPS = em.createQuery("select b from Notice b where b.title like :keyword or b.content like :keyword")
                .setParameter("keyword", "%" + keyword + "%")
                .getResultList();
        return boardListPS;
    }
}


```

</details>


<details close>
<summary>NoticeRepository.java</summary>

<br>

```java
package com.macro.hjstore.model.notice;


import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.List;
import java.util.Optional;

public interface NoticeRepository extends JpaRepository<Notice,Long> {

    @Query("select b from Notice b join fetch b.user where b.id = :id")
    Optional<Notice> findByIdFetchUser(@Param("id") Long id);

    @Query("select b from Notice b order by b.id desc")
    List<Notice> findAllBySorted();
}


```

</details>



***


<details close>
<summary>Notice.jsx</summary>

<br>

```js
import React, {useState, useEffect} from 'react';
import {Container} from "../../components/Styles/Container/Container.style";
import {useLocation, useNavigate} from "react-router-dom";

import ListGroup from 'react-bootstrap/ListGroup';
import Image from 'react-bootstrap/Image';
import axios from '../Request/RequestConfig.js';
import Paging from "../../components/Paging";



const Notice = () => {
    const [loginError, setLoginError] = useState('');
    const [currentPage, setCurrentPage] = useState(1);
    const [currentProducts, setCurrentProducts] = useState([]);
    const [totalPages, setTotalPages] = useState(null);
    const [totalItems, setTotalItems] = useState(0);
    const [keyword, setKeyword] = useState('');
    const navigate = useNavigate();
    const MAX_DESCRIPTION_LENGTH = 100;

    const commentRowStyle = {
        wordWrap: 'break-word', // 긴 텍스트를 자동으로 줄바꿈
        whiteSpace: 'pre-wrap', // 줄바꿈과 공백을 유지하도록 설정
    };





    useEffect(() => {
        handlePage().then((products) => {
            console.log(products.length);
            const offset = (currentPage - 1) * 9;
            const currentProducts = products.slice(offset, offset + 9);
            setCurrentProducts(currentProducts);
            setTotalItems(products.length);
        })
            .catch((error) => {
                console.error('Error occurred while fetching products:', error);
            })
        return;
    }, []);



    const contentLengthConfig = (props) => {
        const truncatedDescription = props.content.substring(0, MAX_DESCRIPTION_LENGTH);

        const parser = new DOMParser();
        const doc = parser.parseFromString(truncatedDescription, "text/html");
        console.log(doc);
        const plainText = doc.body.textContent;
        console.log(plainText);
        return plainText;
    }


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
                const response = await axios.get("/notice", {
                    headers: {
                        'Content-Type': 'application/json',
                    },
                });

                if (response.status == 200) {
                    const data = await response.data.data;
                    console.log(data);
                    return data;
                } else {
                    console.error('게시글을 가져오지 못했습니다.');
                }
        } catch (error) {
            console.error('에러발생..', error);
        }
    };

    const handlePosting = () => {
        const userId = sessionStorage.getItem('userData2');
        const userRole = sessionStorage.getItem('userRole');
        if(!userId){
            alert('로그인이 필요합니다.');
            return window.location.reload();
        }
        if(!userRole.match("ROLE_ADMIN")){
            console.log(userRole);
            alert('권한이 없습니다..');
            return window.location.reload();
        }
        navigate('/noticeEditor');
    }

    const handleSubmit = async (e) => {
        e.preventDefault();
        try {
            const response = await axios.get(`/notice/search?keyword=${keyword}`, {
                headers: {
                    'Content-Type': 'application/json',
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
                <h1 style={{fontSize:'80px'}}> Notice </h1>
            </header>
            <div style={{display: 'flex', justifyContent: 'flex-end'}}>
                <input type="text" placeholder="Search" name="search" onChange={onSearching}/>
                <button onClick={handleSubmit} style={{marginLeft: '0.5em'}}>Search</button>
            </div>
            <div style={{display: 'flex', justifyContent: 'flex-end', marginTop: '0.5em'}}>
                    <button onClick={handlePosting} style={{marginLeft: '0.5em'}}>글작성</button>
            </div>

            <ListGroup as="ol" style={{margin:'20px'}}>
                {currentProducts.map((board) => (
                    <ListGroup.Item as="li" key={board.id}>
                        <div className="row" style={{ minHeight: '130px' }}>
                            <div className="col-8 d-flex justify-content-center align-items-center text-break text-wrap"> {/* d-flex와 justify-content-center, align-items-center를 추가 */}
                                <h4 className="fw-bold">{board.title}</h4>
                            </div>

                            <div className="col-4 d-flex justify-content-center align-items-center"> {/* d-flex와 justify-content-center, align-items-center를 추가 */}
                                <div style={{fontStyle:'italic'}}>작성자: {board.username}</div>
                            </div>

                            <div className="col-12 d-flex justify-content-center text-break text-wrap"> {/* d-flex와 justify-content-center를 추가 */}
                                <a href={`/notice/${board.id}`}>
                                    {contentLengthConfig(board)}
                                </a>
                            </div>
                        </div>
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

export default Notice;


```

</details>


<details close>
<summary>NoticeDetailPage.js</summary>

<br>

```js
import React, {useState, useEffect, useRef} from 'react';
import {useParams} from 'react-router-dom';
import {Container, Card} from 'react-bootstrap';
import {useNavigate} from 'react-router-dom';
import axios from '../Request/RequestConfig.js';
import { Row, Col, Form, Button } from 'react-bootstrap';
import Paging from "../../components/Paging";

export default function NoticeDetailPage() {
    // 게시글 ID를 URL 파라미터로부터 추출합니다.
    const {id} = useParams();

    const [loginError, setLoginError] = useState('');
    const [title, setTitle] = useState('');
    const [content, setContent] = useState('');
    const [boardUserId, setBoardUserId] = useState('');


    const navigate = useNavigate();

    const userId = sessionStorage.getItem('userData2');
    const boardId = id;

    useEffect(() => {
        fetchPost();
        return;
    },[])



    const handleGoBack = () => {
        navigate('/notice'); // 뒤로가기 버튼을 누를 때 이전 페이지로 이동
    };

    // 본문 업데이트
    const handleUpdate = () => {
        const userId = sessionStorage.getItem('userData2');
        if (boardUserId != userId) {
            alert('권한이 없습니다.');
            return window.location.reload();
        }
        navigate(`/notice/editor/${userId}?boardId=${id}&content=${content}&title=${title}`);
    }

    // 본문, 댓글 가져오기.
    const fetchPost = async () => {
        try {
            const response = await axios.get(`/notice/detail/${id}`, {
                headers: {
                    'Content-Type': 'application/json',
                },
            });

            if (response.status == 200) {
                const postData = await response.data;
                console.log(postData.data);
                setTitle(postData.data.title);
                setContent(postData.data.content);
                setBoardUserId(postData.data.userId);
                return;
            } else {
                console.error('게시글을 가져오는데 실패했습니다.');
            }
        } catch (error) {
            console.error('에러발생..', error);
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

            if(accessToken && refreshToken){
                const response = await axios.post(`/admin/notice/delete/${id}/${userId}`,JSON.stringify(""),{
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    }
                });

                if (response.status == 200) {
                    // 응답 성공 시 처리할 작업
                    alert('삭제 성공');
                    navigate('/notice');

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
        <div style={{minHeight: '120vh', marginTop: '50px',marginBottom:'30px'}}>
            <Container fluid>
                <Card border="primary">
                    <Card.Header style={{fontSize: '30px'}}>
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
        </div>
    );
}


```

</details>


<details close>
<summary>NoticeEditor.js</summary>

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



export default function NoticeEditor() {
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
        if (newTitle.length <= 50) {
            setTitle(newTitle);
        } else {
            // 팝업을 띄우는 로직을 추가하거나 원하는 작업을 수행합니다.
            // 예시: alert을 사용하여 팝업을 띄움
            alert('제목은 50자 이하여야 합니다.');
        }
    };

    const onChangeContent = (content) => {
        if(content) {
            setContent(content);
        }else {
            return alert('내용을 입력해주세요.');
        }
    };

    const handleSubmit = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');
            console.log(accessToken);
            console.log(refreshToken);

            const requestData = {title, content};


            if (accessToken && refreshToken) {
                // 요청 보내기
                console.log(requestData);
                const response = await axios.post('/admin/notice/save', JSON.stringify(requestData), {
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${accessToken}`,
                        'RefreshToken': `Bearer ${refreshToken}`,
                    },
                });

                if (response.status == 200) {
                    // 응답 성공 시 처리할 작업
                    alert('글 작성 성공');
                    navigate('/notice');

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
    //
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
    //
    //
    //     // Quill 컨텐츠의 각 블록을 순회하면서 이미지를 찾고, 식별자와 일치하는 이미지를 삭제
    //     contents.ops.forEach((block) => {
    //         if (block.insert && block.insert.image ) {
    //             const imageIndex = contents.ops.indexOf(block);
    //             console.log('quill내부');
    //
    //             if (imageIndex == itemIndex) {
    //                 // 이미지 삭제
    //                 editor.deleteText(contents.ops.indexOf(block, 1));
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


    const handleCancel = () => {
        navigate('/notice');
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
            <div className="footer" style={{marginTop: 'auto', padding: '10px', position: 'relative', top: '70px'}}>
                <div style={{
                    display: 'flex',
                    justifyContent: 'flex-end',
                    marginTop: 'auto',
                    marginRight: '10px',
                    position: 'relative',
                    top: '-200px'
                }}>
                    <Button onClick={handleSubmit} style={{marginRight: '10px'}}>완료</Button>
                    <Button onClick={handleCancel}>취소</Button>
                </div>
            </div>
        </div>

    );
}


```

</details>


<details close>
<summary>NoticeEditorFix.jsx</summary>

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
import {Button, Dropdown, ListGroup} from "react-bootstrap";
import {Editor} from "../../components/Styles/Editorform/Editor.style";
import Card from "react-bootstrap/Card";


export default function NoticeEditorFix() {
    const [searchParams] = useSearchParams();
    const boardId = searchParams.get("boardId");
    const id = sessionStorage.getItem('userData2');

    const [title, setTitle] = useState(searchParams.get("title"));
    const [content,setContent] = useState(searchParams.get("content"));
    //const [updateContent,setUpdateContent] = useState('');

    const quillRef = useRef(null);

    const [loginError, setLoginError] = useState('');
    const [imageSrc, setImageSrc] = useState('');

    const [index, setIndex] = useState('')

    const [urls, setUrls] = useState([]);
    const [updatedDomArray, setUpdatedDomArray] = useState([]);
    const [deleted, setDeleted] = useState('');

    const navigate = useNavigate();

    // useEffect(() => {
    //    fetchPost().then((content) => {
    //        console.log(content);
    //        setContent(content);
    //    })
    //
    //    return;
    // },[])
    //
    // const fetchPost = async () => {
    //     try {
    //         const response = await axios.get(`/notice/detail/${boardId}`, {
    //             headers: {
    //                 'Content-Type': 'application/json',
    //             },
    //         });
    //
    //         if (response.status == 200) {
    //             const postData = await response.data;
    //             console.log(postData.data);
    //             setTitle(postData.data.title);
    //             const parsedString = postData.data.content.replace(/<p>(.*?)<\/p>/gi, "$1");
    //             console.log(parsedString);
    //             setContent(parsedString);
    //             return parsedString;
    //         } else {
    //             console.error('게시글을 가져오는데 실패했습니다.');
    //         }
    //     } catch (error) {
    //         console.error('에러발생..', error);
    //     }
    // };
    //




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
        if (newTitle.length <= 50) {
            setTitle(newTitle);
        } else {
            // 팝업을 띄우는 로직을 추가하거나 원하는 작업을 수행합니다.
            // 예시: alert을 사용하여 팝업을 띄움
            alert('제목은 60자 이하여야 합니다.');
        }
    };

    const onChangeContent = (event) => {
        console.log(event)
        setContent(event);
    };

    const handleSubmit = async () => {
        try {
            const accessToken = localStorage.getItem('accessToken');
            const refreshToken = localStorage.getItem('refreshToken');

            console.log(accessToken);
            console.log(refreshToken);

            const requestData = { title,content,boardId};

            console.log(requestData);

            if (accessToken && refreshToken) {
                // 요청 보내기
                const response = await axios.post(`/admin/notice/update/${id}`, JSON.stringify(requestData), {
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
                    navigate('/notice');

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
    //     return;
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
    //     return;
    //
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
    //


    const onClickBack = () => {
        navigate('/notice');
    }

    return (
        <div style={{display: 'flex', flexDirection: 'column', height: '100vh'}}>
            <input
                type="text"
                defaultValue={title}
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
                    defaultValue={content}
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

            <div className="footer" style={{marginTop: 'auto', padding: '10px', position: 'relative', top: '70px'}}>
                <div style={{
                    display: 'flex',
                    justifyContent: 'flex-end',
                    marginTop: 'auto',
                    marginRight: '10px',
                    position: 'relative',
                    top: '-200px'
                }}>
                    <Button onClick={handleSubmit} style={{marginRight: '10px'}}>완료</Button>
                    <Button onClick={onClickBack}>취소</Button>
                </div>
            </div>
        </div>

    );
}


```

</details>



***
### 📷View

<details close>
<summary>Image</summary>

<br>



</details>