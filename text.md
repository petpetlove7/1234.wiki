```mermaid
gantt
    title 분기가 포함된 프로젝트 일정
    dateFormat  YYYY-MM-DD
    section 1분기
    작업 A              :a1, 2024-11-01, 30d
    작업 B              :after a1, 20d
    작업 C              :2024-12-15, 15d

    section 2분기
    작업 D              :2024-11-01, 25d
    작업 E              :after a1  , 10d
    작업 F              :2025-01-20, 30d

    section 3분기
    작업 G              :2024-11-01, 20d
    작업 H              :after G, 15d
```