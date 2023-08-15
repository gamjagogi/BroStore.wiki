# 💻Deployment

### ✔️배포

### 📌사용 툴
- docker
- aws Ec2
- aws Route 53


***
### 📷배포 과정

<details close>
<summary>서버 배포</summary>


<br>
- 도커를 통해, 전체 개발 환경을 컨테이너에 담아두고, ec2 우분투 서버에서, 도커를 통해를 통해 배포.


![docker](https://github.com/gamjagogi/BroStore/assets/110292164/f4e57a33-e000-4496-ab4b-45ebb0c12210)

![ec2](https://github.com/gamjagogi/BroStore/assets/110292164/1691dd36-8771-4e00-91fa-f8c7e6acb02f)



<br>

- 가비아를 통해 도메인 구매 후, Route 53을 통해, ec2서버를 https로 연결 

![gabia](https://github.com/gamjagogi/BroStore/assets/110292164/757467aa-2b00-4b61-b19f-4c18dff0614a)

![route](https://github.com/gamjagogi/BroStore/assets/110292164/29083b98-7488-40c9-8958-d29c7f5ad49b)


</details>


***


<details close>
<summary>프론트 서버 배포</summary>

<br>
- netflify를 통해, github 레파지토리를 연결하여, 리액트 서버를 배포 (도메인 변경을 하지않았습니다)
<br>

![fornt](https://github.com/gamjagogi/BroStore/assets/110292164/1d03e343-9d1a-4563-9413-28ea844e508a)


</details>

