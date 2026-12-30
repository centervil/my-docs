# 2026-12-30 サイバーセキュリティニュースまとめ

## 主要ポイント

* 米CISAが「悪用が確認された脆弱性カタログ（KEV）」にGLPIやNu.Validatorなど4件を追加し、2027年1月1日を対応期限に指定
* LinuxのGNU C Library（glibc）に26年間潜んでいたローカル権限昇格の脆弱性「CVE-2026-136270（glib*hit）」が判明し、主要なディストリビューションのデフォルト環境でroot権限の取得が可能に
* Anomaliの調査により、人間の監視下で重大なセキュリティインシデント時に自動化されたAIシステムに行動を許可する組織が前年比9%から40%へと急増したことが判明

## 脆弱性・脅威動向（CISA KEV）

米サイバーセキュリティインフラストラクチャセキュリティ庁（CISA）は現地時間2026年12月29日、悪用が確認された脆弱性カタログ（KEV）に新たに4件の脆弱性を追加した。対象はIT資産管理ソフト「GLPI」およびそのプラグイン「GenericObject」、ウェブ文書検証ツール「Nu.Validator」、設備監視システム「CAREL boss Supervisors」であり、米行政機関に対して2027年1月1日までの対応と侵害調査を求めている。

## OS・ソフトウェア脆弱性（Linux glibc）

GNU C Library（glibc）において、26年前から存在していたローカル権限昇格の脆弱性「CVE-2026-136270」（通称「glib*hit」）が報告された。Wakefieldの研究者らがAIエージェントを用いて文字セット処理のテストを行い発見したもので、glibc 2.32以降および言語翻訳ファイルが導入された環境において、特権のないローカル攻撃者がroot権限を取得できる。

## セキュリティ運用・AI活用動向

Anomaliが実施した調査によると、人間の監視下において重大なセキュリティインシデント発生時に自動化されたAIシステムが対処行動をとることを許可している組織の割合が、前年の9%から40%へと大幅に増加していることが明らかになった。

---

# 2026-12-30 サイバーセキュリティニュース詳細

## ニュース紹介

### 1. 脆弱性悪用リストに4件追加、対応期限は元日 - 米当局

米CISAは現地時間2026年12月29日、前日28日の3件に続き、「悪用が確認された脆弱性カタログ（KEV）」に4件の脆弱性を追加し、米行政機関の対応期限を2027年1月1日に指定した。追加されたのは、TeclibのIT資産管理ソフト「GLPI」の脆弱性「CVE-2020-15175」（認証なしでアクセス制御用ファイルが削除され、ログやセッション情報が窃取されるおそれ）、GLPI向けプラグイン「GenericObject」のコードインジェクション「CVE-2026-52728」（認可処理の不備と組み合わせて認証なしにコード実行される攻撃を確認）、ウェブ文書検証ツール「Nu.Validator」の任意のコマンド実行「CVE-2026-161211」（2026年12月22日に修正版「26.12.22」公開済み）、および冷凍冷蔵・空調設備監視用「CAREL boss Supervisors」の脆弱な認証情報に関する問題「CVE-2026-149358」である。

[出典: Security NEXT - 脆弱性悪用リストに4件追加、対応期限は元日 - 米当局](https://www.security-next.com/194827)

### 2. 26-year-old Linux glibc flaw gives hackers root on most distros

GNU C Library（glibc）に26年間潜んでいた高深刻度のローカル権限昇格脆弱性「CVE-2026-136270」（通称「glib*hit」）により、主要なLinuxディストリビューションのデフォルト環境で非特権ユーザーがroot権限を取得できることが明らかになった。Wakefieldのセキュリティ研究者らが先月、AIエージェントを用いて文字セット処理をテストした際に発見し、未公開のPoCエクスプロイトを作成した。Debian（11〜13）、Ubuntu Desktop（20.04〜26.04）、RHEL（8および9）、Fedora 45 Workstation、Amazon Linux 2023、openSUSE Leap 15.6、Arch Linuxのデフォルト構成でroot取得が確認されている。一方、muslを使用するAlpine Linuxや、言語パックのない最小構成のUbuntuサーバー／クラウドイメージ、ローカライズファイルを省いた標準コンテナイメージの多くは影響を受けない。

[出典: BleepingComputer - 26-year-old Linux glibc flaw gives hackers root on most distros](https://www.bleepingcomputer.com/news/linux/26-year-old-linux-glibc-flaw-gives-hackers-root-on-most-distros/)

### 3. Organizations allowing automated AI systems to act during high-impact security incidents jump to 40%

Anomaliの調査により、人間の監視を伴う形で、重大なセキュリティインシデント発生時に自動化されたAIシステムが実際に行動することを許可する組織が、前年比で9%から40%へと急増したことが判明した。セキュリティ運用の現場において、AIによる意思決定および自動対応への信頼と導入が急速に進んでいる現状が示されている。

[出典: CDO Magazine - Organizations allowing automated AI systems to act during high-impact security incidents jump to 40%](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHsKo83nLHSW6VVzhnBAmdqVJOOrZmfccaX04znAt_5EoA47LztmLWEPnTbf0QWuIz_ZWjXXyz83-JjnP2Tk8kLe02dT5yBlQXB-REJChNx56D4Y0GbF192JwIdqAPkhf0vzIAi8VD23TMpJvr8mSIEMm0uYegX3W72ihy77k9OoqCvk-VSAMgDKAB3-rCOKkGgbNsRkoaw_3-5JTS4C1Hu7LVUQnWWjhARW3pDORobil5g_g==)

## 深掘り

### 長年潜伏したglibcの脆弱性「glib*hit」とAIによる脆弱性発見

「CVE-2026-136270（glib*hit）」は、26年間にわたり見過ごされてきたLinuxの基幹ライブラリにおける欠陥であり、AIエージェントが脆弱性発見に活用された点でも注目される。

#### 技術的メカニズムと悪用速度

このバグは、ユーザーがエラーメッセージの文字セットを選択できる環境変数 `OUTPUT_CHARSET` に起因する。研究者らのAIエージェントは、`su` コマンドがUTF-7で無効なオプションを報告する際の挙動をテストする過程で、パスワードプロンプトが表示される前にroot権限を取得した。Ubuntuでは1回の試行が数十ミリ秒で完了するため、250分の1の確率であっても数秒以内にroot化が可能である。最も遅いケースである実仮想マシン上のRHEL 9でも平均約30分で成功し、RHELおよびそのリビルド版ではglibc自体の翻訳ファイルが不要で、`util-linux` パッケージに含まれる `su` や `umount` 独自の翻訳ファイルのみで悪用が成立する。

#### 影響範囲の境界とコンテナ環境

影響を受けるのは glibc 2.32以降（または2020年のパーサー変更がバックポートされた環境）かつ言語翻訳がインストールされているLinuxデバイスである。そのため、デスクトップ版や標準的なディストリビューションの多くが該当する一方、C標準ライブラリにmuslを採用するAlpine Linuxや、言語パックを含まない最小構成のサーバー／クラウドイメージ、標準的なコンテナイメージの大半は影響を受けない。

### 関連知識

本日のニュースに関連する重要な用語や背景知識を整理する。

#### 用語解説

* **KEV（Known Exploited Vulnerabilities Catalog）**: 米CISAが管理する、実際の攻撃での悪用が確認された脆弱性の一覧。米連邦行政機関には期限内の修正と侵害調査が義務付けられる。
* **glibc（GNU C Library）**: 多くのLinuxディストリビューションで標準的に採用されているC標準ライブラリ。システムコールや基本機能を提供するため、脆弱性の影響範囲が極めて広い。
* **OUTPUT_CHARSET**: glibc等において、出力メッセージの文字セットを指定するために使用される環境変数。

#### 今後の展望

CISA KEVに追加された脆弱性については、年末年始の休暇期間と重なる2027年1月1日が期限に設定されており、対象製品（GLPI、Nu.Validator、CAREL boss Supervisors）の運用者は速やかなパッチ適用と侵害有無の確認が求められる。また、AIエージェントによる脆弱性探索が26年前のバグを突き止めた事例と、インシデント対応におけるAIの自律行動許可率40%への急増は、攻撃・防御双方でAI活用が実戦段階に移行していることを示している。

## 結論

2026年12月30日のセキュリティ動向は、CISAによる緊急性の高い悪用済み脆弱性への対応要請、OSの根幹であるglibcにおける長年の権限昇格バグの発覚、そしてセキュリティ運用・研究の両面におけるAI活用の急速な拡大という3つの側面から、継続的なパッチ管理と自動化・AI時代の新たな防御体制の重要性を浮き彫りにしている。

## 主要引用

* "For 26 years, any user on most Linux systems could pick the character set su uses for its error messages. Our agents got root, before any password prompt, while testing how it reported an invalid option in UTF-7"（Wakefieldの研究者ら / BleepingComputer）
* "On Ubuntu each try takes tens of milliseconds, so even 1 in 250 means root within seconds. The slowest case, RHEL 9 on a real VM, takes about half an hour on average"（Wakefieldの研究者ら / BleepingComputer）
* "An Anomali survey found that organizations allowing automated AI systems to act during high-impact security incidents under human oversight jumped from 9% to 40% year-over-year."（CDO Magazine）
