## 📚 今日の学習テーマ：ライフサイクルワークフロー（Lifecycle Workflows）と JML 自動化

### 📝 学習の目標

* Joiner-Mover-Leaver（JML）プロセスにおける HR ドリブンプロビジョニングと、Microsoft Entra ライフサイクルワークフローの役割の違いと連携の仕組みを理解する
* ワークフローのカテゴリ、トリガー条件（属性ベース・時間ベース・オンデマンド）、および組み込みタスクを用いた自動化設計ができるようになる
* Azure Logic Apps を活用したカスタムタスク拡張の仕組みを把握し、入社・異動・退職の各シナリオに即した実務的なワークフローを設計する

### 🔍 カバーする範囲

本日は、Microsoft Entra ID Governance の中核機能である「ライフサイクルワークフロー（Lifecycle Workflows）」と JML（入社・異動・退職）プロセスの自動化について学習します。Workday や SAP SuccessFactors、API 駆動のインバウンドプロビジョニングによるユーザー作成から、属性トリガー（`employeeHireDate` や `employeeLeaveDateTime` など）を用いた各種アクセス制御タスクの自動実行、さらに Azure Logic Apps との連携による外部システム処理までを体系的に解説します。

## 📖 解説パート

### HR ドリブンプロビジョニングと JML プロセスの全体像

組織の ID ガバナンスにおいて、社員の入社（Joiner）、異動（Mover）、退職（Leaver）というライフサイクル全体を通じた権限管理は極めて重要です。手動運用では、入社日当日にアカウントやアクセス権が間に合わない業務遅延や、退職後もアカウントとアクセス権限が残存するセキュリティリスク（いわゆる「ゴーストアカウント」問題）が発生しやすくなります。

これを解決する基盤となるのが **HR ドリブンプロビジョニング（HR-driven provisioning）** です。人事（HR）システムを信頼できる唯一の情報源（Source of Truth）と位置づけ、Workday や SAP SuccessFactors とのネイティブ連携、あるいは独自の HR システムや CSV 等を連携可能な **API 駆動のインバウンドプロビジョニング** を通じて、Microsoft Entra ID やオンプレミス Active Directory へユーザーアカウントと属性（部署、役職、入社日、退職日時など）を自動同期します。

ただし、HR ドリブンプロビジョニングが担うのは主に「ユーザーアカウントの作成・属性更新・基本的な有効化/無効化」です。実務で求められる「入社7日前にアカウントを有効化し、初期グループに追加して一時アクセスパス（TAP）をマネージャーへ送信する」「異動時に旧部署の権限をリセットする」「退職当日に即座にリフレッシュトークンを失効させ、30日後にアカウントを完全削除する」といった、時間軸やイベントに応じたきめ細かな業務フローまではカバーしきれません。

そこで登場するのが **Microsoft Entra ライフサイクルワークフロー** です。HR システムから同期された `employeeHireDate` や `employeeLeaveDateTime`、あるいは `department` などの属性変化をトリガーとして、あらかじめ定義したタスク群をスケジュール（通常3時間間隔）またはオンデマンドで自動実行することで、プロビジョニングから権限付与・剥奪までの一連の JML プロセスをシームレスに完結させます。

### ライフサイクルワークフローの構成要素とカスタム拡張

ライフサイクルワークフローは、大きく「カテゴリ」「実行条件（トリガーとスコープ）」「タスク」の3要素で構成されます。カテゴリは目的に応じて **Joiner（入社）**、**Mover（異動）**、**Leaver（退職）** の3つに分類され、Microsoft が提供するテンプレートをベースに迅速に構築できます。

実行条件では、「いつ（トリガー）」と「誰に（スコープ）」を定義します。Joiner や Leaver では、`employeeHireDate` や `employeeLeaveDateTime` などの日時属性を基準とした**時間ベースのトリガー**（例：入社日の `-7` 日、退職日の `0` 日や `+30` 日）を使用します。Mover では、`department` や `jobTitle` といった**属性変更トリガー**を指定し、部署異動などを自動検知させます。スコープには `department eq 'Sales'` や `employeeType eq 'Employee'` のようなフィルタリングルールを設定でき、対象ユーザーを精密に限定できます。さらに、テストや緊急対応のための**オンデマンド実行**も可能です。

タスクには豊富な**組み込みタスク**が用意されています。Joiner 向けには「アカウント有効化」「一時アクセスパス（TAP）の生成とメール送信」「ウェルカムメール送信」「グループ／Teams への追加」、Mover 向けには「グループ／Teams からの削除」「アクセスパッケージ割り当てリクエスト」、Leaver 向けには「すべてのリフレッシュトークンの無効化」「すべてのグループ／Teams からの削除」「ライセンス削除」「アカウント無効化・削除」などが利用できます。

また、Entra ID 内の操作だけでは完結しない処理（ServiceNow での PC 手配チケット起票、Slack 通知、外部 SaaS やオンプレミス業務システムへの通知など）には、**カスタムタスク拡張（Custom task extensions）** を使用します。これは **Azure Logic Apps** と連携する仕組みであり、ワークフローから Logic Apps を非同期で呼び出す「Launch and continue」と、Logic Apps 側の処理完了コールバックを待機してから次のタスクへ進む「Launch and wait」の2パターンを選択できます。

実務における3つの主要ワークフローの設計例を、Microsoft Graph API での定義イメージとともに確認しましょう。

```json
// 例1: 入社7日前の事前準備（Joiner）のトリガーとタスク設計イメージ
{
  "category": "joiner",
  "displayName": "Pre-hire onboarding (-7 days)",
  "executionConditions": {
    "@odata.type": "#microsoft.graph.identityGovernance.timeBasedAttributeTrigger",
    "timeBasedAttribute": "employeeHireDate",
    "offsetInDays": -7,
    "scope": {
      "@odata.type": "#microsoft.graph.identityGovernance.ruleBasedSubjectSet",
      "rule": "(employeeType eq 'Employee')"
    }
  },
  "tasks": [
    { "taskDefinitionId": "EnableUserAccount", "executionSequence": 1 },
    { "taskDefinitionId": "AddUserToSelectedGroups", "executionSequence": 2 },
    { "taskDefinitionId": "GenerateTapAndSendEmail", "executionSequence": 3 }
  ]
}
```

上記の設計に加え、残り2つのシナリオは以下のように整理できます。
* **部署異動時の権限リセット（Mover）**: トリガーに `attributeChangeTrigger`（例：`department` の変更）を指定し、タスクとして「選択したグループ／Teams からの削除」や「カスタム拡張による管理部門への通知」を実行した上で、新たな動的グループやエンタイトルメント管理による権限再付与につなげます。
* **退職日当日の即時遮断と30日後削除（Leaver）**: 「退職当日（`offsetInDays: 0`）」のワークフローで「アカウント無効化」「リフレッシュトークン無効化」「全グループ・ライセンス削除」を即時実行し、引き継ぎや監査猶予のために「退職30日後（`offsetInDays: 30`）」の別ワークフローで「ユーザーアカウントの削除」を実行する2段階構成にします。

#### 重要ポイント

* HR ドリブンプロビジョニングは「アカウントと属性の同期」を担い、ライフサイクルワークフローは「時間軸や属性変化に応じたアクセス権・セッション・通知の自動化」を担う
* 退職処理（Leaver）では、セッション維持を防ぐためアカウント無効化と同時に「リフレッシュトークンの無効化」を組み込み、アカウント削除は別タイミング（例：30日後）に分離するのがベストプラクティスである
* 組み込みタスクで対応できない外部システム連携や独自承認フローは、Azure Logic Apps を用いたカスタムタスク拡張（Launch and continue / Launch and wait）で実装できる

## 🏢 ケーススタディ

### ケース：退職者のアクセス権残存とオンボーディング遅延の同時発生

中堅 IT 企業 A 社では、Workday を導入して Microsoft Entra ID へのアカウント同期を行っていたが、後続の権限管理は情シス部門がメール連絡を受けて手動対応していた。ある日、営業部門から急遽退職した社員の Entra ID アカウントが無効化されたものの、リフレッシュトークンが失効されていなかったため、退職日の夜間に私物スマホのメールアプリや共有 Teams チャネルへアクセスが継続していたことが発覚した。また同月、新入社員向けの TAP 発行と初期グループ追加が情シスの繁忙により入社当日に間に合わず、複数名の新入社員が初日に業務開始できないトラブルも発生した。

#### 問題点

* HR システム連携がアカウントの作成・無効化に留まっており、JML に伴うグループ変更やトークン失効が手動・属人化していた
* 退職日当日にアカウントを無効化するだけでなく、有効なリフレッシュトークンを即座に失効させる処理が抜けていた
* 入社日の数日前にアカウント準備や TAP 発行を先行実施する、時間ベースの事前オンボーディングの仕組みが存在しなかった

#### 対応策

* Microsoft Entra ライフサイクルワークフローを導入し、`employeeHireDate` をトリガー（`-7` 日オフセット）とした Joiner ワークフローで、アカウント有効化・初期グループ付与・TAP 発行・マネージャー宛メール送信を自動化する
* `employeeLeaveDateTime` をトリガー（`0` 日オフセット）とした Leaver ワークフローを構築し、「アカウント無効化」「すべてのリフレッシュトークン無効化」「全グループおよびライセンス削除」を連続実行させる
* 退職後の監査やメールボックス引き継ぎ期間を考慮し、`employeeLeaveDateTime`（`+30` 日オフセット）でアカウントを完全削除する2段階目の Leaver ワークフローを分離設計する
* 退職時の貸与 PC 回収チケット起票など Entra ID 外の処理について、Azure Logic Apps によるカスタムタスク拡張を組み込む

#### ケースから学ぶ教訓

* 退職処理においては「アカウント無効化」だけでは不十分であり、トークン失効と全グループ・ライセンス剥奪を自動化してゼロトラストの原則（即時遮断）を徹底する必要がある
* 入社・異動・退職の各イベントを単発の作業と捉えず、時間軸（事前・当日・事後）に沿ったワークフローとして設計することで、業務生産性とセキュリティを両立できる

## 📋 今日のまとめ

* HR ドリブンプロビジョニング（Workday / SuccessFactors / API 駆動インバウンド）とライフサイクルワークフローを組み合わせることで、JML プロセス全体を自動化できる
* ライフサイクルワークフローは、カテゴリ（Joiner / Mover / Leaver）、トリガーとスコープ（時間ベース・属性変更・オンデマンド）、組み込みタスクで構成される
* Azure Logic Apps を利用したカスタムタスク拡張により、外部 ITSM へのチケット起票やカスタム通知などの業務プロセスもワークフローに統合できる

### 次回予告

明日は「監査ログ・サインインログの Microsoft Sentinel / Log Analytics 連携と KQL 分析」について学習します。

## 📚 参考資料・リソース

* [ライフサイクル ワークフローとは - Microsoft Entra ID Governance | Microsoft Learn](https://learn.microsoft.com/ja-jp/entra/id-governance/what-are-lifecycle-workflows)
* [HR ドリブン プロビジョニングの計画と実装 - Microsoft Entra ID | Microsoft Learn](https://learn.microsoft.com/ja-jp/entra/identity/app-provisioning/plan-cloud-hr-provision)
* [ライフサイクル ワークフローの拡張（Azure Logic Apps 連携） | Microsoft Learn](https://learn.microsoft.com/ja-jp/entra/id-governance/lifecycle-workflow-extensibility)