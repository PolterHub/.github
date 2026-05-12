<div align="center">

<img src="https://placehold.co/1200x320/0b1530/ffffff?text=PolterHub+%E2%80%94+Physical+AI+Agent+Layer&font=montserrat" alt="PolterHub banner" width="100%" />

# PolterHub

**物理世界の既存ハブ群の上に被さる Hub-of-Hubs**
_Hub-of-Hubs for Physical AI Agents_

現場の生データを、**AI が利活用できる構造化データ** と **人間が理解できる文脈レポート** に変換する基盤。
_A neutral context layer that turns raw field signals into structured context AI agents can read, and context reports humans can act on._

<br />

![MITOU Advanced 2026](https://img.shields.io/badge/MITOU_Advanced-2026-1e3a8a?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-MVP_in_progress-f59e0b?style=for-the-badge)
![Strategy](https://img.shields.io/badge/Strategy-OSS_%2B_Polter_Cloud-22c55e?style=for-the-badge)
![Beachhead](https://img.shields.io/badge/Beachhead-Care_Pack-3b82f6?style=for-the-badge)

<br />

**既存ハブを置き換えない、上に被さる — Built to wrap, not replace —**
![Home Assistant](https://img.shields.io/badge/-Home_Assistant-18BCF2?style=flat-square&logo=homeassistant&logoColor=white)
![Matter](https://img.shields.io/badge/-Matter-555555?style=flat-square)
![MQTT](https://img.shields.io/badge/-MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)
![ROS2](https://img.shields.io/badge/-ROS2-22314E?style=flat-square&logo=ros&logoColor=white)
![Nurse Call](https://img.shields.io/badge/-Nurse_Call-e11d48?style=flat-square)
![Care Records](https://img.shields.io/badge/-Care_Records-0f766e?style=flat-square)

<br />

**AI エージェントに渡す — Speaks to —**
![Claude](https://img.shields.io/badge/-Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![GPT](https://img.shields.io/badge/-GPT-412991?style=flat-square&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/-Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![Grok](https://img.shields.io/badge/-Grok-000000?style=flat-square&logo=x&logoColor=white)
![Qwen](https://img.shields.io/badge/-Qwen-615CED?style=flat-square&logo=alibabacloud&logoColor=white)
![Kimi](https://img.shields.io/badge/-Kimi-1d4ed8?style=flat-square)

</div>

> 物理世界は信号で溢れている。しかし、文脈は溢れていない。
> PolterHub は通知の数を増やさない — 通知の背後にある **文脈** を増やす。
>
> _The physical world is full of signals. It is not full of context._
> _PolterHub doesn't add more notifications — it adds the **context** behind them._

---

## PolterHub とは — _What PolterHub is_

センサー・ロボット・業務システムは、すでに Home Assistant・Matter・MQTT・ROS2・ナースコール・介護記録 API などのハブを通じて発話している。しかし形式・時刻・意味・権限はバラバラで、「**A さんの今、なぜそれが重要なのか**」を AI エージェントに統一して読ませる入口はどこにもない。

PolterHub はその入口になる。既存ハブを **置き換えない**。上に **被さる**。

> Sensors, robots, and operational systems already speak through hubs — Home Assistant, Matter, MQTT, ROS2, nurse-call systems, care-record APIs. None of them, on their own, gives an AI agent a coherent reading of _"what is happening on this site, right now, and why it matters."_
>
> PolterHub is the layer that does. It does **not** replace existing hubs. It **wraps** them.

```mermaid
flowchart TB
    subgraph AI["🤖 &nbsp;AI Agents / AI エージェント"]
        direction LR
        A1[Claude] ~~~ A2[GPT] ~~~ A3[Gemini] ~~~ A4[Grok] ~~~ A5[Qwen] ~~~ A6[Kimi]
    end

    subgraph Polter["🧩 &nbsp;PolterHub — Physical AI Agent Layer / 物理AIエージェント層"]
        direction LR
        P1[Wrapper SDK] ~~~ P2[Context Fabric<br/>文脈ファブリック] ~~~ P3[Context Verification<br/>文脈検証] ~~~ P4[Verified Executor<br/>検証付き実行] ~~~ P5[Outcome Memory<br/>結果記憶]
    end

    subgraph Hubs["🔌 &nbsp;Existing Hubs / 既存ハブ"]
        direction LR
        H1[Home Assistant] ~~~ H2[Matter] ~~~ H3[MQTT] ~~~ H4[ROS2] ~~~ H5[Nurse Call<br/>ナースコール] ~~~ H6[Care Records<br/>介護記録]
    end

    AI -- "read / context · 読み取り" --> Polter
    Polter -- "proposal → verified exec · 提案→検証付き実行" --> AI
    Polter --> Hubs
    Hubs --> Polter

    classDef polterStyle fill:#0b1530,stroke:#1e3a8a,stroke-width:2px,color:#ffffff
    class Polter polterStyle
```

---

## 埋めるギャップ — _The gap we close_

「ベッドから離れました」という単発通知は、現場が本当に欲しい問い —— **なぜ離れたのか / どれくらい危険か / 過去の兆候とつながるか** —— に一切答えない。PolterHub は、分断された事象を紡ぎ合わせ、**訪室判断・申し送り・医師共有** という複数の業務に同時に使える文脈レポートに変える。

> A single alert like _"resident left the bed"_ answers none of the questions the field actually needs: _why did they leave? how dangerous? does it connect to past signals?_ PolterHub weaves the fragments into a context report that drives **three workflows at once** — room-visit prioritization, shift-handoff draft, physician/nurse sharing.

|                                                                  Before — _単発アラート / context-less alert_ | After — _文脈レポート / context report_                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| -----------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|                                                                                       `"ベッドから離れました"` | `2:14 — A さんに通常睡眠時間帯と異なる体動増加。22:00 睡眠薬投与後も覚醒傾向。直近 3 日 排泄リズム乱れあり。過去転倒前パターンと一部類似。`<br/><br/>_02:14 — A-san shows motion atypical for usual sleep window. Sleep aid given at 22:00 not effective. Excretion rhythm irregular for 3 days. Partial match to past pre-fall pattern._ |

```python
# AI エージェントが取得する判断材料の一例
# Example: structured context an AI agent retrieves
polter.grep_context(
    resident="A",
    time_window="last 30 min",
    events=["bed_motion_high"],
    history=["excretion_irregular_3days"],
    patterns=["near_fall"],
)
```

---

## アーキテクチャ — _Architecture: the five components_

PolterHub は 5 つのコンポーネントで構成される。**既存ハブの上に被さるだけ** で、物理世界が AI から読める。

> Five components, sitting **on top** of existing hubs so the physical world becomes legible to AI.

| Component                | 役割 _(JA)_                                                                                                | Role _(EN)_                                                                                       |
| ------------------------ | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| **Wrapper SDK**          | 既存ハブ (HA / Matter / MQTT / ROS2 / ナースコール / 介護記録) へのアダプター。                            | Adapters for existing hubs (HA, Matter, MQTT, ROS2, nurse call, care records).                    |
| **Context Fabric**       | 生信号を構造化文脈に正規化: `Event · State · Relation · Policy · History · Trust`。                        | Normalizes raw signals into structured context: `Event · State · Relation · Policy · History · Trust`. |
| **Context Verification** | 機械的検証 → パターン照合 → AI 曖昧性レビュー → 人間へのエスカレーション。                                  | Deterministic checks → pattern checks → AI ambiguity review → human-in-the-loop escalation.       |
| **Verified Executor**    | AI 提案から物理世界ハブへの **唯一の経路**。AI が直接デバイスを動かす設計を許可しない。                    | The _only_ path from AI proposals to physical-world hubs. AI never actuates devices directly.    |
| **Outcome Memory**       | 対応結果を文脈に戻し、次の判断に蓄積する。                                                                 | Closes the loop: response outcomes feed back into context for the next judgment.                  |

---

## PolterHub **ではない** もの — _What PolterHub is **not**_

PolterHub はよく誤解される。3 点だけ明確化する。

> Three quick disambiguations.

- **RAG ではない。** RAG はドキュメントを切り刻んで LLM に丸投げする。PolterHub は物理世界の Event・State・History を構造化し、検索・抽出できる `Reality Grep` を提供する。
  _**Not RAG.** RAG chunks documents and dumps them into an LLM. PolterHub structures physical-world events, state, and history into a queryable fabric — `Reality Grep`, not vector search._
- **既存ハブの置き換えではない。** Matter・ROS2・MQTT・BACnet は入力層であり、PolterHub はその上の **意味の層** である。
  _**Not a hub replacement.** Matter, ROS2, MQTT, BACnet are the input layer. We are the **meaning** layer above them._
- **診断者ではない。** 看護師・介護士・医師の判断を代替しない。**判断材料** を増やす。
  _**Not a diagnostician.** PolterHub does not replace the judgment of nurses, caregivers, or physicians. It increases the **decision material** available to them._

---

## 安全性モデル — _Safety model_

**AI = 提案者。人間 = 承認者。Verified Executor = 実行者。** AI が承認なく自律的にデバイスを動かす設計を **絶対に許可しない**。

> **AI proposes. Humans approve. Verified Executor executes.** A direct `AI → Hubs` path is **disallowed by design**.

```mermaid
flowchart TD
    CF["Context Fabric<br/>文脈ファブリック"]:::layer --> AIA["AI Agent<br/>AI エージェント"]:::layer
    AIA --> AP["Action Proposal<br/>アクション提案"]:::layer
    AP --> PV["① Proposal Verification<br/>提案検証<br/><i>rule-conformant? / ルール適合?</i>"]:::gate
    PV --> HC["② Human Confirmation<br/>人間承認<br/><i>person approves / 人が承認</i>"]:::gate
    HC --> EV["③ Execution Verification<br/>実行前検証<br/><i>still valid now? / 今もそうか?</i>"]:::gate
    EV --> VAE["④ Verified AI Execution<br/>検証付き実行"]:::gate
    VAE --> PW["Physical World Hubs<br/>物理世界ハブ"]:::layer
    PW --> OM["Outcome Memory<br/>結果記憶"]:::layer
    OM -. "feeds back · 文脈に戻る" .-> CF

    X[" ❌ &nbsp;AI → Hubs direct<br/>絶対に許可しない設計<br/><i>disallowed by design</i> "]:::forbidden

    classDef layer fill:#f8fafc,stroke:#475569,stroke-width:1px,color:#0f172a
    classDef gate fill:#dbeafe,stroke:#3b82f6,stroke-width:2px,color:#0f172a
    classDef forbidden fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
```

---

## 5 つの原則 — _Five principles_

1. **既存システムを置き換えない (中立性)** — 上に被さる。導入ハードルを下げる。
   _**Don't replace existing systems** (neutrality). Wrap them. Lowers the installation barrier._
2. **最初から ROI を測れる業務に入る (現場主義)** — 申し送り時間、下書き生成率、状況把握時間 — すべて計測可能。
   _**Enter where ROI is measurable on day one** (field-first). Handoff time, draft generation rate, situation-grasp time — all instrumentable._
3. **業界ごとに作り直さない (標準化)** — 介護で証明した型を、工場・ビル・物流へそのまま展開できる。
   _**Don't rebuild per industry** (standardization). The shape that worked in elderly care extends to factory, building, logistics._
4. **安全性を後付けにしない (安全性)** — 検証・監査・人間承認はアーキテクチャの一部であり、ラッパーではない。
   _**Safety is not bolted on**. Verification, audit, and human approval are part of the architecture, not a wrapper around it._
5. **OSS で広げ、Cloud で収益化する (二段構え)** — 接続部品とスキーマは OSS、運用・ガバナンス・バーティカルは商用。
   _**OSS to spread. Cloud to monetize**. The connectors and schema are open. Operations, governance, and verticals are commercial._

---

## バーティカルパック — _Vertical Packs_

介護 (Care Pack) を最初の証明市場とし、工場・ビル・物流へ横展開する。

> Care Pack is the beachhead. Factory, Building, Logistics follow.

| Pack                                                                                | 領域 _(JA)_                            | Domain _(EN)_                              | Stage     |
| ----------------------------------------------------------------------------------- | -------------------------------------- | ------------------------------------------ | --------- |
| ![Care](https://img.shields.io/badge/-Care_Pack-3b82f6?style=flat-square)           | 夜間見守り / 介護施設                  | Night-watch, elderly care facilities       | MITOU PoC |
| ![Factory](https://img.shields.io/badge/-Factory_Pack-475569?style=flat-square)     | 予兆保全 / 中規模工場                  | Predictive maintenance, mid-size factories | Year 2–3  |
| ![Building](https://img.shields.io/badge/-Building_Pack-475569?style=flat-square)   | BEMS / 商業ビル・オフィス              | BEMS, commercial buildings, offices        | Year 3–4  |
| ![Logistics](https://img.shields.io/badge/-Logistics_Pack-475569?style=flat-square) | 倉庫ロボット / 物流センター            | Warehouse robots, logistics centers        | Year 4–5  |

```mermaid
gantt
    title バーティカルパック展開 / Vertical Pack Rollout
    dateFormat  YYYY-MM
    axisFormat  %Y

    section Care Pack (介護・beachhead)
    MITOU PoC               :active, care, 2026-04, 8M
    GA / scale              :        2027-01, 12M

    section Factory Pack (工場)
    Design & PoC            :        2027-06, 12M
    GA                      :        2028-06, 12M

    section Building Pack (ビル)
    Design & PoC            :        2028-06, 12M
    GA                      :        2029-06, 12M

    section Logistics Pack (物流)
    Design & PoC            :        2029-06, 12M
```

各パックは構造化された現場知見を **Shared Context Hub** に還元し、エコシステム全体で再利用される。

> Each pack contributes structured field knowledge back into a **Shared Context Hub** — domain-specific tacit knowledge made re-usable across the ecosystem.

---

## 現状とロードマップ — _Status & Roadmap_

<!--
  TODO (PolterHub team): replace this block with the public-facing status.
  以下の内部状況から、公開する範囲を決めてください:
  • Context Fabric: HA / MQTT 実装完了・稼働中。ROS2 Wrapper 着手中。Schema v0 設計中。
  • Safety & Governance: Verification / Verified Executor 設計済。実装はこれから。
  • Care Pack v0: 状態変化レポート・申し送り下書き・LIFE 連携 — 介護施設 PoC 1 件以上 これから。
  • Polter Cloud MVP: Context Store・圧縮・Outcome Memory・多軸課金 の初期検証。
  • 8 ヶ月ゴール / 8-month goal: Care PoC 完了・OSS 公開・Polter Cloud MVP 設計・知財出願。

  約 5–10 行に収めてください。実装済み (shipping) と設計済 (designed) を正直に分けることで、
  開発者の信頼を得られます。
-->

> [!NOTE]
> 公開ステータスを準備中です。MITOU Advanced 2026 の 8 ヶ月マイルストーンに沿って更新します。
> _Status section is being finalized — see the 8-month MITOU Advanced 2026 milestones._

---

## チーム — _Team_

ニーズ・AI・IoT・セキュリティ・事業化 — **5 つの専門領域が 1 チームに揃う**。

> Five disciplines — needs, AI, IoT, security, commercialization — in a single team.

<div align="center">

|                                                                                            |                                                                                            |                                                                                            |                                                                                          |                                                                                            |
| :----------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------: |
| ![Takamatsu](https://placehold.co/120x120/1e3a8a/ffffff?text=%E9%AB%98%E6%9D%BE&font=montserrat) | ![Hamano](https://placehold.co/120x120/1e3a8a/ffffff?text=%E6%BF%B1%E9%87%8E&font=montserrat) | ![Ueno](https://placehold.co/120x120/1e3a8a/ffffff?text=%E4%B8%8A%E9%87%8E&font=montserrat) | ![Adrien](https://placehold.co/120x120/1e3a8a/ffffff?text=Adrien&font=montserrat)         | ![Ono](https://placehold.co/120x120/64748b/ffffff?text=%E5%B0%8F%E9%87%8E&font=montserrat) |
|                                       **高松 (Takamatsu)**                                 |                                         **濱野 (Hamano)**                                  |                                          **上野 (Ueno)**                                   |                                            **Adrien**                                    |                                          **小野 (Ono)**                                    |
|                                          PM / AI Lead                                      |                                     Edge AI / IoT Lead                                     |                                        Security Lead                                       |                                       Full-stack Lead                                    |                                     Care Domain Advisor                                    |
|                            東大バイオデザイン修了生<br/>× IBM AI エンジニア                |                          元 三菱電機 × IBM<br/>Edge Robotics Lab                           |                          IBM IT スペシャリスト<br/>セキュリティ専門                        |                     IBM IT スペシャリスト<br/>フルスタックエンジニア                     |                      元 聖路加病院 看護師<br/>× 元 IBM テックセールス                      |
|                            UTokyo Biodesign<br/>ex-IBM AI Engineer                         |                     ex-Mitsubishi Electric<br/>ex-IBM · Edge Robotics Lab                  |                          IBM IT Specialist<br/>Security Expert                             |                        IBM IT Specialist<br/>Full-stack Engineer                         |                      ex-St. Luke's Hospital<br/>ex-IBM Tech Sales                          |

</div>

MITOU Advanced 2026 採択チーム — _MITOU Advanced 2026 cohort._

---

<div align="center">

**PolterHub** — Physical AI Agent Layer / 物理 AI エージェント層

_MITOU Advanced 2026_

</div>
