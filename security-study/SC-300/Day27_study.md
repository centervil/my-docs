## 📚 今日の学習テーマ：ID の監視・監査ログ・Microsoft Sentinel 連携と KQL 分析

### 📝 学習の目標

* Microsoft Entra ID の主要な監視ログ（サインイン、監査、プロビジョニング、リスク検出）の種類と標準の保持期間を正確に理解する

* 診断設定（Diagnostic Settings）を用いて、Log Analytics ワークスペースや Microsoft Sentinel、外部 SIEM へログを連携・長期保管する構成を設計できるようになる

* Kusto Query Language（KQL）を活用し、不正アクセスや特権昇格、不審なアプリケーション変更の兆候を調査・検知できるようになる

### 🔍 カバーする範囲

本日は ID ガバナンスにおける統制と可視化の要となる「ID の監視と監査」を扱います。Entra ID が生成する各種ログの特性と保持期間の制約を整理したうえで、Azure Monitor の診断設定を介した長期保管と Microsoft Sentinel 連携の仕組みを学びます。さらに、KQL を用いて `SigninLogs` や `AuditLogs` から攻撃の痕跡を追跡する実践的な調査手法を習得します。

## 📖 解説パート

### Entra ID の主要ログと診断設定による長期保管・SIEM 連携

ゼロトラストおよび ID ガバナンスの観点では、アクセス制御の実装だけでなく「誰が、いつ、どこから、何を実行したか」を継続的に記録・監視することが不可欠です。Microsoft Entra ID は目的別に以下の主要ログを提供します。

1. **サインインログ（Sign-in logs）**：ユーザーやワークロードの認証試行を記録します。これには、通常の「対話型ユーザーサインイン（`SigninLogs`）」に加え、トークン更新などの「非対話型ユーザーサインイン（`AADNonInteractiveUserSignInLogs`）」、アプリの認証である「サービスプリンシパルサインイン（`AADServicePrincipalSignInLogs`）」、および「マネージド ID サインイン（`AADManagedIdentitySignInLogs`）」が含まれます。
2. **監査ログ（AuditLogs）**：ユーザーやグループの作成・削除、特権ロールの割り当て変更、条件付きアクセスポリシーやアプリケーション登録の更新など、ディレクトリ内の構成変更を記録します。
3. **プロビジョニングログ（AADProvisioningLogs）**：外部 SaaS への SCIM プロビジョニングやオンプレミスからの同期処理の結果を記録します。
4. **リスク検出ログ（RiskyUsers / UserRiskEvents）**：Microsoft Entra ID Protection が検知した漏洩資格情報や不審なサインインなどのリスクイベントを記録します。

Entra ID ポータル上での標準保持期間は、**Free ライセンスで 7 日間、P1 / P2 ライセンスで 30 日間**に制限されています。セキュリティインシデントの事後調査や法令・コンプライアンス要件を満たすには不十分なため、**診断設定（Diagnostic Settings）**を構成することが必須となります。診断設定では、収集するログカテゴリを選択し、以下の 3 つの送信先へリアルタイムにルーティングできます。

* **Log Analytics ワークスペース**：KQL による高度な分析や、Microsoft Sentinel による脅威検知・インシデント管理の基盤として利用します（ワークスペース設定により最大 730 日の対話型保持や長期アーカイブが可能）。
* **Azure Storage アカウント**：監査要件向けの低コストな長期保管先として利用します。
* **Azure Event Hubs**：既存のサードパーティ製 SIEM（Splunk や QRadar など）へログをストリーミング連携する際の中継点として利用します。

### Microsoft Sentinel と KQL を用いた ID アクティビティの調査・検知

診断設定で Log Analytics ワークスペースへ転送された Entra ID のログは、クラウドネイティブ SIEM である **Microsoft Sentinel** のデータコネクタ（「Microsoft Entra ID」および「Microsoft Entra ID Protection」）を通じて即座に分析対象となります。Sentinel 上では、組み込みの分析ルールやカスタムの Kusto Query Language（KQL）クエリを用いて、単発のエラーだけでなく複数イベントにまたがる攻撃の予兆を自動検知できます。

実務で頻繁に利用される調査の観点は大きく 2 つあります。1 つ目は `SigninLogs` を対象とした認証異常の特定です。例えば、パスワードスプレー攻撃を疑う「サインイン失敗（`ResultType != "0"`）の急増」、MFA を回避する「レガシー認証プロトコル（`ClientAppUsed` が Exchange ActiveSync、IMAP、POP3 等）の使用」、あるいはポリシーの意図しないブロックや突破の試みを示す「条件付きアクセス失敗（`ConditionalAccessStatus == "failure"`）」を抽出します。

2 つ目は `AuditLogs` を対象とした権限昇格や永続化の監視です。攻撃者が初期侵入後に狙うのは、特権ロールの付与（`OperationName` が `"Add member to role"` など）や、バックドアとしてのアプリケーション登録・資格情報追加（`"Add application"` や `"Update application – Certificates and secrets management"`）、あるいは過剰な権限の同意（`"Consent to application"`）です。`AuditLogs` では `InitiatedBy`（実行者）と `TargetResources`（操作対象）が JSON 構造（dynamic 型）で格納されているため、`tostring()` などでフィールドを展開して追跡します。

以下は、典型的な調査に用いる KQL クエリの例です。

```kusto
// 1. レガシー認証によるサインイン試行と失敗理由の集計
SigninLogs
| where TimeGenerated > ago(7d)
| where ClientAppUsed !in ("Browser", "Mobile Apps and Desktop clients", "")
| summarize AttemptCount = count(), FailedCount = countif(ResultType != "0") by UserPrincipalName, ClientAppUsed, ConditionalAccessStatus
| order by AttemptCount desc

// 2. 特権ロール割り当ておよびアプリのシークレット追加の検知
AuditLogs
| where TimeGenerated > ago(24h)
| where OperationName in (
    "Add member to role",
    "Add eligible member to role",
    "Add application",
    "Update application - Certificates and secrets management"
)
| extend Actor = tostring(InitiatedBy.user.userPrincipalName)
| extend Target = tostring(TargetResources[0].displayName)
| project TimeGenerated, OperationName, Result, Actor, Target, CorrelationId
| order by TimeGenerated desc
```

#### 重要ポイント

* Entra ID 標準ポータルのログ保持期間は最大 30 日（P1/P2）であるため、長期保管と横断分析には診断設定による Log Analytics や Storage へのエクスポートが不可欠

* ワークロード ID（サービスプリンシパルやマネージド ID）の挙動を把握するには、通常の `SigninLogs` だけでなく専用の非対話型・サービスプリンシパルログの収集設定が必要

* KQL では `SigninLogs` の認証結果・クライアントアプリ種別と、`AuditLogs` の特権・アプリ変更操作を組み合わせることで、侵入から永続化までの攻撃連鎖を可視化できる

## 🏢 ケーススタディ

### ケース：特権昇格直後の不審なアプリケーション登録とシークレット追加

ある企業の SOC チームが日次の定期確認を行っていたところ、一般の運用担当者アカウントが深夜帯に Microsoft Entra PIM を通じて「グローバル管理者」へ昇格（JIT アクティブ化）した直後、そのアカウントによって新規のアプリケーションが登録され、直後にクライアントシークレットが追加されていることが発覚しました。当該時刻は運用担当者の業務時間外であり、変更管理チケットも起票されていませんでした。攻撃者が何らかの手段で認証情報を奪取し、特権昇格からアプリ経由の永続化（バックドア作成）を図った可能性が疑われています。

#### 問題点

* 特権ロールのアクティブ化からアプリケーション変更までの一連の相関をリアルタイムに検知・アラート化する仕組みが欠如していた

* グローバル管理者への昇格プロセスにおいて、承認ワークフローや正当性検証・時間帯制限などの統制が不十分だった

* 新規登録されたアプリケーションに高権限の API アクセス許可が付与され、クライアントシークレットで秘密裏にログインされるリスクが生じていた

#### 対応策

* **KQL による相関調査の即時実施**：`AuditLogs` で対象ユーザーの `CorrelationId` や時間軸（例：昇格イベント後 1 時間以内）をキーに、`"Add member to role"`（または PIM アクティブ化）と `"Add application"`、`"Update application - Certificates and secrets management"`、`"Add app role assignment to service principal"` を結合（`join`）して一連の操作全容を特定する

* **侵入経路と事後アクセスの追跡**：`SigninLogs` で昇格直前のユーザーサインイン元 IP・デバイス・MFA 成否を確認し、同時に `AADServicePrincipalSignInLogs` で追加されたアプリ（サービスプリンシパル）による不正アクセス有無を調査する

* **Microsoft Sentinel の分析ルール設計**：特権ロール（特にグローバル管理者や特権ロール管理者）への昇格イベントと、短時間内のアプリ登録・シークレット追加・API 同意を組み合わせた高重大度（High）のスケジュール済み分析ルールを構築し、自動通知およびインシデント起票を行う

* **ID ガバナンスとアプリガバナンスの強化**：PIM のグローバル管理者アクティブ化に「承認必須」と「MFA・準拠デバイス要求」を設定し、あわせて一般ユーザーによるアプリ登録を制限して管理者同意ワークフローを徹底する

#### ケースから学ぶ教訓

* 攻撃者はユーザーアカウント乗っ取り後、パスワード変更や MFA 変更よりも検知されにくい「アプリケーション登録＋シークレット追加」による永続化を狙う傾向がある

* 単発の監査ログを見るだけでは正常な運用との区別が難しいため、「特権昇格」と「後続のディレクトリ変更」を時間軸と実行者（`InitiatedBy`）で相関分析する監視設計が重要である

## 📋 今日のまとめ

* Entra ID の各種ログ（サインイン、監査、プロビジョニング、リスク検出）は、診断設定によって Log Analytics ワークスペースや Event Hubs へ転送することで初めて長期保管と SIEM 分析が可能になる

* Microsoft Sentinel と KQL を活用することで、`SigninLogs` の失敗急増・レガシー認証や、`AuditLogs` の特権ロール変更・アプリ操作を迅速に調査・自動検知できる

* 特権昇格からアプリ作成・シークレット追加に至るような多段階の異常アクティビティに対しては、ログ間の相関分析（`join` 等）を用いた Sentinel ルールと PIM の厳格な制御を組み合わせて防御する

### 次回予告

明日は「ID ガバナンスの総合設計と自動化シナリオ」について学習します。

## 📚 参考資料・リソース

* Microsoft Learn: Microsoft Entra の監査ログとサインイン ログの保持期間

* Microsoft Learn: Microsoft Entra ID のログを Azure Monitor ログに統合する（診断設定の構成）

* Microsoft Learn: Microsoft Sentinel における Microsoft Entra ID のデータ コネクタと KQL サンプル クエリ