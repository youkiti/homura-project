---
title: HOMURA project
lang: ja
---

<p class="lead-name">Human-Overseen Models for Unified Review Automation</p>

# AIが支え、人が確かめるシステマティックレビューへ

システマティックレビュー（SR）は、検索式の設計、スクリーニング、データ抽出のどの工程にも、専門の訓練と多くの人手が要ります。HOMURA project は、大規模言語モデルを使って、専門家でなくても妥当なSRに着手できる状態を目指します。AIに任せきりにはせず、AIを使った箇所と、人が確認した履歴を見えるようにします。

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
    <p><a href="sr-data/">SRデータの買い取り</a></p>
  </li>
  <li>
    <strong>3. 人が使って確かめる</strong>
    <p>SRを行う方に使っていただくランダム化比較試験で、有効性を確かめます。</p>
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

| 工程 | ツール |
| --- | --- |
| 検索式の設計 | [SR Query Builder](https://github.com/youkiti/sr-query-builder-plugin) |
| タイトル・抄録スクリーニング | [TiAb Review](https://github.com/youkiti/tiab-review-plugin) |
| データ抽出 | [SR Data Extraction](https://youkiti.github.io/sr-data-extraction-plugin/) |
| PRISMA 2020 のチェック | [PRISMA Checker](https://chatgpt.com/g/g-690d3c3487988191ac6a4870545c4bd3-prisma-checker-gpts)（ChatGPT 上で動きます） |

上の3つは、オープンソースで開発しています。

## お知らせ

- 2026-12-18　[パイロットRCTの研究参加者の応募を締め切りました](pilot-rct/)
- 2026-12-16　パイロットRCTの研究参加者の募集を始めました
- {{DATE}}　[SRデータの募集を始めました](sr-data/)

## 研究開発代表者・お問い合わせ

研究開発代表者　片岡裕貴（名古屋大学医学部附属病院 卒後臨床研修・キャリア形成支援センター）

お問い合わせ　HOMURA 研究班 事務担当　鈴木紀子（名古屋大学 総合医学教育センター）
suzuki.noriko.s2@f.mail.nagoya-u.ac.jp

---

本プロジェクトは、国立研究開発法人日本医療研究開発機構（AMED）の支援を受けています（課題管理番号 26rea522132h0001）。
