# 作業 4：UML 系統設計

專題：聲守健康 — AI 語音分析帕金森氏症居家風險評估 APP（課堂展示原型）

> **系統設計範圍說明**：本文件以「受測者 APP 端完整語音檢測與歷史趨勢追蹤」為**本期核心實作**；「臨床醫師端登入與個案基本檢視」為**團隊既有基礎模組**；「家屬遠端關懷綁定」則列為**未來擴充規劃（Phase 2）**。設計內容完整結合 **APP 前端真實操作流程**（登入 $\rightarrow$ 環境品質檢測 $\rightarrow$ 正式錄音 $\rightarrow$ 風險分級報告 $\rightarrow$ 歷史紀錄與趨勢圖）與 **後端雙軌 AI 語音分析技術管線**。

---

## 一、UML 類別圖（Class Diagram）

呈現系統核心資料實體（`User`、`VoiceRecording`、`AcousticFeatureSet`、`RiskAssessmentReport`）、後端技術處理服務（`AudioPreprocessor`、`FeatureExtractor`、`AIModelEngine`），以及既有醫師端個案綁定（`DoctorPatientLink`）與未來擴充之家屬關懷（`FamilyCareLink`）之間的屬性、方法與關聯。

```mermaid
classDiagram
    class User {
        +String userId
        +String name
        +String email
        +String role
        +login(email, password) Boolean
    }

    class VoiceRecording {
        +String recordingId
        +String userId
        +Float envNoiseDb
        +Boolean envPassed
        +String vowelAudioPath
        +String freeSpeechAudioPath
        +DateTime recordedAt
        +checkEnvironmentNoise() Boolean
        +captureDualAudio() Boolean
    }

    class AudioPreprocessor {
        +Int targetSampleRate
        +extractSamples(rawAudio) AudioBuffer
        +trimSilence(buffer) AudioBuffer
        +normalizeVolume(buffer) AudioBuffer
    }

    class FeatureExtractor {
        +extractVowelFeatures(buffer) Map
        +extractFreeSpeechFeatures(buffer) Map
        +selectSignificantFeatures(features) Vector
    }

    class AcousticFeatureSet {
        +String featureId
        +Float f0
        +Float jitter
        +Float shimmer
        +Float hnr
        +Float[] mfcc
        +Int pauseCount
        +Float pauseDuration
        +Float pauseRatio
    }

    class AIModelEngine {
        +String vowelModelVersion
        +String speechModelVersion
        +predictVowelProba(features) Float
        +predictSpeechProba(features) Float
        +fuseOverallPDScore(vProba, sProba) Float
    }

    class RiskAssessmentReport {
        +String reportId
        +String userId
        +Float pdRiskScore
        +String riskLevel
        +String recommendation
        +DateTime createdAt
        +classifyTrafficLight(score) String
    }

    class DoctorPatientLink {
        +String bindId
        +String doctorId
        +String patientId
        +DateTime boundAt
        +viewPatientHistory(patientId) List
    }

    class FamilyCareLink {
        <<future 未來擴充規劃>>
        +String linkId
        +String patientId
        +String familyId
        +String inviteCode
        +Boolean isActive
        +verifyAndBind(code) Boolean
    }

    User "1" --> "0..*" VoiceRecording : 錄製（核心實作）
    VoiceRecording "1" ..> "1" AudioPreprocessor : 前處理
    AudioPreprocessor "1" ..> "1" FeatureExtractor : 萃取特徵
    FeatureExtractor "1" --> "1" AcousticFeatureSet : 產出
    AcousticFeatureSet "1" ..> "1" AIModelEngine : 輸入推論
    AIModelEngine "1" --> "1" RiskAssessmentReport : 生成報告
    User "1" --> "0..*" RiskAssessmentReport : 查詢歷史趨勢（核心實作）
    User "1" --> "0..*" DoctorPatientLink : 醫師端綁定檢視（既有基礎模組）
    User "1" ..> "0..*" FamilyCareLink : 授權關懷（未來擴充）
```

---

## 二、UML 狀態圖（State Diagram）

描述受測者在 APP 進行單次居家語音檢測的完整生命週期狀態轉換：從「開啟 APP 登入」開始，歷經「環境提醒與噪音檢測」、「雙軌正式錄音（五母音 + 自由說話）」、「後端 AI 語音分析管線（音訊前處理、雙軌特徵擷取與統計特徵選擇、交叉驗證模型融合）」到「生成風險分級報告並歸檔至歷史趨勢圖」。

```mermaid
stateDiagram-v2
    [*] --> AppLogin : 開啟 APP
    AppLogin --> ReadyForCheck : 登入驗證成功

    state "檢測準備與環境把關" as CheckPhase {
        ReadyForCheck --> EnvReminder : 點選開始語音檢測
        EnvReminder --> EnvQualityTesting : 顯示環境安靜與自然說話提醒
        EnvQualityTesting --> EnvRejected : 環境噪音過高（SNR 不足）
        EnvRejected --> EnvQualityTesting : 移至安靜處重新檢測
    }

    EnvQualityTesting --> DualRecording : 環境品質檢測通過

    state "正式錄音階段" as RecordPhase {
        DualRecording --> VowelRecording : 錄製五母音（A・E・I・O・U）
        VowelRecording --> FreeSpeechRecording : 錄製自由說話
    }

    FreeSpeechRecording --> AudioPreprocessing : 錄音完成並上傳

    state "後端 AI 語音分析管線" as AIPipeline {
        AudioPreprocessing --> FeatureExtraction : 擷取樣本、去靜音、音量正規化
        FeatureExtraction --> FeatureSelection : 3A 母音聲學特徵 + 3B 自由說話特徵
        FeatureSelection --> ModelFusion : 統計檢定挑選高辨識力特徵
        ModelFusion --> ReportGenerated : 融合 5折母音與 10折自由說話模型結果
    }

    ReportGenerated --> ViewingReport : 顯示紅／黃／綠燈風險分級報告
    ViewingReport --> SavedInHistory : 退出報告並寫入歷史紀錄
    SavedInHistory --> [*] : 可隨時查看歷史紀錄與趨勢圖
```

---

## 三、UML 循序圖（Sequence Diagram）

呈現受測者在 APP 上的真實操作步驟與後端技術模組之間的訊息互動時序，包含「環境品質檢測通過後才允許正式錄音」、「後端執行前處理、雙軌特徵擷取與模型融合」，以及「退出報告後查詢歷史紀錄與趨勢圖」。

```mermaid
sequenceDiagram
    actor User as 受測者（APP端）
    participant AppUI as APP 介面<br/>（登入/檢測/報告/歷史）
    participant AudioSvc as 音訊檢測與錄音服務
    participant Preprocess as 音訊前處理模組
    participant Extractor as 特徵擷取與選擇模組
    participant AIEngine as AI 模型推論引擎
    participant DB as 雲端資料庫

    User->>AppUI: 1. 開啟 APP 並輸入帳密登入
    AppUI->>DB: 驗證使用者身分
    DB-->>AppUI: 驗證通過，進入主畫面

    User->>AppUI: 2. 點選「開始語音檢測」
    AppUI-->>User: 顯示提醒：保持周邊安靜、以自然語氣說話
    User->>AudioSvc: 3. 執行環境品質檢測
    AudioSvc-->>AppUI: 回傳環境噪音值（合格通過）

    AppUI-->>User: 4. 開放正式錄音介面
    User->>AudioSvc: 錄製五母音（A・E・I・O・U）與自由說話
    AudioSvc->>Preprocess: 5. 上傳雙軌原始音訊檔

    Preprocess->>Preprocess: 擷取樣本、去除前後靜音、音量正規化
    Preprocess->>Extractor: 傳送標準化音訊
    Extractor->>Extractor: 3A 母音特徵（F0/Jitter/Shimmer/HNR/MFCC）<br/>3B 自由說話特徵（音高/能量/頻譜/停頓比例）<br/>4. 統計檢定特徵選擇
    Extractor->>AIEngine: 傳送高辨識力特徵向量
    AIEngine->>AIEngine: 融合 5折母音模型與 10折自由說話模型<br/>計算整體 PD 風險分數
    AIEngine->>DB: 儲存本次風險分級報告
    AIEngine-->>AppUI: 6. 回傳風險分級報告（綠／黃／紅燈）
    AppUI-->>User: 顯示本次風險分級報告與建議

    User->>AppUI: 7. 退出報告，點選「歷史檢測紀錄與趨勢圖」
    AppUI->>DB: 查詢該使用者歷次檢測紀錄
    DB-->>AppUI: 回傳歷史分數與聲學指標序列
    AppUI-->>User: 繪製 PD 風險分數趨勢圖與歷史清單
```

---

## 四、UML 活動圖（Activity Diagram）

以泳道圖（Swimlanes）區分 **APP 使用者端操作** 與 **後端 AI 語音分析系統** 的平行與分支流程，清楚表達環境品質把關（不通過則重測）與雙軌特徵並行處理邏輯。

```mermaid
flowchart TD
    subgraph UserLane["受測者（APP 前端操作流程）"]
        Start([開始：開啟 APP]) --> Login[輸入帳號密碼登入]
        Login --> ClickTest[點選「開始語音檢測」]
        ClickTest --> Reminder[閱讀提醒：保持環境安靜與自然說話]
        Reminder --> EnvCheck[執行環境聲音品質檢測]
        EnvCheck --> EnvOK{環境品質<br/>是否合格？}
        EnvOK -- 否（噪音過高） --> RetryEnv[提示移至安靜處重新檢測]
        RetryEnv --> EnvCheck
        EnvOK -- 是 --> Record[正式錄製：五母音 A-E-I-O-U ＋ 自由說話]
        Record --> Upload[上傳錄音至 AI 分析系統]
        Upload --> ShowReport[檢視生成之風險分級報告<br/>（綠燈／黃燈／紅燈）]
        ShowReport --> ExitReport[退出單次報告畫面]
        ExitReport --> ViewHistory[進入「歷史檢測紀錄與趨勢圖」]
        ViewHistory --> End([結束])
    end

    subgraph SystemLane["後端 AI 語音分析系統（技術處理管線）"]
        Preproc[音訊前處理：<br/>擷取樣本、去除前後靜音、音量正規化]
        Fork((雙軌並行))
        VowelFeat[3A 母音特徵擷取：<br/>F0、Jitter、Shimmer、HNR、MFCC]
        SpeechFeat[3B 自由說話特徵擷取：<br/>音高、能量、頻譜、停頓次數/時長/比例]
        FeatSelect[特徵選擇：<br/>統計檢定挑選高辨識力特徵]
        ModelPred[模型推論與融合：<br/>結合 5折母音與 10折自由說話驗證模型<br/>計算整體 PD 風險分數]
        SaveDB[(寫入歷史資料庫並產生分級報告)]

        Upload -.-> Preproc
        Preproc --> Fork
        Fork --> VowelFeat
        Fork --> SpeechFeat
        VowelFeat --> FeatSelect
        SpeechFeat --> FeatSelect
        FeatSelect --> ModelPred
        ModelPred --> SaveDB
        SaveDB -.-> ShowReport
    end
```
