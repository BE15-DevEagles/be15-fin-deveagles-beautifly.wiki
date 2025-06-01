```mermaid
flowchart TD
  %% ───────────── 1. 고객 유입 및 예약 ─────────────
  subgraph A [고객 유입 및 예약]
    direction LR
    Online[온라인 채널]
    Phone[전화·방문]
    Slot{시술 슬롯 여유?}
    SaveRes[예약 생성]
    Calendar[캘린더 반영]
    ConfirmMsg[예약 확인 및 결제 안내 발송]
    Waitlist[대기 리스트]
    Online --> Slot
    Phone  --> Slot
    Slot -- 예 --> SaveRes --> Calendar --> ConfirmMsg
    Slot -- 아니오 --> Waitlist
  end

  %% ─────── 2. 사전 준비 및 고객 관리 ───────
  subgraph B [사전 준비 및 고객 관리]
    UpdateCard[고객 카드 업데이트]
    DdayMsg[시술 전 알림]
    IsNew{신규 고객?}
    Offer[멤버십 추천·쿠폰 제공]
    ConfirmMsg --> UpdateCard --> DdayMsg
    UpdateCard --> IsNew
    IsNew -- 예 --> Offer
  end

  %% ───────── 3. 현장 서비스 및 POS ─────────
  subgraph C [현장 서비스 및 POS]
    CheckIn[체크인]
    SelectSvc[시술·상품 선택]
    Sale[매출 등록]
    DeductPoints[선불·포인트 차감]
    DeductInv[재고 차감]
    Receipt[영수증 출력]
    CheckIn --> SelectSvc --> Sale
    Sale --> DeductPoints
    Sale --> DeductInv
    Sale --> Receipt
  end

  %% ──────── 4. 사후 메시지 및 만족도 ────────
  subgraph D [사후 메시지 및 만족도]
    ReviewReq[리뷰 요청 발송]
    TagUpdate[고객 태그·등급 업데이트]
    Receipt --> ReviewReq --> TagUpdate
  end

  %% ───────────── 5. 재고 및 매입 ─────────────
  subgraph E [재고 및 매입]
    StockDash[현재고 대시보드]
    LowStock{안전재고 미만?}
    Reorder[발주서 생성]
    DeductInv --> StockDash --> LowStock
    LowStock -- 예 --> Reorder
  end

  %% ───────────── 6. 회계 및 분석 ─────────────
  subgraph F [회계 및 분석]
    Aggregate[매출 집계]
    Incentive[직원 인센티브]
    KPI[KPI 대시보드]
    Sale --> Aggregate --> KPI
    Sale --> Incentive
    DeductPoints --> KPI
    StockDash --> KPI
  end

  %% ──────────── 7. 경영 의사결정 ────────────
  subgraph G [경영 의사결정]
    Decide{데이터 기반 의사결정}
    Campaign[마케팅 캠페인]
    ScheduleAdj[근무 스케줄 조정]
    ImproveService[서비스·메뉴 개선]
    KPI --> Decide
    Decide --> Campaign --> ConfirmMsg
    Decide --> ScheduleAdj --> Calendar
    Decide --> ImproveService --> SelectSvc
  end

  %% ─────────── 8. 지원 모듈(공통) ───────────
  subgraph H [지원 모듈]
    DataImport[데이터 이관]
    StaffAcc[직원 계정·권한]
    MultiDevice[멀티 디바이스 지원]
    DataImport --> SaveRes
    StaffAcc  --> CheckIn
    MultiDevice --- Online
    MultiDevice --- Campaign
  end
```