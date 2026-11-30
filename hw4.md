# 作業 4：UML 系統設計

專題：聲守健康 — AI 語音分析帕金森氏症居家風險評估 APP（課堂展示原型）

> **系統設計範圍說明**：本系統架構承接團隊既有 APP 基礎框架（帳號登入、歷史紀錄顯示與醫師端基礎介面），並將設計重心聚焦於**本期核心開發之「環境品質檢測與雙軌 AI 語音分析流程」**（音訊前處理 $\rightarrow$ 母音／自由說話特徵擷取 $\rightarrow$ 統計特徵選擇 $\rightarrow$ 交叉驗證模型融合與風險分級）。

---

## 一、UML 類別圖（Class Diagram）

以中文呈現系統核心資料與模組設計：左側為**APP 既有基礎框架介面**（使用者登入與歷史查詢），中間至右側為**本期核心負責之語音檢測與 AI 分析模組**。

```mermaid
classDiagram
    class 受測者帳號 {
        +使用者編號
        +姓名
        +角色權限
        +登入系統()
    }

    class 語音檢測與錄音 {
        +檢測編號
        +環境噪音分貝值
        +環境是否合格
        +五母音錄音檔
        +自由說話錄音檔
        +執行環境噪音檢測()
        +錄製雙軌語音()
    }

    class 音訊前處理模組 {
        +標準採樣率
        +擷取有效樣本()
        +去除前後靜音()
        +執行音量正規化()
    }

    class 雙軌特徵擷取模組 {
        +萃取母音聲學特徵()
        +萃取自由說話特徵()
        +統計檢定挑選特徵()
    }

    class 聲學特徵資料 {
        +基頻_F0
        +頻率微震_Jitter
        +振幅微震_Shimmer
        +諧噪比_HNR
        +梅爾倒譜_MFCC
        +停頓次數與比例
    }

    class AI模型推論引擎 {
        +五折母音分類模型
        +十折自由說話模型
        +計算母音患病機率()
        +計算自由說話機率()
        +融合計算整體PD風險分數()
    }

    class 風險分級報告 {
        +報告編號
        +PD風險分數
        +風險燈號_綠黃紅
        +健康與就醫建議
        +建立時間
        +判定風險燈號()
    }

    class 醫師端既有介面 {
        <<團隊既有基礎模組>>
        +醫師編號
        +綁定個案編號
        +檢視個案檢測趨勢()
    }

    受測者帳號 "1" --> "0..*" 語音檢測與錄音 : 進行檢測（核心實作）
    語音檢測與錄音 "1" ..> "1" 音訊前處理模組 : 傳送錄音檔
    音訊前處理模組 "1" ..> "1" 雙軌特徵擷取模組 : 傳送乾淨音訊
    雙軌特徵擷取模組 "1" --> "1" 聲學特徵資料 : 產出特徵
    聲學特徵資料 "1" ..> "1" AI模型推論引擎 : 輸入模型
    AI模型推論引擎 "1" --> "1" 風險分級報告 : 生成報告
    受測者帳號 "1" --> "0..*" 風險分級報告 : 查看歷史紀錄（既有框架）
    醫師端既有介面 "0..*" ..> "1" 受測者帳號 : 綁定授權個案（既有框架）
```

---

## 二、UML 狀態圖（State Diagram）

描述單次檢測從「透過既有框架登入 APP」開始，進入「環境提醒與噪音把關」、「雙軌正式錄音」，再到「AI 語音分析管線處理」與「產出報告並歸檔至歷史紀錄」的狀態變化。

```mermaid
stateDiagram-v2
    [*] --> APP登入 : 開啟 APP（既有框架）
    APP登入 --> 準備檢測 : 登入成功

    state "檢測準備與環境把關（核心實作）" as CheckPhase {
        準備檢測 --> 顯示注意事項 : 點選開始語音檢測
        顯示注意事項 --> 環境噪音檢測中 : 提醒保持環境安靜與自然說話
        環境噪音檢測中 --> 環境不合格 : 背景噪音過高
        環境不合格 --> 環境噪音檢測中 : 移至安靜處重新檢測
    }

    環境噪音檢測中 --> 正式錄音中 : 環境品質檢測通過

    state "正式錄音階段（核心實作）" as RecordPhase {
        正式錄音中 --> 錄製五母音 : 依序發音 A・E・I・O・U
        錄製五母音 --> 錄製自由說話 : 自然描述日常主題
    }

    錄製自由說話 --> 音訊前處理 : 錄音完成並送出分析

    state "AI 語音分析系統（核心技術管線）" as AIPipeline {
        音訊前處理 --> 雙軌特徵擷取 : 擷取樣本、去前後靜音、音量正規化
        雙軌特徵擷取 --> 統計特徵選擇 : 3A 母音聲學特徵 + 3B 自由說話特徵
        統計特徵選擇 --> 模型推論融合 : 挑選高辨識力特徵
        模型推論融合 --> 報告已生成 : 融合 5折母音與 10折自由說話模型結果
    }

    報告已生成 --> 檢視風險報告 : 顯示綠／黃／紅燈分級報告
    檢視風險報告 --> 已存入歷史紀錄 : 退出報告（寫入既有歷史模組）
    已存入歷史紀錄 --> [*] : 可隨時查看歷史紀錄與趨勢圖
```

---

## 三、UML 循序圖（Sequence Diagram）

呈現受測者操作 APP 時，**既有框架介面**與**核心語音分析模組**之間的互動順序（包含環境品質檢測通過後才開放正式錄音，以及後端 AI 管線的處理步驟）。

```mermaid
sequenceDiagram
    actor User as 受測者
    participant Framework as APP 既有框架<br/>（登入／主畫面／歷史紀錄）
    participant RecModule as 環境檢測與錄音模組
    participant Preproc as 音訊前處理模組
    participant Feature as 雙軌特徵擷取與選擇
    participant AI as AI 模型推論引擎

    User->>Framework: 1. 開啟 APP 並完成登入
    User->>Framework: 2. 點選「開始語音檢測」
    Framework->>RecModule: 進入語音檢測流程
    RecModule-->>User: 顯示提醒：保持周邊安靜、以自然語氣說話

    User->>RecModule: 3. 執行環境聲音品質檢測
    RecModule-->>User: 環境噪音合格通過，開放正式錄音

    User->>RecModule: 4. 錄製五母音（A・E・I・O・U）與自由說話
    RecModule->>Preproc: 5. 送出雙軌原始錄音檔

    Preproc->>Preproc: 擷取樣本、去除前後靜音、音量正規化
    Preproc->>Feature: 傳送標準化音訊
    Feature->>Feature: 3A 母音特徵（F0/Jitter/Shimmer/HNR/MFCC）<br/>3B 自由說話特徵（音高/能量/頻譜/停頓比例）<br/>統計檢定挑選高辨識力特徵
    Feature->>AI: 傳送高辨識力特徵
    AI->>AI: 融合 5折母音模型與 10折自由說話模型<br/>計算整體 PD 風險分數
    AI-->>Framework: 6. 生成並回傳風險分級報告（綠／黃／紅燈）
    Framework-->>User: 顯示本次風險分級報告與建議

    User->>Framework: 7. 退出報告，進入「歷史檢測紀錄與趨勢圖」
    Framework-->>User: 呈現歷次檢測紀錄與分數趨勢圖
```

---

## 四、UML 活動圖（Activity Diagram）

區分 **受測者端操作步驟** 與 **AI 語音分析系統內部流程**，清楚標示環境檢測不通過時的重測迴圈，以及母音與自由說話雙軌並行的分析邏輯。

```mermaid
flowchart TD
    subgraph UserLane["受測者端操作流程（APP 介面）"]
        Start([開始：開啟 APP]) --> Login[透過既有框架完成登入]
        Login --> ClickTest[點選「開始語音檢測」]
        ClickTest --> Reminder[閱讀提醒：保持環境安靜與自然說話]
        Reminder --> EnvCheck[執行環境聲音品質檢測]
        EnvCheck --> EnvOK{環境品質<br/>是否合格？}
        EnvOK -- 否（噪音過高） --> RetryEnv[提示移至安靜處重新檢測]
        RetryEnv --> EnvCheck
        EnvOK -- 是 --> Record[正式錄製：五母音 A-E-I-O-U ＋ 自由說話]
        Record --> SendAudio[送出錄音進行 AI 分析]
        SendAudio --> ShowReport[檢視風險分級報告<br/>（綠燈／黃燈／紅燈）]
        ShowReport --> ExitReport[退出單次報告畫面]
        ExitReport --> ViewHistory[查看歷史檢測紀錄與趨勢圖<br/>（既有框架功能）]
        ViewHistory --> End([結束])
    end

    subgraph SystemLane["AI 語音分析系統流程（核心技術模組）"]
        Preproc[音訊前處理：<br/>擷取樣本、去除前後靜音、音量正規化]
        Fork((雙軌並行分析))
        VowelFeat[3A 母音特徵擷取：<br/>F0、Jitter、Shimmer、HNR、MFCC]
        SpeechFeat[3B 自由說話特徵擷取：<br/>音高、能量、頻譜、停頓次數/時長/比例]
        FeatSelect[特徵選擇：<br/>統計檢定挑選較具辨識力特徵]
        ModelPred[模型推論與融合：<br/>結合 5折母音與 10折自由說話模型<br/>計算整體 PD 風險分數]
        GenReport[生成風險分級報告並歸檔]

        SendAudio -.-> Preproc
        Preproc --> Fork
        Fork --> VowelFeat
        Fork --> SpeechFeat
        VowelFeat --> FeatSelect
        SpeechFeat --> FeatSelect
        FeatSelect --> ModelPred
        ModelPred --> GenReport
        GenReport -.-> ShowReport
    end
```
