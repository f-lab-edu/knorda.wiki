### 사용자 기능
`/user` directory 하위에 구성

| method | path                         | description         |
|--------|------------------------------|---------------------|
| POST   | /user/login                  | ID/password를 입력해 로그인 |
| POST   | /user/logout                 | 로그아웃                |
| POST   | /user/signup                 | 회원가입                |
| GET    | /user/duplicate-id/{user-id} | id 중복 여부 찾기         |
| GET    | /user/info                   | 자신의 정보 조회           |
| PUT    | /user/info                   | 자신의 정보 수정           |
| DELETE | /user                        | 자신의 정보 삭제           |
| GET    | /user/{user-id}/info         | 사용자 정보 조회           |
| PUT    | /user/{user-id}/info         | 사용자 정보 수정           |
| DELETE | /user/{user-id}              | 사용자 정보 삭제           |

- `/user/{user-id}/~` path는 관리자 접근 용으로 

### 상품 관리
`/product` directory 하위에 구성

| method | path                    | description                   |
|--------|-------------------------|-------------------------------|
| POST   | /product/register       | 상품 등록                         |
| GET    | /product/list           | 상품 목록 조회                      |
| GET    | /product/{product-id}   | 상품 상세 조회                      |
| PUT    | /product/{product-id}   | 상품 정보 수정                      |
| DELETE | /product/{product-id}   | 상품 삭제                         |

### 경매
`/auction` directory 하위에 구성

| method | path                  | description |
|--------|-----------------------|-------------|
| POST   | /auction/register     | 경매 등록       |
| GET    | /auction/list         | 경매 목록 조회    |
| GET    | /auction/{auction-id} | 경매 기본 정보 조회 |
| PUT    | /auction/{auction-id} | 경매 정보 수정    |
| DELETE | /auction/{auction-id} | 경매 삭제       |
- 기본 정보에는 경매 시작/종료 시간, 상품의 id, 경매 시작 가격, 최소 단위, 경매 상태 등이 포함
  - auction table의 정보
- 경매 페이지에는 경매의 기본정보와 현대 최대 입찰가와 입찰자의 정보, 상품의 정보가 출력되야 하고, 이는 별개의 api로 제공
- 입찰과 관련된 api는 `/auction/{auction-id}/bid` directory 하위에 구성

#### 상세 정보
| method | path                            | description       |
|--------|---------------------------------|-------------------|
| GET    | /auction/{auction-id}/bid/log   | 입찰 로그 조회          |
| GET    | /auction/{auction-id}/bid/price | 현재 최대 입찰가와 입찰자 조회 |

#### 입찰
| method | path                                         | description       |
|--------|----------------------------------------------|-------------------|
| POST   | /auction/{auction-id}/bid                    | 입찰하기              |
| POST   | /auction/{auction-id}/bid/max                | 최고입찰가 설정하기        |
| GET    | /auction/{auction-id}/user/bid/log           | 자신의 입찰 로그 확인      |
| GET    | /auction/{auction-id}/user/{user-id}/bid/log | user-id의 입찰 로그 확인 |

- DELETE는 사용자에겐 불가능하게
  - DELETE할 때 최고입찰가의 존재 때문에 delete 로직을 구성해야 함 추후 구현필요
- 다른 사용자의 id는 비공개이므로 일반 사용자는 다른 사람의 입찰로그를 확인할 수 없음


### 사용자 알람
`/alarm` directory 하위에 구성

| method | path              | description  |
|--------|-------------------|--------------|
| GET    | /alarm/list       | 전체 알람 목록 조회  |
| GET    | /alarm/new        | 새로운 알람 목록 조회 |
| GET    | /alarm/{alarm-id} | 알람 상세 조회     |
| PUT    | /alarm/{alarm-id} | 알람 읽음 처리     |



### 정해야 할 것
- List 조회 시, RESTful 하려면 GET method를 쓰는게 맞는데, pagination을 위해서는 query string OR POST?
  - 외부 API를 사용했을 때는 query string을 사용하는 곳도 있고, 검색 조건이 복잡한 경우에는 POST를 사용하여 body로 받는 경우도 있었음
  - 검색 조건이 복잡하지 않으므로 query string으로?
  - `/list?page=1&size=10&name=상품명`
- pagination의 경우, 그냥 page/size를 받아 limit/offset으로 하면 멱등성이 깨질 수 있음 (조회 도중 데이터 개수 변경시)
  - cursor 방식을 사용하는 것이 필요
