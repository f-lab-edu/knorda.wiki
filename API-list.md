## Version 1
- `/v1`

### 사용자 기능
- 사용자 객체는 `/members`

| method | path                         | description          |
|--------|------------------------------|----------------------|
| POST   | /login                       | ID/password를 입력해 로그인 |
| POST   | /logout                      | 로그아웃                 |
| POST   | /members                        | 회원가입                 |
| GET    | /members/duplicate-id/{member-name} | id 중복 여부 찾기          |
| GET    | /members/me                     | 자신의 정보 조회            |
| PUT    | /members                        | 자신의 정보 수정            |
| DELETE | /members                        | 자신의 정보 삭제            |
| GET    | /members/{member-id}              | 사용자 정보 조회            |
| GET    | /members                        | 전체 회원 정보 조회          |
| PUT    | /members/{member-id}              | 사용자 정보 수정            |
| DELETE | /members/{member-id}              | 사용자 정보 삭제            |

- `/members/{user-id}/~` path는 관리자 접근 용으로 

- `id`는 컬럼의 Primary key이고, 로그인 시에 사용하는 `사용자 아이디`는 member-name

- logout에 POST를 사용하는 이유
  - GET은 브라우저에서 캐싱된 페이지를 보여주는 경우가 있으므로, POST를 사용하여 캐싱을 방지함
  - DELETE를 사용하는 경우도 있는 것으로 보이는데, 객체를 삭제하지 않으므로 POST를 사용하는 것이 더 맞는듯

- GET `/users`의 경우 RESTful하려면 users list를 조회해야 함
  - 자기 자신의 정보를 조회하는 URI는 `/user`? or `/users/{user-id}`를 사용?

### 상품 관리
상품 객체는 `/products`

| method | path                   | description |
|--------|------------------------|-------------|
| POST   | /products              | 상품 등록       |
| GET    | /products              | 상품 목록 조회 (querying 가능하게)    |
| GET    | /products/{product-id} | 상품 상세 조회    |
| PUT    | /products/{product-id} | 상품 정보 수정    |
| DELETE | /products/{product-id} | 상품 삭제       |
| POST   | /products/{product-id}/images | 상품 이미지 등록    |
| PUT    | /products/{product-id}/images | 상품 이미지 수정    |
| DELETE | /products/{product-id}/images | 상품 이미지 삭제    |
| GET    | /products/{product-id}/images | 상품 이미지 조회 (URL 리턴?)    |

- 상품 등록/수정 시 이미지는 어떻게?
  - 이미지를 등록/삭제하는 method를 추가 (multipart/form-data를 통해서 image 파일 직접 업로드)
  - form-data로 직접 이미지를 올리는 것 이외에도, url을 받아서 처리할 수도 있도록?
- 이미지를 업로드하는 위치는?
  - 우선 WAS가 실행되는 서버에 업로드하는 것으로 구현하고, 이후에 클라우드 스토리지를 사용하는 것으로 변경하면 좋을 듯
  - 이미지 업로드 과정을 여러 가지로 구축하고 마음대로 바꿀 수 있게 하려면 어떻게 구현해야 좋을 것인지??
    - 공통적인 메소드로 구성된 abstract class imageUploader를 생성하고, 이를 상속받는 실제 구현체를 여러 가지로 만들면, 나중에 생성자만 바꿔주면 된다
- 이미지 데이터를 저장하는 entity를 추가해야 하나?
  - 상품 엔티티가 있는 경우에만 이미지를 등록/삭제 가능하게 해도 문제없을 것 같음
  - 상품 당 두 개 이상의 이미지를 가지게 할 경우에는 별개의 엔티티를 추가하는 것이 맞다
- 이미지 PUT, DELETE 메소드 호출 시, 기존 이미지 파일은 삭제 처리하는 비즈니스 로직 필요
- 이미지 관리 클래스의 경우 상위 abstract 클래스를 두고, 이를 상속받아서 구현할 것
  - 이후 다른 방법으로 이미지를 관리할 경우, 이미지 관리 클래스를 호출하여 사용하는 코드는 수정할 필요가 없도록

- 등록 API는 비동기로?
  - 이미지 등록 시 시간이 걸릴 수 있으므로, 파일 저장을 대기하고 끝나야 리턴해주는 방식은 효율 X
  - 호출하면 202를 리턴하고, 업로드가 끝났는지 아닌지를 확인할 수 있는 GET Method의 API 주소를 같이 리턴해줘야함
     - 성공했을 경우 return body에는 이미지 URL을 추가해도 됨?
     - 아니면 혹은 업로드가 끝났는지의 여부는 GET product/id 메소드를 그대로 사용해도 괜찮을까?
  - 비동기로 처리하려면 구조는 어떻게 해야 할지?
- 상품 등록 시 조건
  - 상품명과 설명은 비어있지 않아야 함
  - 상품명은 삭제되지 않은 상품과 중복되면 안 됨

- 상품 등록/수정 시의 트랜잭션 문제가 있을 수 있다
  - 상품명을 검색해서 중복이 없음을 확인했는데, 이후 insert 쿼리가 나가기 전에 다른 사용자가 동일한 상품명의 상품을 먼저 INSERT하면 중복이 발생가능
  - 등록하거나 수정할 때, 동시에 두 사용자가 동일한 상품명으로 INSERT/UPDATE하면 중복이 발생할 수 있음
  - 상품명을 조회하고 레코드가 있으면 읽기 lock을 건 후에 INSERT/UPDATE한 후 lock 해제?
      - 이 경우에는 기존에 존재하지 않는 상품명을 동시에 INSERT하는것은 막지 못함
      - 퍼포먼스 문제도 클 것으로 예상됨
  - 이름에 UK를 걸기? 이게 제일 좋은 방법인 것 같은데, 그러면 UK가 충돌했을 때 정확한 에러 메시지를 리턴할 수 있나?
  - MySQL Named Lock? 상품명에 대한 네임드 락을 획득하여 INSERT/UPDATE후 해제?
      - 그런데 Named Lock의 문자열의 길이가 최대 60자로 제한됨. Hashing등을 통해서 문자열의 길이를 줄일 수는 있지만 해시값 충돌때문에 고유함을 보장할 수 없음



- 상품 검색

| variable | description |
|----------|-------------|
| productName | 상품명 |
| userName | 사용자 ID |
| startDateTime | 등록일 기준 시작 |
| endDateTime | 등록일 기준 종료 |
- startDateTime <= createdAt <= endDateTime
   - 두 값 중 하나만 입력하면 안됨 (둘다입력해야함)

### 경매
`/auctions` 

| method | path                   | description |
|--------|------------------------|-------------|
| POST   | /auctions              | 경매 등록       |
| GET    | /auctions              | 경매 목록 조회    |
| GET    | /auctions/{auction-id} | 경매 기본 정보 조회 |
| PUT    | /auctions/{auction-id} | 경매 정보 수정    |
| DELETE | /auctions/{auction-id} | 경매 삭제       |
- 기본 정보에는 경매 시작/종료 시간, 상품의 id, 경매 시작 가격, 최소 단위, 경매 상태 등이 포함
  - auction table의 정보
- 경매 페이지에는 경매의 기본정보와 현대 최대 입찰가와 입찰자의 정보, 상품의 정보가 출력되야 하고, 이는 별개의 api로 제공
- 입찰과 관련된 api는 `/auctions/{auction-id}/bids` directory 하위에 구성

#### 상세 정보
| method | path                               | description       |
|--------|------------------------------------|-------------------|
| GET    | /auctions/{auction-id}/bids        | 입찰 로그 조회          |
| GET    | /auctions/{auction-id}/bids/latest | 현재 최대 입찰가와 입찰자 조회 |

- 최대 입찰가와 입찰자가 반드시 최신의 기록은 아니지만 (fail한 것도 모두 기록하므로), 직관적으로 표현하기 위해 latest라고 표현
- 전체 입찰 로그 조회에서는, 실패한 로그는 출력하지 않도록 함

#### 입찰
| method | path                                                                        | description       |
|--------|-----------------------------------------------------------------------------|-------------------|
| POST   | /auctions/{auction-id}/bids                                                 | 입찰하기              |
| POST   | ~~/auctions/{auction-id}/bids/max~~  OR <br>/auctions/{auction-id}/bids-max | 최고입찰가 설정하기        |
| GET    | /auctions/{auction-id}/users/{user-id}/bids                                 | user-id의 입찰 로그 확인 |

- DELETE는 사용자에겐 불가능하게
  - DELETE할 때 최고입찰가의 존재 때문에 delete 로직을 구성해야 함 추후 구현필요
- 다른 사용자의 id는 비공개이므로 일반 사용자는 다른 사람의 입찰로그를 확인할 수 없음
- 자신의 입찰로그를 확인할 때에도 {user-id}를 사용하는 URI를 쓰고, authentication을 통해 확인하는 것이 좋을 것 같음
  - 자동입찰도 같이 확인할 수 있도록
  - 사용자의 입찰 로그를 확인할 때에는, fail한 기록도 모두 출력하도록 함
- 최고입찰가를 삽입하는 URI는 어떻게?
  - `bid-max`가 `bid`의 하위 객체가 아니고 별도의 테이블을 사용하므로 `bids` 컨트롤 대신 `bids-max` 컨트롤러를 사용?

### 사용자 알람
`/alarms` 

| method | path                    | description         |
|--------|-------------------------|---------------------|
| GET    | /alarms                 | 전체 알람 목록 조회         |
| GET    | /alarms/new             | 새로운 알람 목록 조회        |
| GET    | /alarms/{alarm-id}      | 알람 상세 조회            |
| PATCH  | /alarms/{alarm-id}/read | 알람 읽음 처리 (읽은 시간 기록) |

- 알람 상세 조회를 할 때에 읽음 처리를 진행할 것인가?
  - GET을 호출하는 것이 반드시 사용자가 아닐 수도 있으니 따로 호출하는 것이 좋을 것 같다
  - PATCH method를 사용하는 것이 제일 좋을듯함

### 정해야 할 것
- List 조회 시, RESTful 하려면 GET method를 쓰는게 맞는데, pagination을 위해서는 query string OR POST?
  - 외부 API를 사용했을 때는 query string을 사용하는 곳도 있고, 검색 조건이 복잡한 경우에는 POST를 사용하여 body로 받는 경우도 있었음
  - 검색 조건이 복잡하지 않으므로 query string으로 받음
  - 또한 Rest API에서 filtering은 query string으로 하는 것이 일반적이라고 함
  - `/list?page=1&size=10&name=상품명`
- pagination의 경우, 그냥 page/size를 받아 limit/offset으로 하면 멱등성이 깨질 수 있음 (조회 도중 데이터 개수 변경시)
  - cursor 방식을 사용하는 것이 필요
