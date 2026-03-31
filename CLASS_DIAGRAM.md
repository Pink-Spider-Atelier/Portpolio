# Rome KCredit Online - Class Diagram

## 1. 전체 시스템 흐름 (End-to-End Flow)

```mermaid
flowchart LR
    RabbitMQ["RabbitMQ"]
    Consumer["KCreditLedgerConsumer"]
    Async["KCreditAsyncService"]
    Processor["TelegramProcessor"]
    Facade["FacadeService"]
    Online["AbstractOnlineService"]
    TCP["TcpClient"]
    KCredit["KCredit TCP Server"]
    Listener["TelegramArchiveListener"]
    DB["DB (TransmissionLog, ErrorLog, TelegramArchive)"]

    RabbitMQ -->|message| Consumer
    Consumer -->|processAsync| Async
    Async -->|dispatch| Processor
    Processor -->|delegate| Facade
    Facade -->|sendReport| Online
    Online -->|sendAndReceive| TCP
    TCP -->|NIO TCP| KCredit
    Online -->|publishEvent| Listener
    Listener -->|save| DB
    Facade -->|save| DB
```

---

## 2. Strategy Pattern - TelegramProcessor (메시지 라우팅)

```mermaid
classDiagram
    class TelegramProcessor {
        <<interface>>
        +getSupportedType() TelegramType
        +process(KCreditLedgerMessage message) void
    }

    class KCreditAsyncService {
        -Map~TelegramType, TelegramProcessor~ processors
        +KCreditAsyncService(List~TelegramProcessor~ processorList)
        +processAsync(KCreditLedgerMessage, Channel, long) void
    }

    class KCreditLedgerConsumer {
        -KCreditAsyncService asyncService
        +consume(KCreditLedgerMessage, Channel, long) void
    }

    class TelegramType {
        <<enum>>
        LOAN
        LOAN_CORRECTION
        DELINQUENCY
        DELINQUENCY_CORRECTION
        REHABILITATION
    }

    class KCreditLedgerMessage {
        +loanTicketId: String
        +telegramType: TelegramType
        +divisionCode: String
    }

    class LoanTelegramProcessor {
        -LoanReportFacadeService facadeService
        +getSupportedType() TelegramType
        +process(KCreditLedgerMessage) void
    }

    class LoanCorrectionTelegramProcessor {
        -LoanCorrectionReportFacadeService facadeService
        +getSupportedType() TelegramType
        +process(KCreditLedgerMessage) void
    }

    class DelinquencyTelegramProcessor {
        -DelinquencyReportFacadeService facadeService
        +getSupportedType() TelegramType
        +process(KCreditLedgerMessage) void
    }

    class DelinquencyCorrectionTelegramProcessor {
        -DelinquencyCorrectionReportFacadeService facadeService
        +getSupportedType() TelegramType
        +process(KCreditLedgerMessage) void
    }

    class RehabilitationTelegramProcessor {
        -RehabilitationReportFacadeService facadeService
        +getSupportedType() TelegramType
        +process(KCreditLedgerMessage) void
    }

    TelegramProcessor <|.. LoanTelegramProcessor
    TelegramProcessor <|.. LoanCorrectionTelegramProcessor
    TelegramProcessor <|.. DelinquencyTelegramProcessor
    TelegramProcessor <|.. DelinquencyCorrectionTelegramProcessor
    TelegramProcessor <|.. RehabilitationTelegramProcessor

    KCreditAsyncService --> TelegramProcessor : dispatches via Map
    KCreditLedgerConsumer --> KCreditAsyncService : delegates
    KCreditAsyncService ..> TelegramType : key
    KCreditAsyncService ..> KCreditLedgerMessage : processes
```

---

## 3. Template Method Pattern - AbstractOnlineService (TCP 통신)

```mermaid
classDiagram
    class AbstractOnlineService~REQ, RES, DR, MSG~ {
        <<abstract>>
        #KCreditProperties properties
        #TcpClient tcpClient
        #ApplicationEventPublisher eventPublisher
        +sendReport(REQ request) RES
        +sendReportDirect(DR dataRecord) RES
        +sendReportBatch(List~REQ~ requests) List~RES~
        +generatePreview(REQ request) String
        #getMessageLength()* int
        #getServiceName()* String
        #toDataRecord(REQ request)* DR
        #createRequestMessage(DR, String, String, String, String)* MSG
        #parseResponseMessage(byte[])* MSG
        #checkSuccess(MSG)* boolean
        #createSuccessResponse(String, MSG)* RES
        #createFailureResponse(String, MSG)* RES
        #createExceptionResponse(String)* RES
        #createSendException(String, IOException)* RuntimeException
        #isResponseSuccessful(RES)* boolean
    }

    class OnlineLoanInfoService {
        -MESSAGE_LENGTH = 402
        +reportLoanInfo(LoanOnlineRequest) LoanOnlineResponse
        +reportLoanInfoBatch(List~LoanOnlineRequest~) List~LoanOnlineResponse~
        +reportLoanInfoDirect(LoanOnlineDataRecord) LoanOnlineResponse
        +previewMessage(LoanOnlineRequest) String
    }

    class DelinquencyOnlineService {
        +reportDelinquencyInfo(DelinquencyOnlineRequest) DelinquencyOnlineResponse
    }

    class RehabilitationOnlineService {
        +reportRehabilitationInfo(RehabilitationOnlineRequest) RehabilitationOnlineResponse
    }

    class LoanCorrectionService {
        -MESSAGE_LENGTH = 342
        +reportLoanCorrection(LoanCorrectionRequest) LoanCorrectionResponse
    }

    class DelinquencyCorrectionService {
        +reportDelinquencyCorrection(DelinquencyCorrectionRequest) DelinquencyCorrectionResponse
    }

    class TcpClient {
        -KCreditProperties properties
        -StringRedisTemplate stringRedisTemplate
        +sendAndReceive(byte[], int) byte[]
        +generateMessageNumber() String
        +testConnection() boolean
    }

    AbstractOnlineService <|-- OnlineLoanInfoService
    AbstractOnlineService <|-- DelinquencyOnlineService
    AbstractOnlineService <|-- RehabilitationOnlineService
    AbstractOnlineService <|-- LoanCorrectionService
    AbstractOnlineService <|-- DelinquencyCorrectionService
    AbstractOnlineService --> TcpClient : uses
```

---

## 4. Observer Pattern - TelegramArchiveListener (전문 원본 저장)

```mermaid
classDiagram
    class AbstractOnlineService~REQ, RES, DR, MSG~ {
        <<abstract>>
        #eventPublisher: ApplicationEventPublisher
        +sendReport(REQ) RES
    }

    class TelegramTransmittedEvent {
        <<record>>
        +messageNumber: String
        +serviceName: String
        +requestBytes: byte[]
        +responseBytes: byte[]
    }

    class TelegramArchiveListener {
        -telegramRequestRepository: KCreditReportTelegramRequestRepository
        -telegramResponseRepository: KCreditReportTelegramResponseRepository
        +onTelegramTransmitted(TelegramTransmittedEvent) void
        -saveRequest(TelegramTransmittedEvent) void
        -saveResponse(TelegramTransmittedEvent) void
    }

    class KCreditReportTelegramRequest {
        <<entity>>
        -id: Long
        -institutionMessageNumber: String
        -serviceName: String
        -messageLength: int
        -rawMessage: byte[]
        -createdDate: LocalDateTime
    }

    class KCreditReportTelegramResponse {
        <<entity>>
        -id: Long
        -institutionMessageNumber: String
        -serviceName: String
        -messageLength: int
        -rawMessage: byte[]
        -responseCode: String
        -createdDate: LocalDateTime
    }

    AbstractOnlineService ..> TelegramTransmittedEvent : publishes
    TelegramArchiveListener ..> TelegramTransmittedEvent : @EventListener
    TelegramArchiveListener --> KCreditReportTelegramRequest : saves
    TelegramArchiveListener --> KCreditReportTelegramResponse : saves
```

---

## 5. FacadeService - 집중 vs 정정

```mermaid
classDiagram
    class LoanReportFacadeService {
        <<@ConditionalOnBean>>
        -LoanQueryService queryService
        -LoanOnlineRequestMapper mapper
        -OnlineLoanInfoService onlineService
        -KCreditReportTransmissionLogRepository transmissionLogRepo
        -KCreditErrorLogService errorLogService
        +reportLoan(String, LoanDivisionCode) LoanOnlineResponse
        +reportNewLoan(String) LoanOnlineResponse
        +reportLoanChange(String) LoanOnlineResponse
        +reportNewLoans(LocalDate, LocalDate) List~LoanOnlineResponse~
        +previewMessage(String, LoanDivisionCode) String
    }

    class DelinquencyReportFacadeService {
        <<@ConditionalOnBean>>
        -DelinquencyQueryService queryService
        -DelinquencyOnlineRequestMapper mapper
        -DelinquencyOnlineService onlineService
        -KCreditReportTransmissionLogRepository transmissionLogRepo
        -KCreditErrorLogService errorLogService
        +reportDelinquency(String, DelinquencyDivisionCode) DelinquencyOnlineResponse
    }

    class RehabilitationReportFacadeService {
        <<@ConditionalOnBean>>
        -RehabilitationQueryService queryService
        -RehabilitationOnlineRequestMapper mapper
        -RehabilitationOnlineService onlineService
        -KCreditReportTransmissionLogRepository transmissionLogRepo
        +reportRehabilitation(String, RehabilitationProcessCode) RehabilitationOnlineResponse
    }

    class LoanCorrectionReportFacadeService {
        -KCreditReportErrorLogRepository errorLogRepo
        -LoanCorrectionService correctionService
        -KCreditReportTransmissionLogRepository transmissionLogRepo
        -KCreditErrorLogService errorLogService
        +reportLoanCorrection(String, LoanCorrectionDivisionCode) LoanCorrectionResponse
    }

    class DelinquencyCorrectionReportFacadeService {
        -KCreditReportErrorLogRepository errorLogRepo
        -DelinquencyCorrectionService correctionService
        -KCreditReportTransmissionLogRepository transmissionLogRepo
        -KCreditErrorLogService errorLogService
        +reportDelinquencyCorrection(String, DelinquencyCorrectionDivisionCode) DelinquencyCorrectionResponse
    }

    class KCreditErrorLogService {
        +saveErrorLog(...) KCreditReportErrorLog
        +saveLoanSnapshot(KCreditReportErrorLog, LoanOnlineRequest) void
        +saveDelinquencySnapshot(KCreditReportErrorLog, DelinquencyOnlineRequest) void
    }

    LoanReportFacadeService --> OnlineLoanInfoService
    LoanReportFacadeService --> LoanOnlineRequestMapper
    LoanReportFacadeService --> KCreditErrorLogService

    DelinquencyReportFacadeService --> DelinquencyOnlineService
    DelinquencyReportFacadeService --> DelinquencyOnlineRequestMapper

    RehabilitationReportFacadeService --> RehabilitationOnlineService
    RehabilitationReportFacadeService --> RehabilitationOnlineRequestMapper

    LoanCorrectionReportFacadeService --> LoanCorrectionService
    LoanCorrectionReportFacadeService --> KCreditErrorLogService

    DelinquencyCorrectionReportFacadeService --> DelinquencyCorrectionService
    DelinquencyCorrectionReportFacadeService --> KCreditErrorLogService

    note for LoanReportFacadeService "집중: DB 조회 → 매핑 → 전송\n실패 시 ErrorLog + Snapshot 저장"
    note for LoanCorrectionReportFacadeService "정정: ErrorLog(PENDING) 조회\n→ Snapshot 복원 → 전송\n→ CorrectionHistory 저장"
    note for RehabilitationReportFacadeService "집중 전용 (정정 흐름 없음)\nErrorLog 미저장"
```

---

## 6. Domain - OnlineRecord / AbstractOnlineMessage (전문 메시지 구조)

```mermaid
classDiagram
    class OnlineRecord {
        <<interface>>
        +CHARSET: Charset = EUC-KR
        +toRecordString() String
        +getRecordLength() int
    }

    class OnlineErrorBits {
        <<interface>>
        +hasError() boolean
        +toRecordString() String
        +getErrorFieldNames() List~String~
    }

    class AbstractOnlineMessage~D extends OnlineRecord~ {
        <<interface>>
        +getHeader() CommonHeader
        +getDataRecord() D
        +getTotalLength() int
        +toRecordString() String
        +toBytes() byte[]
        +getResponseCode() String
        +isSuccess() boolean
    }

    class CommonHeader {
        <<OnlineRecord>>
        +RECORD_LENGTH = 94
        -transactionCode: String
        -messageLength: int
        -representativeInstitutionCode: String
        -messageTypeCode: String
        -businessTypeCode: String
        -responseCode: String
        -branchCode: String
        -institutionMessageNumber: String
        -institutionTransmissionTime: String
        +toRecordString() String
        +parseFromBytes(byte[]) CommonHeader$
        +createRequest(...) CommonHeader$
        +createCorrectionRequest(...) CommonHeader$
        +isSuccess() boolean
    }

    class LoanOnlineDataRecord {
        +RECORD_LENGTH = 308
        -divisionCode: String
        -registrationCode: String
        -residentRegistrationNumber: String
        -name: String
        -branchCode: String
        -loanOriginationDate: String
        -amountInThousands: long
        -accountNumber: String
        -errorBits: LoanOnlineErrorBits
        +toRecordString() String
        +parseFromBytes(byte[], int) LoanOnlineDataRecord$
    }

    class LoanOnlineMessage {
        +TOTAL_LENGTH = 402
        -header: CommonHeader
        -dataRecord: LoanOnlineDataRecord
        +createRequest(...) LoanOnlineMessage$
        +parseFromBytes(byte[]) LoanOnlineMessage$
    }

    class DelinquencyOnlineDataRecord {
        +RECORD_LENGTH: int
        -divisionCode: String
        -registrationCode: String
        +toRecordString() String
        +parseFromBytes(byte[], int) DelinquencyOnlineDataRecord$
    }

    class DelinquencyOnlineMessage {
        -header: CommonHeader
        -dataRecord: DelinquencyOnlineDataRecord
    }

    class LoanCorrectionDataRecord {
        +RECORD_LENGTH = 248
        -divisionCode: String
        -oldResidentRegistrationNumber: String
        -newResidentRegistrationNumber: String
        -oldBranchCode: String
        -newBranchCode: String
        -remarkCode: String
        -errorBits: LoanCorrectionErrorBits
        +toRecordString() String
    }

    class LoanCorrectionMessage {
        +TOTAL_LENGTH = 342
        -header: CommonHeader
        -dataRecord: LoanCorrectionDataRecord
    }

    class RehabilitationOnlineDataRecord {
        +RECORD_LENGTH: int
        -processCode: String
        -registrationCode: String
        +toRecordString() String
    }

    class RehabilitationOnlineMessage {
        -header: CommonHeader
        -dataRecord: RehabilitationOnlineDataRecord
    }

    class DelinquencyCorrectionDataRecord {
        +RECORD_LENGTH: int
        -divisionCode: String
        +toRecordString() String
    }

    class DelinquencyCorrectionMessage {
        -header: CommonHeader
        -dataRecord: DelinquencyCorrectionDataRecord
    }

    OnlineRecord <|.. CommonHeader
    OnlineRecord <|.. LoanOnlineDataRecord
    OnlineRecord <|.. DelinquencyOnlineDataRecord
    OnlineRecord <|.. LoanCorrectionDataRecord
    OnlineRecord <|.. RehabilitationOnlineDataRecord
    OnlineRecord <|.. DelinquencyCorrectionDataRecord

    AbstractOnlineMessage <|.. LoanOnlineMessage
    AbstractOnlineMessage <|.. DelinquencyOnlineMessage
    AbstractOnlineMessage <|.. LoanCorrectionMessage
    AbstractOnlineMessage <|.. RehabilitationOnlineMessage
    AbstractOnlineMessage <|.. DelinquencyCorrectionMessage

    LoanOnlineMessage --> CommonHeader
    LoanOnlineMessage --> LoanOnlineDataRecord
    DelinquencyOnlineMessage --> CommonHeader
    DelinquencyOnlineMessage --> DelinquencyOnlineDataRecord
    LoanCorrectionMessage --> CommonHeader
    LoanCorrectionMessage --> LoanCorrectionDataRecord
    RehabilitationOnlineMessage --> CommonHeader
    RehabilitationOnlineMessage --> RehabilitationOnlineDataRecord
    DelinquencyCorrectionMessage --> CommonHeader
    DelinquencyCorrectionMessage --> DelinquencyCorrectionDataRecord

    LoanOnlineDataRecord --> LoanOnlineErrorBits
    LoanCorrectionDataRecord --> LoanCorrectionErrorBits
    DelinquencyOnlineDataRecord --> DelinquencyOnlineErrorBits
    DelinquencyCorrectionDataRecord --> DelinquencyCorrectionErrorBits
    RehabilitationOnlineDataRecord --> RehabilitationOnlineErrorBits

    OnlineErrorBits <|.. LoanOnlineErrorBits
    OnlineErrorBits <|.. LoanCorrectionErrorBits
    OnlineErrorBits <|.. DelinquencyOnlineErrorBits
    OnlineErrorBits <|.. DelinquencyCorrectionErrorBits
    OnlineErrorBits <|.. RehabilitationOnlineErrorBits
```

---

## 7. Domain - Request / Response / Mapper

```mermaid
classDiagram
    class LoanOnlineRequest {
        <<@Builder>>
        -divisionCode: LoanDivisionCode
        -registrationCode: LoanRegistrationCode
        -residentRegistrationNumber: String
        -name: String
        -branchCode: String
        -loanOriginationDate: LocalDate
        -amountInWon: Long
        -accountNumber: String
        -loanRate: BigDecimal
        -repaymentMethod: RepaymentMethodCode
        -maturityDate: LocalDate
    }

    class LoanOnlineResponse {
        <<@Builder>>
        -success: boolean
        -responseCode: String
        -responseMessage: String
        -institutionMessageNumber: String
        -creditInfoCenterMessageNumber: String
        -errorBits: LoanOnlineErrorBits
        +success(String, String) LoanOnlineResponse$
        +failure(String, String, LoanOnlineErrorBits) LoanOnlineResponse$
    }

    class LoanOnlineRequestMapper {
        <<@Component>>
        -KCreditProperties properties
        +toRequest(LoanInfoForReport, LoanDivisionCode) LoanOnlineRequest
    }

    class LoanInfoForReport {
        <<DTO - from QueryService>>
        +loanTicketId: String
        +memberId: String
        +residentRegistrationNumber: String
        +name: String
        +loanAmount: Long
        +remainedPrincipal: Long
        +interestRate: BigDecimal
    }

    class LoanCorrectionRequest {
        <<@Builder>>
        -divisionCode: LoanCorrectionDivisionCode
        -oldResidentRegistrationNumber: String
        -newResidentRegistrationNumber: String
        -oldBranchCode: String
        -newBranchCode: String
        -newAmountInWon: Long
        +forCorrection(...)$ LoanCorrectionRequest
        +forErroneousDeletion(...)$ LoanCorrectionRequest
        +forContractWithdrawalDeletion(...)$ LoanCorrectionRequest
    }

    class LoanCorrectionResponse {
        <<@Builder>>
        -success: boolean
        -responseCode: String
        -errorBits: LoanCorrectionErrorBits
    }

    LoanOnlineRequestMapper --> LoanOnlineRequest : creates
    LoanOnlineRequestMapper ..> LoanInfoForReport : reads
    LoanOnlineRequest ..> LoanOnlineDataRecord : toDataRecord()
    OnlineLoanInfoService ..> LoanOnlineRequest : input
    OnlineLoanInfoService ..> LoanOnlineResponse : output
    LoanCorrectionService ..> LoanCorrectionRequest : input
    LoanCorrectionService ..> LoanCorrectionResponse : output
```

---

## 8. ErrorLog 상태 머신 & 엔티티 관계

```mermaid
classDiagram
    class KCreditReportErrorLog {
        <<@Entity>>
        -id: Long
        -loanTicketId: String
        -memberId: String
        -reportType: ReportType
        -transactionType: TransactionType
        -institutionMessageNumber: String
        -transmittedDate: LocalDateTime
        -responseCode: String
        -errorBits: String
        -errorFields: String
        -correctionStatus: CorrectionStatus
        -correctionMessageNumber: String
        -correctedAt: LocalDateTime
        +markAsCorrected(String, String) void
        +markAsIgnored(String) void
        +isError() boolean
        +requiresCorrection() boolean
    }

    class KCreditLoanRequestSnapshot {
        <<@Entity>>
        -id: Long
        -errorLogId: Long
        -divisionCode: String
        -registrationCode: String
        -residentRegistrationNumber: String
        -branchCode: String
        -accountNumber: String
    }

    class KCreditDelinquencyRequestSnapshot {
        <<@Entity>>
        -id: Long
        -errorLogId: Long
        -divisionCode: String
        -registrationCode: String
    }

    class KCreditCorrectionHistory {
        <<@Entity>>
        -id: Long
        -errorLogId: Long
        -correctionType: CorrectionType
        -divisionCode: String
        -institutionMessageNumber: String
        -responseCode: String
        -success: boolean
        -correctionDate: LocalDateTime
    }

    class KCreditReportTransmissionLog {
        <<@Entity>>
        -id: Long
        -loanTicketId: String
        -memberId: String
        -reportType: ReportType
        -transactionType: TransactionType
        -transmissionResult: TransmissionResult
        -institutionMessageNumber: String
        -responseCode: String
        -errorLogId: Long
        -createdDate: LocalDateTime
    }

    class CorrectionStatus {
        <<enum>>
        PENDING
        IN_PROGRESS
        CORRECTED
        IGNORED
    }

    class TransmissionResult {
        <<enum>>
        SUCCESS
        FAILURE
        EXCEPTION
    }

    KCreditReportErrorLog "1" --> "0..1" KCreditLoanRequestSnapshot : loanSnapshot
    KCreditReportErrorLog "1" --> "0..1" KCreditDelinquencyRequestSnapshot : delinquencySnapshot
    KCreditReportErrorLog "1" --> "*" KCreditCorrectionHistory : correctionHistories
    KCreditReportErrorLog --> CorrectionStatus
    KCreditReportTransmissionLog --> TransmissionResult
```

### ErrorLog 상태 전이

```mermaid
stateDiagram-v2
    [*] --> PENDING : 전송 실패
    PENDING --> IN_PROGRESS : 정정 시도 (실패)
    PENDING --> CORRECTED : 정정 시도 (성공)
    PENDING --> IGNORED : 정정 불필요 응답코드
    IN_PROGRESS --> CORRECTED : 재시도 (성공)
    IN_PROGRESS --> IN_PROGRESS : 재시도 (실패)
    CORRECTED --> [*]
    IGNORED --> [*]
```

---

## 9. 공통 코드 Enums

```mermaid
classDiagram
    class BusinessTypeCode {
        <<enum>>
        DELINQUENCY_INFO_CONCENTRATION("220")
        REHABILITATION_INFO("223")
        LOAN_INFO_CONCENTRATION("230")
    }

    class LoanDivisionCode {
        <<enum>>
        REGISTRATION("01")
        REPAYMENT("03")
        DSR_CHANGE("05")
        DSR_CREDIT_LOAN("07")
    }

    class LoanCorrectionDivisionCode {
        <<enum>>
        CORRECTION("01")
        DELETE("03")
        CONTRACT_WITHDRAWAL_REGISTRATION("07")
        CONTRACT_WITHDRAWAL_DELETE("08")
    }

    class ReportType {
        <<enum>>
        LOAN
        DELINQUENCY
    }

    class TransactionType {
        <<enum>>
        LOAN_OCCURRENCE
        LOAN_CHANGE
        LOAN_CORRECTION
        DELINQUENCY_OCCURRENCE
        DELINQUENCY_CHANGE
        DELINQUENCY_CORRECTION
        REHABILITATION
    }

    class FieldAttribute {
        <<enum>>
        N
        AN
        A
        AH
        AHS
    }

    class KCreditResponseCode {
        <<enum>>
        SUCCESS("000")
        ... 90+ codes ...
        +isSuccess() boolean
        +isError() boolean
        +requiresRetry() boolean
    }
```

---

## 10. 패키지 구조 요약

```mermaid
classDiagram
    namespace messaging {
        class KCreditLedgerConsumer
        class KCreditAsyncService
        class TelegramProcessor
    }

    namespace online_common {
        class AbstractOnlineService
        class TelegramArchiveListener
        class TelegramTransmittedEvent
        class OnlineRecord
        class AbstractOnlineMessage
        class OnlineErrorBits
        class CommonHeader
        class TcpClient
    }

    namespace online_loan {
        class LoanTelegramProcessor
        class LoanReportFacadeService
        class OnlineLoanInfoService
        class LoanOnlineMessage
        class LoanOnlineDataRecord
        class LoanOnlineRequest
        class LoanOnlineResponse
        class LoanOnlineRequestMapper
        class LoanOnlineErrorBits
    }

    namespace online_loancorrection {
        class LoanCorrectionTelegramProcessor
        class LoanCorrectionReportFacadeService
        class LoanCorrectionService
        class LoanCorrectionMessage
        class LoanCorrectionDataRecord
        class LoanCorrectionRequest
        class LoanCorrectionResponse
        class LoanCorrectionErrorBits
    }

    namespace online_delinquency {
        class DelinquencyTelegramProcessor
        class DelinquencyReportFacadeService
        class DelinquencyOnlineService
        class DelinquencyOnlineMessage
        class DelinquencyOnlineDataRecord
        class DelinquencyOnlineRequest
        class DelinquencyOnlineResponse
        class DelinquencyOnlineErrorBits
    }

    namespace online_delinquencycorrection {
        class DelinquencyCorrectionTelegramProcessor
        class DelinquencyCorrectionReportFacadeService
        class DelinquencyCorrectionService
        class DelinquencyCorrectionMessage
        class DelinquencyCorrectionDataRecord
        class DelinquencyCorrectionRequest
        class DelinquencyCorrectionResponse
        class DelinquencyCorrectionErrorBits
    }

    namespace online_rehabilitation {
        class RehabilitationTelegramProcessor
        class RehabilitationReportFacadeService
        class RehabilitationOnlineService
        class RehabilitationOnlineMessage
        class RehabilitationOnlineDataRecord
        class RehabilitationOnlineRequest
        class RehabilitationOnlineResponse
        class RehabilitationOnlineErrorBits
    }

    namespace errorlog {
        class KCreditReportErrorLog
        class KCreditReportTransmissionLog
        class KCreditReportTelegramRequest
        class KCreditReportTelegramResponse
        class KCreditLoanRequestSnapshot
        class KCreditDelinquencyRequestSnapshot
        class KCreditCorrectionHistory
        class KCreditErrorLogService
    }
```