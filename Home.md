
## 목차
[1. 목표와 기능](#1-목표와-기능)
[2. 개발 기간](#2-개발-기간)
[3. 팀원 소개](#3-팀원-소개)
...

## 1. 목표와 기능
...
## 2. 개발 기간
...



erDiagram
          CUSTOMER }|..|{ DELIVERY-ADDRESS : has
          CUSTOMER ||--o{ ORDER : places
          CUSTOMER ||--o{ INVOICE : "liable for"
          DELIVERY-ADDRESS ||--o{ ORDER : receives
          INVOICE ||--|{ ORDER : covers
          ORDER ||--|{ ORDER-ITEM : includes
          PRODUCT-CATEGORY ||--|{ PRODUCT : contains
          PRODUCT ||--o{ ORDER-ITEM : "ordered in"