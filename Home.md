Welcome to the Gamsayeon's Auction-Server wiki!

# 블로그 주소
https://gamsayeon.tistory.com/category/Toy%20Project/Auction-Server

# 주요 이슈
## 1. [Auction 서버 프로젝트 JPA 적용하기](https://gamsayeon.tistory.com/52)
## 2. [RabbitMQ와 Spring Boot로 구현하는 Auction Server](https://gamsayeon.tistory.com/54)
## 3. [Auction-Server 성능 테스트: 응답 시간 최적화 방법](https://gamsayeon.tistory.com/65)
## 4. [경매 서버 성능 최적화: 경매 서버의 Elasticsearch 도입](https://gamsayeon.tistory.com/56)
## 5. [Auction-Server에 Docker 적용하기: 개발과 배포의 효율적인 관리](https://gamsayeon.tistory.com/64)

***

# 코드 컨벤션
|ID|규칙|예시|
|------|---|---|
|클래스|PascalCase|public class UserController {}|
|인터페이스|PascalCase|public interface UserService {}|
|패키지 명|LowerCase|package com.ccommit.auction_server.controller;|
|열거형|PascalCase|public enum UserType {}|
|메소드|CamelCase|public ResponseEntity<CommonResponse<UserDTO>> registerUser() {}|
|프로퍼티|LowerCase|spring.profiles.active=dev|
|전역변수|CamelCase|private final UserMapper userMapper;|
|지역변수|CamelCase|private Long id;|
|상수|UpperCase, SnakeCase|private String TEST_USER_ID;|

***
1. K&R 스타일로 중괄호 선언한다. 줄 마지막에 '{'를 사용하고 블럭을 종료할 때는 새줄을 삽입하고 '}'를 사용하여 종료한다.
단, 중괄호가 문장을 종료하거나 메소드, 생성자 또는 명명된 클래스의 본문을 종료할 때만 닫는 중괄호 뒤에 줄 바꿈합니다.( if-else 문, switch 문 여러개의 case문 )

ex)
``` java
if (resultProduct.getProductStatus() != ProductStatus.PRODUCT_REGISTRATION) {
    logger.warn("해당 상품은 경매가 시작되어 삭제가 불가능합니다.");
    throw new UpdateFailedException("PRODUCT_UPDATE_FAILED_BY_STATUS", resultProduct.getProductStatus());
} else if (saleId == resultProduct.getSaleId()) {
    this.deleteProductImage(productId);
    if (productRepository.deleteByProductId(productId) == DELETE_FAIL) {
        logger.warn("상품을 삭제 하지 못했습니다.");
        throw new DeleteFailedException("PRODUCT_DELETE_FAILED", productId);
    } else {
        logger.info("상품을 삭제 했습니다.");
    }
} else {
    logger.warn("권한이 없습니다.");
    throw new UserAccessDeniedException("COMMON_ACCESS_DENIED", saleId);
}
```
2. 하나의 파일에 여러개의 다른 구조(기능, 등등)가 들어갈 경우 각각의 구조는 공백이나 주석을 통해서 구역이 구분되야 한다.

ex)
``` java
public UserDTO registerUser(UserDTO userDTO) {
...
}

public UserDTO loginUser(UserDTO userDTO, HttpSession session) {
...
}
```