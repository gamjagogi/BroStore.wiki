# 📌Search

### ✔️통합 검색
- User Board 게시글, Delivery Product 게시글, 두가지 테이블(Board_tb, Delivery_tb)에서 검색 keyword 조회 후, 출력
- 썸네일, 제목, 내용, 작성자 순으로 출력

### 💻 code

<details close>
<summary>SearchController.java</summary>

<br>

```java
package com.macro.hjstore.controller;

import com.macro.hjstore.dto.ResponseDTO;
import com.macro.hjstore.dto.SearchDTO;
import com.macro.hjstore.service.SearchService;
import lombok.Getter;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RequiredArgsConstructor
@RestController
public class SearchController {

    private final SearchService searchService;

    @GetMapping("/search")
    public ResponseEntity<?> searching(@RequestParam("keyword")String keyword){
        try {
            List<SearchDTO.Response> resultList = searchService.검색(keyword);
            ResponseDTO<?>responseDTO = new ResponseDTO<>(resultList);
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
<summary>SearchService.java</summary>

<br>

```java
package com.macro.hjstore.service;

import com.macro.hjstore.core.annotation.MyLog;
import com.macro.hjstore.dto.SearchDTO;
import com.macro.hjstore.model.board.Board;
import com.macro.hjstore.model.board.BoardJPQLRepository;
import com.macro.hjstore.model.board.BoardRepository;
import com.macro.hjstore.model.deliveryProduct.Delivery;
import com.macro.hjstore.model.deliveryProduct.DeliveryJPQLRepository;
import com.macro.hjstore.model.deliveryProduct.DeliveryRepository;
import lombok.RequiredArgsConstructor;
import org.apache.commons.lang3.StringUtils;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;
import java.util.stream.Collectors;

@Transactional(readOnly = true)
@RequiredArgsConstructor
@Service
public class SearchService {
    private final BoardJPQLRepository boardJPQLRepository;
    private final DeliveryJPQLRepository deliveryJPQLRepository;

    @MyLog
    public List<SearchDTO.Response>검색(String keyword) throws Exception{

        ArrayList<SearchDTO.Response>allList = new ArrayList<>();

        List<Delivery> deliveryList = deliveryJPQLRepository.findAllByKeyword(keyword);
        allList.addAll(deliveryList.stream().map(delivery -> new SearchDTO.Response(delivery)).collect(Collectors.toList()));
        List<Board> boardList = boardJPQLRepository.findAllByKeyword(keyword);
        allList.addAll(boardList.stream().map(board -> new SearchDTO.Response(board)).collect(Collectors.toList()));

        Collections.sort(allList, new Comparator<SearchDTO.Response>() {
            @Override
            public int compare(SearchDTO.Response o1, SearchDTO.Response o2) {
                int count1 = getCountKeywordOccurrences(o1, keyword);
                int count2 = getCountKeywordOccurrences(o2, keyword);
                return Integer.compare(count2, count1);
            }
        });
        return allList;
    }

    private int getCountKeywordOccurrences(SearchDTO.Response response, String keyword) {
        // Count how many times the keyword appears in the fields of Delivery entity
        int count = 0;
        if (response.getContent() != null) {
            count += StringUtils.countMatches(response.getContent().toLowerCase(), keyword.toLowerCase());
        }
        if (response.getTitle() != null) {
            count += StringUtils.countMatches(response.getTitle().toLowerCase(), keyword.toLowerCase());
        }
        return count;
    }

}


```

</details>


<details close>
<summary>SearchDTO.java</summary>

<br>

```java
package com.macro.hjstore.dto;

import com.macro.hjstore.model.board.Board;
import com.macro.hjstore.model.deliveryProduct.Delivery;
import lombok.Getter;

public class SearchDTO {

    @Getter
    public static class Response{

        private String thumbnail;

        private String title;

        private String content;

        private String by;

        private String link;

        private Long id;

        public Response(Delivery delivery){
            this.thumbnail = delivery.getThumbnail();
            this.title = delivery.getName();
            this.content = delivery.getDescription();
            this.by = delivery.getSoldBy();
            this.link = delivery.getLink();
            this.id = delivery.getId();
        }

        public Response(Board board){
            this.thumbnail = board.getThumbnail();
            this.title = board.getTitle();
            this.content = board.getContent();
            this.by = board.getUser().getUsername();
            this.link = board.getLink();
            this.id = board.getId();
        }
    }
}


```

</details>



***



<details close>
<summary>SearchView.jsx</summary>

<br>

```js
import React, {lazy, useEffect, useState} from "react";
import {Link, useSearchParams} from "react-router-dom";

import {useNavigate} from "react-router-dom";

import axios from "../Request/RequestConfig";
import SearchProducts from "./SearchProducts";
import Paging from "../../components/Paging";


const SearchView = () => {

  const [searchParams] = useSearchParams();
  const navigate = useNavigate();
  const [currentPage, setCurrentPage] = useState(1);
  const [currentProducts, setCurrentProducts] = useState([]);
  const [totalPages, setTotalPages] = useState(null);
  const [totalItems, setTotalItems] = useState(0);

  const keyword = searchParams.get('keyword');

  useEffect(() => {
    handleSearch().then((products) => {
      console.log(products.length);
      setCurrentProducts(products);
      setTotalItems(products.length);
    })
        .catch((error) => {
          console.error('Error occurred while fetching products:', error);
        })
  }, [keyword]);


  const onPageChanged = (page) => {
    handleSearch().then((products) => {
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

  const handleSearch = async () => {
    try {
      const response = await axios.get(`/search?keyword=${keyword}`, {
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


  return (
      <React.Fragment>
        <div className="bg-secondary border-top p-4 text-white mb-3">
          <h1 className="display-6 text-center">Result Searching</h1>
        </div>
        <div className="container mb-3">
          <div className="row">
            <div className="col-md-12">
              <div className="card">
                <div className="table-responsive">
                  <table className="table table-borderless">
                    <thead className="text-muted">
                    <tr className="small text-uppercase">
                      <th scope="col" width={120}>thumbnail</th>
                      <th scope="col" width={120}>
                        title
                      </th>
                      <th scope="col" width={150}>
                        content
                      </th>
                      <th scope="col"  width={130}>by</th>
                    </tr>
                    </thead>
                    {currentProducts.map((item, idx) => {
                      return (
                          <tbody key={idx}>
                          <SearchProducts
                              item={item}
                          />
                          </tbody>
                      )
                    })}
                  </table>
                </div>

              </div>
            </div>
          </div>
        </div>
        <div className="bg-light border-top p-4">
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
        </div>
      </React.Fragment>
  );
};

export default SearchView;


```

</details>


<details close>
<summary>SearchProducts.jsx</summary>

<br>

```js
import React, {useEffect, useState} from "react";
import {Link} from "react-router-dom";



const SearchProduct = (props) => {

    const {item} = props;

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
                </div>
            </td>
            <td>
                <div className="input-group input-group-sm mw-140">
                    <div className="col" style={{width: '200px'}}>
                        <Link
                            to={item.link + item.id}
                            className="text-decoration-none"
                        >
                            {item.title}
                        </Link>
                    </div>
                </div>
            </td>
            <td>
                <small className="d-block text-muted">
                    {item.content}
                </small>
            </td>
            <td className="text-end">
                <div className="input-group input-group-sm mw-140">
                    <span>{item.username}</span>
                </div>
            </td>
        </tr>
    )
}
export default SearchProduct;

```

</details>



***
### 📷View

<details close>
<summary>Image</summary>

<br>

![2023-08-11 18 17 43](https://github.com/gamjagogi/hjStore/assets/110292164/16d69687-a6da-4e41-b14f-08a84dd2ac81)


</details>