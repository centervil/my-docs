# AZ-700 (Microsoft Azure Network Engineer Associate) 30日間学習計画
## ～AWS実務経験者がEntra IDの次に押さえる、Azureネットワーク設計・実装の最短ルート～

本学習計画は、AWSでのインフラ・セキュリティ実務経験を持ち、SC-300を通じてMicrosoft Entra ID（旧Azure AD）の認証・認可基盤を習得した直後のエンジニアを対象としています。Azureネットワーク特有の概念（VNet、UDR、Private Link、Virtual WANなど）をAWSのVPCやTransit Gateway等と対比しながら体系的に理解し、AZ-700（Designing and Implementing Microsoft Azure Networking Solutions）合格レベルの実践力を30日間で身につけることを目的としています。

<course_context>
### 公式出題範囲（Skills measured）と比重・Day配分

Microsoft Learnの公式試験ガイドに基づく5つの出題領域と比重、および30日間のDay配分は以下の通りです。

1. **コアネットワークインフラストラクチャの設計と実装（Design and implement core networking infrastructure）：25〜30%**
   - 要約：IPアドレス設計（パブリック/プライベート）、Azure DNS・Private DNS・DNSフォワーダーによる名前解決、VNetピアリングとトラフィックルーティング（UDR、BGP、サービスエンドポイント等）。
   - 配分：**Day 1〜7（7日間）**

2. **接続サービスの設計、実装、および管理（Design, implement, and manage connectivity services）：20〜25%**
   - 要約：ハイブリッド接続アーキテクチャの選定、Azure VPN Gateway（S2S/P2S/Active-Active）、Azure ExpressRoute（Global Reach、FastPath、Direct）、Azure Virtual WAN（Virtual Hub、NVA統合）。
   - 配分：**Day 8〜13（6日間）**

3. **アプリケーション配信サービスの設計と実装（Design and implement application delivery services）：15〜20%**
   - 要約：Azure Load Balancer（SKU/Public/Internal）とTraffic Manager、Azure Application Gateway（リスナー、WAF、TLS終端）、Azure Front Door（グローバルルーティング、キャッシュ、WAF、URLリライト）。
   - 配分：**Day 14〜18（5日間）**

4. **Azureサービスへのプライベートアクセスの設計と実装（Design and implement private access to Azure services）：10〜15%**
   - 要約：Private Endpointの設計・DNS統合、VNetサービスエンドポイントの計画・構成、Azure Private Linkサービスの公開（プロバイダー/コンシューマー構成）。
   - 配分：**Day 19〜22（4日間）**

5. **Azureネットワークセキュリティサービスの設計と実装（Design and implement Azure network security services）：15〜20%**
   - 要約：NSGとASGの設計・適用、Azure FirewallおよびFirewall Manager（ポリシー、Secured Virtual Hub）、Azure Bastion、Network Watcher等による監視・トラブルシューティング。
   - 配分：**Day 23〜27（5日間）**

6. **横断演習・総復習**
   - 要約：5領域を横断する実践的なハブ＆スポーク／ゼロトラストネットワーク設計演習、模擬試験形式での弱点補強。
   - 配分：**Day 28〜30（3日間）**
</course_context>

<day_plans>
<day n="1">
テーマ: Azure VNetの基礎とIPアドレス設計（AWS VPCとの対比）
内容:
- Azure Virtual Network（VNet）とサブネットの構造を学び、AWS VPC（CIDR、サブネット分割、予約済みIPアドレス数の違い）と対比する。
- AzureのパブリックIPアドレス（Standard/Basic SKU、静的/動的、ゾーン冗長）とIPプレフィックスの仕様を整理する。
- 思考タスク: AWSではパブリック/プライベートサブネットをルートテーブル（IGWの有無）で区別するが、Azure VNetのデフォルトのアウトバウンド接続とサブネット設計では何が異なるか言語化する。
</day>

<day n="2">
テーマ: VNetピアリングと仮想ネットワーク間の通信設計
内容:
- 同一リージョン内およびグローバルVNetピアリングの構成手順と制約（アドレス空間の重複不可、推移的ルーティングの非サポート）を学ぶ。
- ゲートウェイ通過（Gateway Transit）とリモートゲートウェイの使用設定を理解する。
- 思考タスク: ハブ＆スポーク構成において、スポーク間の通信を直接ピアリングではなくハブ経由にする理由と、必要なルーティング設定を整理する。
</day>

<day n="3">
テーマ: Azure DNSとパブリック名前解決
内容:
- Azure DNSのパブリックDNSゾーンの作成、レコード管理、委任の仕組みを学ぶ。
- Azure DNSのエイリアスレコード（IPアドレス変更への自動追従）とSLA・制限事項を確認する。
- 思考タスク: Entra IDのカスタムドメイン検証や外部公開Webアプリの名前解決において、Azure DNSを使うメリットと運用上の注意点をまとめる。
</day>

<day n="4">
テーマ: Azure Private DNSとハイブリッド名前解決（DNS Private Resolver）
内容:
- Azure Private DNSゾーンとVNetリンク（自動登録の有無）の仕組みを学ぶ。
- Azure DNS Private Resolver（受信エンドポイント・送信エンドポイント・転送ルールセット）を用いたオンプレミスとの双方向名前解決を理解する。
- 思考タスク: 従来のDNSフォワーダーVM（IaaS）とDNS Private Resolver（PaaS）を比較し、可用性・コスト・運用負荷の観点から選定基準を作成する。
</day>

<day n="5">
テーマ: ユーザー定義ルート（UDR）とシステムルートの理解
内容:
- Azureのデフォルトシステムルートと、カスタムルートテーブル（UDR）によるネクストホップ（Virtual Appliance、VNet、Internet、None）の制御を学ぶ。
- ルートの優先順位（最長プレフィックス一致、UDR > BGP > システムルート）を確認する。
- 思考タスク: NVA（Network Virtual Appliance）へトラフィックを強制転送（Force Tunneling）する際、非対称ルーティングを防ぐためにどのサブネットにどのUDRを割り当てるべきか図解する。
</day>

<day n="6">
テーマ: BGPとAzure Route Server
内容:
- Azure環境におけるBGPの役割（VPN/ExpressRouteでの動的経路交換）とASNの制限を学ぶ。
- Azure Route Serverの仕組みと、SD-WAN/NVAとExpressRoute/VPN Gateway間でのBGP経路交換パターンを理解する。
- 思考タスク: UDRの手動管理からAzure Route Serverによる動的ルーティングへ移行すべき規模・要件の境界線を考察する。
</day>

<day n="7">
テーマ: コアネットワークの総合演習（VNet・DNS・ルーティング）
内容:
- ハブ＆スポーク型のVNet、Private DNS、UDRを組み合わせた基本構成を設計する。
- VNetフローログや有効なルート（Effective Routes）の確認手順を復習する。
- 思考タスク: 領域1（25〜30%）の頻出トラブル（ピアリング接続不可、名前解決失敗、UDRによる通信断）の原因切り分けフローチャートを作成する。
</day>

<day n="8">
テーマ: ハイブリッド接続アーキテクチャの選定（VPN vs ExpressRoute）
内容:
- Site-to-Site（S2S）VPN、Point-to-Site（P2S）VPN、ExpressRouteの帯域幅・遅延・暗号化・コストの違いを比較する。
- 要件に応じたハイブリッド接続方式の選定パターンを学ぶ。
- 思考タスク: 金融系ワークロードで「専用線並みの低遅延」と「IPsecによる暗号化」の両方が求められた場合、どのような構成（ExpressRoute上のVPNなど）が最適か検討する。
</day>

<day n="9">
テーマ: Azure VPN Gateway（S2S・Active-Active構成）
内容:
- VPN GatewayのSKU（VpnGw1〜5、AZ対応）とGatewaySubnetの要件を学ぶ。
- Active-Standby構成とActive-Active構成の違い、BGP有効化、ローカルネットワークゲートウェイの設定を理解する。
- 思考タスク: オンプレミス側のVPN装置が1台のみの場合と2台冗長の場合で、Azure側のActive-Active構成とBGPピアリングがどう変わるか整理する。
</day>

<day n="10">
テーマ: Point-to-Site（P2S）VPNとEntra ID認証の統合
内容:
- P2S VPNのプロトコル（OpenVPN、IKEv2、SSTP）と認証方式（証明書、RADIUS、Microsoft Entra ID）を学ぶ。
- SC-300の知識を活かし、Entra ID認証＋条件付きアクセスを用いたP2S VPNのアクセス制御を理解する。
- 思考タスク: 従業員のリモートワーク環境において、P2S VPNの認証にEntra IDを採用した場合のセキュリティ上のメリット（MFA、デバイス準拠チェック等）を整理する。
</day>

<day n="11">
テーマ: Azure ExpressRouteの基礎とルーティング
内容:
- ExpressRoute回線のプロビジョニングフロー（サービスプロバイダー、ピアリングロケーション、SKU：Local/Standard/Premium）を学ぶ。
- AzureプライベートピアリングとMicrosoftピアリングの用途の違いを理解する。
- 思考タスク: ExpressRouteのMicrosoftピアリングを使うケースと、パブリックインターネット経由でMicrosoft 365等へアクセスするケースの違いを明確にする。
</day>

<day n="12">
テーマ: ExpressRouteの高度な機能（Global Reach・FastPath・Direct）
内容:
- ExpressRoute Global Reach（オンプレミス拠点間のMicrosoftバックボーン経由接続）の仕組みを学ぶ。
- ExpressRoute FastPath（ゲートウェイをバイパスしてVMへ直接通信）とExpressRoute Direct（10Gbps/100Gbps直接接続）の要件・制限を確認する。
- 思考タスク: FastPathを有効化してもバイパスされないトラフィック（UDRやVNetピアリング等）の制約を確認し、適用可能なシナリオを判断する。
</day>

<day n="13">
テーマ: Azure Virtual WANアーキテクチャ
内容:
- Virtual WAN（Basic/Standard）の概念、Virtual Hub、ハブ間接続（Any-to-Anyトランジット）を学ぶ。
- Virtual HubへのS2S/P2S VPN、ExpressRoute、NVAの統合とルーティングインテント（Routing Intent）を理解する。
- 思考タスク: 従来のハブ＆スポーク（VNetピアリング＋UDR）とAzure Virtual WANのどちらを採用すべきか、拠点数・運用体制の観点から比較表を作成する。
</day>

<day n="14">
テーマ: Azure Load Balancer（L4）の設計と実装
内容:
- Azure Load BalancerのSKU（Basic/Standard）とパブリック/内部（Internal）の違いを学ぶ（AWS NLBとの対比）。
- バックエンドプール、正常性プローブ、負荷分散規則、アウトバウンド規則（SNATポート枯渇対策）を理解する。
- 思考タスク: Standard Load Balancerの内部構成において、バックエンドVMがインターネットへアウトバウンド通信できなくなる理由と解決策（NAT Gateway等）を説明する。
</day>

<day n="15">
テーマ: Azure Traffic Manager（DNSベースのグローバル負荷分散）
内容:
- Traffic Managerのルーティング方法（Priority、Weighted、Performance、Geographic、Multivalue、Subnet）を学ぶ（AWS Route 53との対比）。
- エンドポイント監視とフェイルオーバーの仕組み、TTLの影響を理解する。
- 思考タスク: 日本と欧州にデプロイされたWebアプリに対し、ユーザーを最寄りのリージョンへ誘導しつつ、障害時は自動フェイルオーバーさせる構成を設計する。
</day>

<day n="16">
テーマ: Azure Application Gateway（L7）とWAFの実装
内容:
- Application Gateway（v2 SKU、自動スケーリング、ゾーン冗長）のアーキテクチャを学ぶ（AWS ALBとの対比）。
- リスナー（マルチサイト、TLS終端）、バックエンド設定、パスベースルーティング、URLリライトを理解する。
- 思考タスク: Application GatewayのWAFポリシーにおいて、誤検知（False Positive）が発生した際のチューニング手順（除外ルール、カスタムルール）を整理する。
</day>

<day n="17">
テーマ: Azure Front Door（グローバルL7・CDN・WAF）
内容:
- Azure Front Door（Standard/Premium）の機能（Anycastによる高速化、キャッシュ、TLS終端、WAF、Private Linkオリジン統合）を学ぶ。
- Application GatewayとAzure Front Doorの併用パターン（Front Door → App Gateway → バックエンド）を理解する。
- 思考タスク: Traffic Manager + Application Gateway構成と、Azure Front Door単独構成のフェイルオーバー速度・セキュリティ・コストの違いを比較する。
</day>

<day n="18">
テーマ: アプリケーション配信サービスの選定演習
内容:
- 要件（L4 vs L7、リージョン内 vs グローバル、WAF要否、プライベートオリジン）に応じた負荷分散サービスの選定フローを復習する。
- TLS終端とエンドツーエンドTLSの設計パターンを確認する。
- 思考タスク: 「社内向けHTTPSアプリ」「グローバル公開ECサイト」「非HTTPのTCP独自プロトコル」の3ケースについて、最適なAzure配信サービス構成をそれぞれ決定する。
</day>

<day n="19">
テーマ: サービスエンドポイント（Service Endpoints）の設計と実装
内容:
- VNetサービスエンドポイントの仕組み（パブリックIPのままAzureバックボーン経由で最適化ルーティング）を学ぶ。
- サービスエンドポイントポリシーによるデータ持ち出し（Data Exfiltration）防止の仕組みを理解する。
- 思考タスク: サービスエンドポイントを有効化したサブネットからAzure Storageへアクセスする際、オンプレミスからのアクセスも許可したい場合に生じる制約を整理する。
</day>

<day n="20">
テーマ: Private Endpointの設計とDNS統合
内容:
- Private Endpointの仕組み（VNet内のプライベートIPをPaaSリソースに割り当て）を学ぶ（AWS PrivateLink / Interface VPC Endpointとの対比）。
- Private DNSゾーン（例：`privatelink.blob.core.windows.net`）との統合、およびオンプレミスからの名前解決フローを理解する。
- 思考タスク: サービスエンドポイントとPrivate Endpointの違いを「IPアドレス」「オンプレミスからの到達性」「NSGの適用可否」「コスト」の4軸で比較する。
</day>

<day n="21">
テーマ: Azure Private Linkサービスの公開
内容:
- Private Linkサービス（プロバイダー側）を作成し、Standard Load Balancer背後の自社サービスを別VNet・別テナントへプライベート公開する手順を学ぶ。
- エイリアスと承認フロー（自動/手動承認）、NAT IPの役割を理解する。
- 思考タスク: IPアドレス空間が重複している2つのVNet間でサービスを連携させる際、VNetピアリングではなくPrivate Linkサービスを使うべき理由を説明する。
</day>

<day n="22">
テーマ: プライベートアクセスの総合演習
内容:
- ハブ＆スポーク環境におけるPrivate Endpointの集約DNS設計（ハブVNetにPrivate DNSゾーンをリンク）を復習する。
- プライベートアクセス環境でのネットワークポリシー（NSG/UDRのPrivate Endpointへの適用設定）を確認する。
- 思考タスク: オンプレミスPCからPrivate Endpoint経由でAzure SQL Databaseに接続できない場合の確認ポイント（DNS解決、ファイアウォール、ルーティング）を列挙する。
</day>

<day n="23">
テーマ: NSG（ネットワークセキュリティグループ）とASGの設計
内容:
- NSGのステートフルな動作、5タプルルール、優先度、デフォルトルールを学ぶ（AWS Security GroupとNetwork ACLとの対比）。
- ASG（アプリケーションセキュリティグループ）を用いたマイクロセグメンテーションと、サービスタグの活用を理解する。
- 思考タスク: サブネットレベルとNICレベルの両方にNSGを割り当てた場合のトラフィック評価順序（インバウンド/アウトバウンド）を図解し、二重管理を避けるベストプラクティスをまとめる。
</day>

<day n="24">
テーマ: Azure Firewallの設計と実装
内容:
- Azure FirewallのSKU（Basic/Standard/Premium）と機能差（TLSインスペクション、IDPS、URLフィルタリング、Webカテゴリ）を学ぶ。
- Firewall Policyのルールコレクション（DNAT、ネットワーク、アプリケーション）の評価順序を理解する。
- 思考タスク: インターネット向けのアウトバウンド通信をすべてAzure Firewall経由に強制する場合のUDR設定と、Azure基盤通信（Windows UpdateやEntra ID等）への影響を整理する。
</day>

<day n="25">
テーマ: Azure Firewall ManagerとSecured Virtual Hub
内容:
- Azure Firewall Managerを用いた複数リージョン・複数VNetのFirewallポリシー一元管理（階層型ポリシー）を学ぶ。
- Virtual WANハブをSecured Virtual Hub化する構成とセキュリティパートナープロバイダー連携を理解する。
- 思考タスク: 親ポリシー（全社共通のセキュリティルール）と子ポリシー（各アプリチーム独自のルール）を設計する際、ルールの競合や上書きを防ぐ運用ルールを策定する。
</day>

<day n="26">
テーマ: Azure BastionとDDoS Protection
内容:
- Azure Bastion（Developer/Basic/Standard/Premium）の仕組みと、パブリックIPなしでのVMへのRDP/SSH接続を学ぶ。
- Azure DDoS Protection（IP保護 vs ネットワーク保護）の適用対象とメリットを確認する。
- 思考タスク: SC-300の知識を活かし、Entra IDのRBACとJust-In-Time (JIT) VMアクセス、Azure Bastionを組み合わせた特権管理の多層防御を設計する。
</day>

<day n="27">
テーマ: ネットワーク監視とトラブルシューティング（Network Watcher）
内容:
- Azure Network Watcherの機能（IPフロー検証、ネクストホップ、接続のトラブルシューティング、パケットキャプチャ、接続モニター）を学ぶ。
- NSGフローログ（v2）とTraffic Analyticsを用いたトラフィック可視化・異常検知を理解する。
- 思考タスク: 「特定のVMから外部APIへの通信がタイムアウトする」という障害に対し、Network Watcherのどの機能をどの順番で使って原因を特定するか手順書を作成する。
</day>

<day n="28">
テーマ: 横断演習① ハブ＆スポーク＋ゼロトラストネットワーク設計
内容:
- これまで学んだ5領域（VNet/DNS、VPN/ExpressRoute、App Gateway/Front Door、Private Endpoint、Azure Firewall/NSG/Bastion）を統合した本番想定アーキテクチャを設計する。
- インバウンド（Front Door → App Gateway → Private Endpoint/VM）とアウトバウンド（UDR → Azure Firewall）の通信経路をトレースする。
- 思考タスク: 設計したアーキテクチャにおいて、単一障害点（SPOF）になり得る箇所と、ゾーン冗長化（Availability Zones）による対策を洗い出す。
</day>

<day n="29">
テーマ: 弱点補強と試験対策（制約事項・SKU比較の総点検）
内容:
- 試験で問われやすい各サービスのSKU別機能差（LB Basic/Standard、App Gateway v2、Firewall Standard/Premium、Front Door Standard/Premium、Bastion各SKU）を総復習する。
- 落とし穴になりやすい制約（GatewaySubnetの最小サイズ、VNetピアリングの非推移性、Private EndpointのDNS設定など）を確認する。
- 思考タスク: 自分の知識の中で曖昧なサービスや仕様を3つピックアップし、公式ドキュメントの「制限事項（Limits / Constraints）」セクションを読み込んで整理する。
</day>

<day n="30">
テーマ: 総復習・模擬試験演習
内容:
- 模擬試験または公式練習問題（Microsoft Learn Practice Assessment）を時間配分を意識して通しで解く。
- 間違えた問題や迷った問題を5領域のいずれに属するか分類し、該当するDayのメモ・公式ドキュメントを再確認する。
- 思考タスク: 試験本番に向けて、長文シナリオ問題から「要件（遅延、セキュリティ、コスト、可用性）」を素早く抽出し、消去法で最適解を導く自分なりのチェックリストを完成させる。
</day>
</day_plans>
