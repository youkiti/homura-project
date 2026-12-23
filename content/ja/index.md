---
title: HOMURA project
lang: ja
---

<p class="lead-name">Human-Overseen Models for Unified Review Automation</p>

# 時間は減らす。質は落とさない。

システマティックレビュー（SR）は、検索式の設計、スクリーニング、データ抽出のどの工程にも、専門の訓練と多くの人手が要ります。HOMURA project は、大規模言語モデルを使い、人が確かめながら進めるSRの方法を作ります。

## 研究の全体像

<ol class="steps" role="list">
  <li>
    <strong>1. ツールを作る</strong>
    <p>検索式の設計、スクリーニング、データ抽出などを支援するツールを開発します。</p>
    <p><a href="#tools">ツールの一覧</a></p>
  </li>
  <li>
    <strong>2. 性能を測る</strong>
    <p>過去のSRの記録からベンチマークを作り、ツールの性能を測ります。</p>
    <p><a href="sr-data/">SRデータの買い取り</a>、<a href="#papers">論文</a></p>
  </li>
  <li>
    <strong>3. 人が使って確かめる</strong>
    <p>SRを行う方に使っていただくランダム化比較試験で、有効性を確かめます。この試験のデータを加えて、新たなベンチマークを作成します。</p>
    <p><a href="pilot-rct/">パイロットRCT</a></p>
  </li>
</ol>

## いま進めていること

<div class="cards">
  <section class="card">
    <p class="badge badge-open">{{STATUS}}</p>
    <h3>SRデータの買い取り</h3>
    <p>過去に実施されたSRの記録を、研究者から買い取っています。ツールの性能を測るベンチマークの材料にします。</p>
    <dl>
      <dt>対象</dt><dd>2026年9月7日より前に完了した、出版済みのSR（ほかにも条件があります）</dd>
      <dt>対価</dt><dd>1本 15,000円（全体で100本まで）</dd>
      <dt>公開</dt><dd>プロトコルと、判定・データ抽出・リスク・オブ・バイアスのデータを CC BY 4.0 で公開する予定</dd>
    </dl>
    <p class="card-link"><a href="sr-data/">条件と申し込み方法を見る</a></p>
  </section>
  <section class="card">
    <p class="badge">参加者の応募は終了</p>
    <h3>パイロットRCT</h3>
    <p>AIを使って1名で行うSRの作業と、AIを使わずに2名で行う作業を、ランダム化比較試験で比べます。</p>
    <dl>
      <dt>参加者</dt><dd>SRの作業経験がある方 10名</dd>
      <dt>日程</dt><dd>2027年2月12日〜14日（大阪、合宿形式）</dd>
      <dt>調べること</dt><dd>作業時間、正確さ、試験を計画どおり実施できるか</dd>
      <dt>試験登録</dt><dd><a href="https://clinicaltrials.gov/study/NCT07997041">NCT07997041</a></dd>
    </dl>
    <p class="card-link"><a href="pilot-rct/">試験の概要を見る</a></p>
  </section>
</div>

<h2 id="tools">ツール</h2>

| 工程 | ツール | コード・論文 |
| --- | --- | --- |
| 検索式の設計 | [SR Query Builder](https://youkiti.github.io/sr-query-builder-plugin/) | [GitHub](https://github.com/youkiti/sr-query-builder-plugin) |
| タイトル・抄録スクリーニング | [TiAb Review](https://youkiti.github.io/tiab-review-plugin/) | [GitHub](https://github.com/youkiti/tiab-review-plugin)、[論文](https://doi.org/10.48550/arXiv.2604.08602) |
| データ抽出 | [SR Data Extraction](https://youkiti.github.io/sr-data-extraction-plugin/) | [GitHub](https://github.com/youkiti/sr-data-extraction-plugin)、[論文](https://doi.org/10.48550/arXiv.2612.27714) |
| PRISMA 2020 のチェック | [PRISMA Checker](https://github.com/youkiti/PRISMA-AI-Share/blob/main/prompts/prisma_checker_prompt.md)（AIに貼って使うプロンプト） | [GitHub](https://github.com/youkiti/PRISMA-AI-Share)、[論文](https://doi.org/10.1016/j.ijmedinf.2026.106561) |

上の3つは、オープンソースで開発しています。

### PRISMA Checker の使い方

ChatGPT の GPTs 版は終了しました。いまは、公開しているプロンプトを、ChatGPT、Claude、Gemini などのAIに貼って使います。

1. [プロンプトのページ](https://github.com/youkiti/PRISMA-AI-Share/blob/main/prompts/prisma_checker_prompt.md)を開き、「Prompt」の枠の中をすべてコピーします。
2. お使いのAIで新しいチャットを開き、コピーしたプロンプトを貼って送ります。
3. 次のメッセージの1行目に `TARGET: main` と書き、続けて論文の全文を貼ります。PDFを添付できるAIなら、添付でも構いません。
4. PRISMA 2020 の項目ごとに、yes / no の判定と短い理由が表で返ります。

抄録は別に調べます。1行目を `TARGET: abstract` に替えて、抄録だけを貼ってください。

判定は参考です。必ず人が確かめてください。未発表の原稿は、お使いのAIのデータの扱いを確かめてから貼ってください。

<h2 id="papers">論文</h2>

### AIは2人目のレビュアーになれるか（査読前の論文）

[Large language models as the second reviewer for de novo systematic reviews](https://doi.org/10.21203/rs.3.rs-12162537/v1)（Research Square、2026年12月23日公開）

タイトル・抄録スクリーニングで、2人目のレビュアーをAIに替える方法を検証しました。

- 実際に2名が判定した10件のレビューのデータでは、組み入れられた報告のうち2名とも判定していた335報を、1名とAIの組み合わせはすべて拾いました。2名では314報でした。一方、全文の確認に進む件数は2.3倍に増えました。
- 61件のレビューでのシミュレーションでは、目標の感度95%に届いたのは、人とAIの誤りが互いに独立なら60件、似た誤りをするなら57件でした。事前に決めた基準は59件以上です。

実際のレビューで使えるかは、これから前向きの研究で確かめる必要があります。

### ツールの論文

- [TiAb Review Plugin: A Browser-Based Tool for AI-Assisted Study Selection in Systematic Reviews](https://doi.org/10.48550/arXiv.2604.08602)（arXiv、査読前）
- [SR Data Extraction Plugin: A Browser-Based Tool for AI-Assisted Data Extraction with Source Highlighting and Human Verification in Systematic Reviews](https://doi.org/10.48550/arXiv.2612.27714)（arXiv、査読前）
- [Large language models for automated PRISMA 2020 adherence checking](https://doi.org/10.1016/j.ijmedinf.2026.106561)（International Journal of Medical Informatics）

<h2 id="news">お知らせ</h2>

- 2026-12-23　[AIを2人目のレビュアーにする方法を検証した論文を、プレプリントで公開しました](https://doi.org/10.21203/rs.3.rs-12162537/v1)
- 2026-12-18　[パイロットRCTの研究参加者の応募を締め切りました](pilot-rct/)
- 2026-12-17　[SR Data Extraction の論文を arXiv で公開しました](https://doi.org/10.48550/arXiv.2612.27714)
- 2026-12-16　パイロットRCTの研究参加者の募集を始めました
- {{DATE}}　[SRデータの募集を始めました](sr-data/)

## 研究開発代表者・お問い合わせ

研究開発代表者　片岡裕貴（名古屋大学医学部附属病院 卒後臨床研修・キャリア形成支援センター）

お問い合わせ　HOMURA 研究班 事務担当　鈴木紀子（名古屋大学 総合医学教育センター）
suzuki.noriko.s2@f.mail.nagoya-u.ac.jp

---

本プロジェクトは、国立研究開発法人日本医療研究開発機構（AMED）の支援を受けています（課題管理番号 26rea522132h0001）。
