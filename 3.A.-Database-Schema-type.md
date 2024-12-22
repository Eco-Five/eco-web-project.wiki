# Database Schema Date Type

### 1. `member` 테이블
| 속성명            | 데이터타입        | 설명                           |
|-------------------|-------------------|--------------------------------|
| `id`              | BIGINT UNSIGNED  | 회원 ID (Primary Key)          |
| `name`            | VARCHAR(100)     | 회원 이름                      |
| `email`           | VARCHAR(255)     | 이메일 (Unique)                |
| `password`        | VARCHAR(255)     | 비밀번호 (암호화 저장)         |
| `phone`           | VARCHAR(15)      | 전화번호                       |
| `subscription_id` | BIGINT UNSIGNED  | 구독 ID (Foreign Key)          |
| `eco_point`       | INT UNSIGNED     | 에코 포인트                    |
| `image_url`       | VARCHAR(2083)    | 프로필 이미지 URL              |

---

### 2. `product` 테이블
| 속성명            | 데이터타입        | 설명                           |
|-------------------|-------------------|--------------------------------|
| `id`              | BIGINT UNSIGNED  | 제품 ID (Primary Key)          |
| `name`            | VARCHAR(100)     | 제품 이름                      |
| `description`     | TEXT             | 제품 설명                      |
| `price`           | DECIMAL(10, 2)   | 제품 가격                      |
| `type_id`         | TINYINT UNSIGNED | 제품 유형 ID (Foreign Key)     |

---

### 3. `product_type` 테이블
| 속성명            | 데이터타입        | 설명                           |
|-------------------|-------------------|--------------------------------|
| `id`              | TINYINT UNSIGNED | 제품 유형 ID (Primary Key)     |
| `name`            | VARCHAR(50)      | 유형 이름                      |

---

### 4. `payment` 테이블
| 속성명            | 데이터타입        | 설명                           |
|-------------------|-------------------|--------------------------------|
| `id`              | BIGINT UNSIGNED  | 결제 ID (Primary Key)          |
| `type_id`         | TINYINT UNSIGNED | 결제 유형 ID (Foreign Key)     |
| `subscription_id` | BIGINT UNSIGNED  | 구독 ID (Foreign Key)          |
| `member_id`       | BIGINT UNSIGNED  | 회원 ID (Foreign Key)          |
| `token`           | VARCHAR(255)     | 결제 인증 토큰                 |
| `date`            | DATETIME         | 결제 일자                      |
| `start_date`      | DATE             | 구독 시작일                    |
| `end_date`        | DATE             | 구독 종료일                    |
| `status_id`       | TINYINT UNSIGNED | 결제 상태 ID (Foreign Key)     |

---

### 5. `eco_bag` 테이블
| 속성명            | 데이터타입        | 설명                           |
|-------------------|-------------------|--------------------------------|
| `member_id`       | BIGINT UNSIGNED  | 회원 ID (Foreign Key)          |
| `product_id`      | BIGINT UNSIGNED  | 제품 ID (Foreign Key)          |
| `created_at`      | DATETIME         | 추가된 날짜                    |

---

### 6. `notice`, `inquiry`, `board` 테이블 (공통 컬럼 포함)
| 속성명            | 데이터타입        | 설명                           |
|-------------------|-------------------|--------------------------------|
| `id`              | BIGINT UNSIGNED  | 콘텐츠 ID (Primary Key)        |
| `type_id`         | TINYINT UNSIGNED | 콘텐츠 유형 ID (Foreign Key)   |
| `member_id`       | BIGINT UNSIGNED  | 작성자 회원 ID (Foreign Key)   |
| `title`           | VARCHAR(255)     | 제목                           |
| `content`         | TEXT             | 내용                           |
| `image_url`       | VARCHAR(2083)    | 이미지 URL                    |
| `created_at`      | DATETIME         | 작성 일자                      |

---

### 7. `subscription` 테이블
| 속성명            | 데이터타입        | 설명                           |
|-------------------|-------------------|--------------------------------|
| `id`              | BIGINT UNSIGNED  | 구독 ID (Primary Key)          |
| `name`            | VARCHAR(100)     | 구독 이름                      |
| `price`           | DECIMAL(10, 2)   | 구독 가격                      |

---

### 8. `content_type` 테이블
| 속성명            | 데이터타입        | 설명                           |
|-------------------|-------------------|--------------------------------|
| `id`              | TINYINT UNSIGNED | 콘텐츠 유형 ID (Primary Key)   |
| `category_id`     | TINYINT UNSIGNED | 카테고리 ID                    |
| `name`            | VARCHAR(50)      | 콘텐츠 유형 이름                |

---

### 9. `board_view` 및 `notice_view` 테이블
| 속성명            | 데이터타입        | 설명                           |
|-------------------|-------------------|--------------------------------|
| `member_id`       | BIGINT UNSIGNED  | 회원 ID (Foreign Key)          |
| `board_id`        | BIGINT UNSIGNED  | 게시글 ID (Foreign Key)        |
| `view_date`       | DATETIME         | 조회 일자                      |
| `like_cnt`        | INT UNSIGNED     | 좋아요 개수                    |

---
