# 📌DB 및 IMAGE 처리

### ✔️ 데이터베이스
- mariaDB를 사용
- VPC 기본 설정 사용, 워크벤치 사용을 위해, 패스워드로 접근 가능한, 퍼블릭 액세스 허용 (VPC 인터넷게이트웨이 설정관련 학습 후, 퍼블릭 액세스 차단 예정) 
- GUI는 mysql workbench 사용



***
### 📷View

<details close>
<summary>Image</summary>

<br>

![db](https://github.com/gamjagogi/BroStore/assets/110292164/831222ec-9671-4c18-973a-e5e01807253d)

![workbench](https://github.com/gamjagogi/BroStore/assets/110292164/cb59e7a9-8f07-4b8d-9e14-8e00681c1d04)

</details>


***

<br>


### ✔️ 이미지 처리
- S3를 통해, 게시판 작성 시, 등록한 이미지를 s3에 버킷에 추가, 해당 이미지 소스를 db에 저장 후, 사용


***
### 📷View

<details close>
<summary>Image</summary>

<br>

![s3](https://github.com/gamjagogi/BroStore/assets/110292164/5ea0cf12-f218-4a63-a1db-9b1573af5c37)

</details>