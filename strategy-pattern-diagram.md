# Adelaide Strategy Pattern Diagram

```mermaid
classDiagram
    direction TB

    %% ──────────────── Base Context (Facade) ────────────────
    class PartnerLoanComparisonBaseContext {
        +executeComparisonVoConvert()
        +executeComparisonVoListConvert()
        +executePreFilterFailResponse()
        +executePreFilterFailForListResponse()
        +executeBrisbaneResponseDtoToPartnersDtoConvert()
        +executeApplicationChangeDtoToEncryptPartnerConvert()
        +executePartnerApplyLoanVoToApplyLoanVoConvert()
        +executeLandingPageUrlToEncryptPartnerConvert()
    }

    %% ──────────────── Strategy Interfaces ────────────────
    class ComparisonVoConvertStrategy {
        <<interface>>
        +convertComparisonVo(Object) ComparisonVo
    }
    class ComparisonVoListConvertStrategy {
        <<interface>>
        +convertComparisonVoList(Object) List~ComparisonVo~
    }
    class PreFilterFailResponseStrategy {
        <<interface>>
        +responsePreFilterFail(ComparisonVo)
    }
    class PreFilterFailResponseForListStrategy {
        <<interface>>
        +responsePreFilterFail(List~ComparisonVo~)
    }
    class BrisbaneResponseConvertStrategy {
        <<interface>>
        +brisbaneResponseDtoToEncryptPartnerDto(BrisbaneResponseDto) Object
    }
    class AppChangeConvertStrategy {
        <<interface>>
        +applicationChangeDtoToEncryptPartner(ApplicationChangeRequestDto) Object
    }
    class ApplyLoanConvertStrategy {
        <<interface>>
        +partnerApplyLoanVoToApplyLoanVo(Object) ApplyLoanVo
    }
    class LandingPageConvertStrategy {
        <<interface>>
        +landingPageUrlToEncryptPartner(Object) String
    }

    %% ──────────────── Context → Strategy (has-a) ────────────────
    PartnerLoanComparisonBaseContext --> ComparisonVoConvertStrategy
    PartnerLoanComparisonBaseContext --> ComparisonVoListConvertStrategy
    PartnerLoanComparisonBaseContext --> PreFilterFailResponseStrategy
    PartnerLoanComparisonBaseContext --> PreFilterFailResponseForListStrategy
    PartnerLoanComparisonBaseContext --> BrisbaneResponseConvertStrategy
    PartnerLoanComparisonBaseContext --> AppChangeConvertStrategy
    PartnerLoanComparisonBaseContext --> ApplyLoanConvertStrategy
    PartnerLoanComparisonBaseContext --> LandingPageConvertStrategy

    %% ──────────────── Partner Contexts (is-a) ────────────────
    PartnerLoanComparisonBaseContext <|-- BankSaladContext
    PartnerLoanComparisonBaseContext <|-- FindaContext
    PartnerLoanComparisonBaseContext <|-- FinnqContext
    PartnerLoanComparisonBaseContext <|-- KakaoBankContext
    PartnerLoanComparisonBaseContext <|-- KakaoPayContext
    PartnerLoanComparisonBaseContext <|-- NaverFinancialContext

    %% ──────────────── 단건 그룹 Implementations ────────────────
    ComparisonVoConvertStrategy <|.. ConvertForBankSalad
    ComparisonVoConvertStrategy <|.. ConvertForFinda
    ComparisonVoConvertStrategy <|.. ConvertForFinnq

    PreFilterFailResponseStrategy <|.. PreFilterForBankSalad
    PreFilterFailResponseStrategy <|.. PreFilterForFinda
    PreFilterFailResponseStrategy <|.. PreFilterForFinnq

    %% ──────────────── 다건 그룹 Implementations ────────────────
    ComparisonVoListConvertStrategy <|.. ListConvertForKakaoBank
    ComparisonVoListConvertStrategy <|.. ListConvertForKakaoPay
    ComparisonVoListConvertStrategy <|.. ListConvertForNaver

    PreFilterFailResponseForListStrategy <|.. PreFilterListForKakaoBank
    PreFilterFailResponseForListStrategy <|.. PreFilterListForKakaoPay
    PreFilterFailResponseForListStrategy <|.. PreFilterListForNaver

    %% ──────────────── 공통 Implementations (6개 제휴사 모두) ────────────────
    BrisbaneResponseConvertStrategy <|.. BrisbaneConvertForBankSalad
    BrisbaneResponseConvertStrategy <|.. BrisbaneConvertForFinda
    BrisbaneResponseConvertStrategy <|.. BrisbaneConvertForFinnq
    BrisbaneResponseConvertStrategy <|.. BrisbaneConvertForKakaoBank
    BrisbaneResponseConvertStrategy <|.. BrisbaneConvertForKakaoPay
    BrisbaneResponseConvertStrategy <|.. BrisbaneConvertForNaver

    AppChangeConvertStrategy <|.. AppChangeForBankSalad
    AppChangeConvertStrategy <|.. AppChangeForFinda
    AppChangeConvertStrategy <|.. AppChangeForFinnq
    AppChangeConvertStrategy <|.. AppChangeForKakaoBank
    AppChangeConvertStrategy <|.. AppChangeForKakaoPay
    AppChangeConvertStrategy <|.. AppChangeForNaver

    ApplyLoanConvertStrategy <|.. ApplyLoanForBankSalad
    ApplyLoanConvertStrategy <|.. ApplyLoanForFinda
    ApplyLoanConvertStrategy <|.. ApplyLoanForFinnq
    ApplyLoanConvertStrategy <|.. ApplyLoanForKakaoBank
    ApplyLoanConvertStrategy <|.. ApplyLoanForKakaoPay
    ApplyLoanConvertStrategy <|.. ApplyLoanForNaver

    LandingPageConvertStrategy <|.. LandingPageForBankSalad

    %% ──────────────── Context → Implementation 매핑 ────────────────
    BankSaladContext ..> ConvertForBankSalad : creates
    BankSaladContext ..> PreFilterForBankSalad : injects
    BankSaladContext ..> BrisbaneConvertForBankSalad : injects
    BankSaladContext ..> AppChangeForBankSalad : creates
    BankSaladContext ..> ApplyLoanForBankSalad : creates
    BankSaladContext ..> LandingPageForBankSalad : creates

    FindaContext ..> ConvertForFinda : creates
    FindaContext ..> PreFilterForFinda : injects
    FindaContext ..> BrisbaneConvertForFinda : injects
    FindaContext ..> AppChangeForFinda : injects
    FindaContext ..> ApplyLoanForFinda : creates

    FinnqContext ..> ConvertForFinnq : creates
    FinnqContext ..> PreFilterForFinnq : injects
    FinnqContext ..> BrisbaneConvertForFinnq : injects
    FinnqContext ..> AppChangeForFinnq : creates
    FinnqContext ..> ApplyLoanForFinnq : creates

    KakaoBankContext ..> ListConvertForKakaoBank : creates
    KakaoBankContext ..> PreFilterListForKakaoBank : injects
    KakaoBankContext ..> BrisbaneConvertForKakaoBank : injects
    KakaoBankContext ..> AppChangeForKakaoBank : injects
    KakaoBankContext ..> ApplyLoanForKakaoBank : creates

    KakaoPayContext ..> ListConvertForKakaoPay : creates
    KakaoPayContext ..> PreFilterListForKakaoPay : injects
    KakaoPayContext ..> BrisbaneConvertForKakaoPay : injects
    KakaoPayContext ..> AppChangeForKakaoPay : injects
    KakaoPayContext ..> ApplyLoanForKakaoPay : creates

    NaverFinancialContext ..> ListConvertForNaver : creates
    NaverFinancialContext ..> PreFilterListForNaver : injects
    NaverFinancialContext ..> BrisbaneConvertForNaver : injects
    NaverFinancialContext ..> AppChangeForNaver : injects
    NaverFinancialContext ..> ApplyLoanForNaver : creates

    %% ──────────────── Style ────────────────
    style PartnerLoanComparisonBaseContext fill:#4A90D9,color:#fff
    style ComparisonVoConvertStrategy fill:#F5A623,color:#fff
    style ComparisonVoListConvertStrategy fill:#F5A623,color:#fff
    style PreFilterFailResponseStrategy fill:#D0021B,color:#fff
    style PreFilterFailResponseForListStrategy fill:#D0021B,color:#fff
    style BrisbaneResponseConvertStrategy fill:#7B68EE,color:#fff
    style AppChangeConvertStrategy fill:#2ECC71,color:#fff
    style ApplyLoanConvertStrategy fill:#1ABC9C,color:#fff
    style LandingPageConvertStrategy fill:#95A5A6,color:#fff
    style BankSaladContext fill:#85C1E9
    style FindaContext fill:#85C1E9
    style FinnqContext fill:#85C1E9
    style KakaoBankContext fill:#85C1E9
    style KakaoPayContext fill:#85C1E9
    style NaverFinancialContext fill:#85C1E9
```

### 범례

| 색상 | 의미 |
|---|---|
| **파랑** | BaseContext / Partner Context |
| **주황** | 요청 변환 전략 (Comparison VO Convert) |
| **빨강** | 실패 응답 전략 (PreFilter Fail Response) |
| **보라** | Brisbane 응답 변환 전략 |
| **초록** | 조건 변경 / 대출 신청 변환 전략 |
| **회색** | 랜딩 페이지 변환 전략 (BankSalad only) |

### 그룹 구분

- **단건 처리** (BankSalad, Finda, Finnq): `ComparisonVoConvertStrategy` + `PreFilterFailResponseStrategy`
- **다건 처리** (KakaoBank, KakaoPay, NaverFinancial): `ComparisonVoListConvertStrategy` + `PreFilterFailResponseForListStrategy`
- **공통** (6개 제휴사 모두): `BrisbaneResponseConvert`, `AppChangeConvert`, `ApplyLoanConvert`
- `creates` = Context 생성자에서 `new`로 초기화 (Stateless)
- `injects` = Spring `@Qualifier`로 Service에서 setter 주입 (Stateful)