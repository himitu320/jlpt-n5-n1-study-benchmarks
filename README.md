# JLPT N5–N1 Study Benchmarks — Open Dataset

Open, structured reference data for JLPT learners, teachers, researchers, and developers: passing totals, sectional cutoffs, approximate vocabulary/kanji/grammar scope, study-hour ranges, and an index of 60 confusable grammar pairs.

- Version: 2026-12-27
- License: CC BY 4.0 — https://creativecommons.org/licenses/by/4.0/
- Publisher: Aptenyo — https://jlpt.aptenyo.com/
- 日本語 / 繁體中文: see the Japanese and Traditional Chinese links in the grammar index below.

> Compiled from publicly published JLPT scoring guidelines and learner study-hour ranges. Aptenyo is an independent educational app publisher not affiliated with JLPT. Scores are scaled scores, not a fixed number of points per question. Study-hour ranges are planning benchmarks, not a promise of any individual result.

## Files

- `data/jlpt-n5-n1-benchmarks.json` — source JSON synced from https://jlpt.aptenyo.com/data/jlpt-n5-n1-benchmarks.json
- `data/jlpt-60-confusable-grammar.json` — source JSON synced from https://jlpt.aptenyo.com/data/jlpt-60-confusable-grammar.json
- `data/jlpt-n5-n1-benchmarks.csv` — UTF-8 CSV converted from the benchmarks JSON
- `data/jlpt-60-confusable-grammar.csv` — UTF-8 CSV converted from the grammar JSON

## N5–N1 passing totals and sectional cutoffs

| Level | Max | Passing total | Sectional cutoffs | Duration (min) | Approx. vocab | Approx. kanji | Approx. grammar | Study hours (kanji background) | Study hours (non-kanji background) |
|---|---:|---:|---|---:|---:|---:|---:|---|---|
| N5 | 180 | 80 | Language Knowledge (Vocabulary/Grammar) & Reading 38/120; Listening 19/60 | 90 | 800 | 100 | 80 | 150-300 | 325-600 |
| N4 | 180 | 90 | Language Knowledge (Vocabulary/Grammar) & Reading 38/120; Listening 19/60 | 115 | 1500 | 300 | 200 | 300-500 | 575-1000 |
| N3 | 180 | 95 | Language Knowledge (Vocabulary/Grammar) 19/60; Reading 19/60; Listening 19/60 | 140 | 3700 | 650 | 400 | 600-950 | 950-1700 |
| N2 | 180 | 90 | Language Knowledge (Vocabulary/Grammar) 19/60; Reading 19/60; Listening 19/60 | 155 | 6000 | 1000 | 600 | 1000-1600 | 1600-2800 |
| N1 | 180 | 100 | Language Knowledge (Vocabulary/Grammar) 19/60; Reading 19/60; Listening 19/60 | 170 | 10000 | 2000 | 750 | 1700-2600 | 3000-4800 |

The key point many learners miss: reaching the passing total is not enough by itself. Every sectional cutoff must also be met. For N1–N3 that means at least 19/60 in each of the three sections; for N4–N5 it means at least 38/120 in Language Knowledge + Reading and at least 19/60 in Listening.

## 60 confusable grammar pairs — complete index

| # | Level | Pattern A | Pattern B | Japanese difference | Link |
|---:|---|---|---|---|---|
| 1 | N3 | わけがない | はずがない | どちらも強い否定を表しますが、「わけがない」は常識や強い主観による全面否定、「はずがない」は根拠や状況からの論理的な推測による否定です。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/wake-ga-nai-vs-hazu-ga-nai/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/wake-ga-nai-vs-hazu-ga-nai/) |
| 2 | N3 | によって | によると | 「によって」は手段・原因・受身の動作主・個別差を表し、「によると」は「〜そうだ」等と組んで情報源（伝聞）を示します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/ni-yotte-vs-ni-yoru-to/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/ni-yotte-vs-ni-yoru-to/) |
| 3 | N3 | うちに | あいだに | 「うちに」は状態が変わらない前の行動や、進行中の自然な変化を表します。「あいだに」は単にある期間内に起きた出来事を客観的に述べます。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/uchi-ni-vs-aida-ni/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/uchi-ni-vs-aida-ni/) |
| 4 | N4 | ために | ように | 目的を表すとき、「ために」は意志動詞＋前後同一主語、「ように」は無意志動詞（可能形・ない形など）や前後で主語が異なるときに使います。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/tame-ni-vs-you-ni/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/tame-ni-vs-you-ni/) |
| 5 | N3 | わけではない | わけがない | 「わけではない」は部分否定（必ずしもそうではない）、「わけがない」は全面否定（絶対にあり得ない）です。JLPT の最頻出ひっかけペアです。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/wake-dewa-nai-vs-wake-ga-nai/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/wake-dewa-nai-vs-wake-ga-nai/) |
| 6 | N4 | ばかり | だけ | 「だけ」は客観的な限定、「ばかり」は同じことばかり繰り返す・偏っていることへの話し手の不満や呆れを表しやすいのが違いです。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/bakari-vs-dake/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/bakari-vs-dake/) |
| 7 | N3 | たところだ | たばかりだ | 「たところだ」は客観的に直前（数秒〜数分前）に終わったこと、「たばかりだ」は数週間・数か月前でも話し手が主観的に「まだ間もない」と感じることに使います。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/tokoro-da-vs-bakari-da/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/tokoro-da-vs-bakari-da/) |
| 8 | N4 | から | ので | 「から」は話し手の主観的な理由・主張に向き、文末に命令や勧誘が来られます。「ので」は客観的な因果関係で丁寧・柔らかい印象になり、強い命令とは合いにくいです。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/kara-vs-node/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/kara-vs-node/) |
| 9 | N2 | にもかかわらず | くせに | どちらも逆接ですが、「にもかかわらず」は客観的で硬い書き言葉、「くせに」は話し手の非難・軽蔑を含む話し言葉です。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/ni-mo-kakawarazu-vs-kuseni/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/ni-mo-kakawarazu-vs-kuseni/) |
| 10 | N2 | ものの | ながら（も） | 「ものの」は「ある事実を認めつつ、期待に反する結果になる」逆接、「ながら（も）」は相反する状態が同時に成り立っていることを表します。接続も大きく異なります。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/mono-no-vs-nagara/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/mono-no-vs-nagara/) |
| 11 | N2 | にかけては | に関して（は） | 「にかけては」は特定の分野での優れた能力を高く評価する表現、「に関して」は「〜について」の硬い表現で中立です。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/ni-kakete-wa-vs-ni-kanshite/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/ni-kakete-wa-vs-ni-kanshite/) |
| 12 | N2 | をめぐって | にわたって | 「をめぐって」は一つのテーマを中心に対立・議論が起きること、「にわたって」は時間・空間・範囲の広さや長さを表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/wo-megutte-vs-ni-watatte/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/wo-megutte-vs-ni-watatte/) |
| 13 | N2 | ざるを得ない | ないわけにはいかない | どちらも「仕方なく〜する」ですが、「ざるを得ない」は客観的な状況に迫られたやむを得ない判断、「ないわけにはいかない」は義理・立場・常識上の義務感が強く出ます。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/zaru-wo-enai-vs-nai-wake-niwa-ikanai/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/zaru-wo-enai-vs-nai-wake-niwa-ikanai/) |
| 14 | N2 | に違いない | に相違ない | 意味はほぼ同じ強い確信ですが、「に違いない」は日常会話から文章まで幅広く使え、「に相違ない」は論文・報道・公式見解などの非常に硬い書き言葉に限られます。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/ni-chigainai-vs-ni-souinai/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/ni-chigainai-vs-ni-souinai/) |
| 15 | N2 | 次第（動詞ます形） | 次第だ／次第で（名詞） | 「動詞ます形＋次第」は「〜したらすぐ」（ビジネス頻出）、「名詞＋次第だ／次第で」は「〜によって決まる」という意味になり、接続と意味がまったく異なります。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/shidai-da-vs-shidai-de/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/shidai-da-vs-shidai-de/) |
| 16 | N2 | どころか | どころではない | 「どころか」は「Aどころか、実際はもっと極端／逆のBだ」という対比、「どころではない」は「そんな余裕や状況ではない」という強い否定です。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/dokoroka-vs-dokoro-dewa-nai/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/dokoroka-vs-dokoro-dewa-nai/) |
| 17 | N2 | っぱなし | きり（だ） | 「っぱなし」は本来戻すべき状態を放置していること、「たきり」はある動作の後、ずっと次の展開がないことを表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/ppanashi-vs-kiri/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/ppanashi-vs-kiri/) |
| 18 | N3 | ながら（同時） | ついでに | 「ながら」は2つの動作を同時に行うこと、「ついでに」は本来の目的の機会を利用して別の用事も済ませることです。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/nagara-vs-tsuide-ni/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/nagara-vs-tsuide-ni/) |
| 19 | N3 | として | にとって | 「として」は立場・資格・役割を表し、「にとって」は「その人の立場から見るとどうか」という評価・判断の基準を示します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/to-shite-vs-ni-totte/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/to-shite-vs-ni-totte/) |
| 20 | N3 | について | に対して | 「について」は話す・調べる・書くなどのテーマを示し、「に対して」は相手に向けた態度・行動や、2つの事柄の対比を表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/ni-tsuite-vs-ni-taishite/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/ni-tsuite-vs-ni-taishite/) |
| 21 | N3 | おかげで | せいで | 「おかげで」は良い結果への感謝、「せいで」は悪い結果への不満・責任転嫁を表します。結果のプラス・マイナスで明確に使い分けます。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/okage-de-vs-sei-de/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/okage-de-vs-sei-de/) |
| 22 | N4 | ことにする | ことになる | 「ことにする」は自分の意志による決定、「ことになる」は会社・規則・周囲の事情など外部で決まったこと（または控えめな報告）を表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/koto-ni-suru-vs-koto-ni-naru/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/koto-ni-suru-vs-koto-ni-naru/) |
| 23 | N4 | ようにする | ようになる | 「ようにする」は意識的な努力・心がけ、「ようになる」はできなかったことができるようになる等の状態・能力の変化を表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/you-ni-suru-vs-you-ni-naru/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/you-ni-suru-vs-you-ni-naru/) |
| 24 | N4 | てある | ておく | 「てある」は誰かが目的をもって行った結果の状態（〜が〜てある）、「ておく」は将来のための事前準備という行為そのもの（〜を〜ておく）を表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/te-aru-vs-te-oku/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/te-aru-vs-te-oku/) |
| 25 | N3 | らしい／ようだ | そうだ（樣態・傳聞） | 「ようだ」は自分の五感に基づく主観的判断、「らしい」は外部の情報や客観的根拠からの推定、「そうだ」はます形接続で見た目の様態、普通形接続で伝聞を表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/rashii-vs-you-da-vs-sou-da/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/rashii-vs-you-da-vs-sou-da/) |
| 26 | N3 | はずだ | べきだ | 「はずだ」は根拠に基づく論理的な予測・確信、「べきだ」は道徳的義務や強いアドバイス（〜するのが当然だ）を表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/hazu-da-vs-beki-da/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/hazu-da-vs-beki-da/) |
| 27 | N2 | ばかりに | せいで | どちらも悪い結果につながりますが、「ばかりに」は「たったそれだけの理由で、取り返しのつかない結果になった」という強い後悔・残念感を表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/bakari-ni-vs-sei-de/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/bakari-ni-vs-sei-de/) |
| 28 | N2 | だけに | だけあって | 「だけあって」は「さすが〜、期待通り素晴らしい」という高評価専用、「だけに」はプラスにもマイナスにも使え「〜だから余計に」を表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/dake-ni-vs-dake-atte/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/dake-ni-vs-dake-atte/) |
| 29 | N3 | はずがない | ことはない | 「はずがない」は根拠に基づく論理的な否定推量、「辞書形＋ことはない」は「〜する必要はない」と相手を安心させたり止めたりする表現です。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/hazu-ga-nai-vs-koto-wa-nai/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/hazu-ga-nai-vs-koto-wa-nai/) |
| 30 | N4 | つもりだ | 予定だ | 「つもりだ」は話し手個人の意志や心づもり、「予定だ」はスケジュールや客観的に決まっている計画（無生物主語も可）を表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/tsumori-vs-yotei/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/tsumori-vs-yotei/) |
| 31 | N4 | と／ば（自然・一般條件） | たら／なら（個別假設・承接話題） | 「と」は必然・操作（文末に意志不可）、「ば」は一般的条件、「たら」は個別・時間順の仮定、「なら」は相手の話題を受けて助言するときに使います。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/tara-vs-ba-vs-nara-vs-to/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/tara-vs-ba-vs-nara-vs-to/) |
| 32 | N3 | につれて | にしたがって | 「Aの変化に伴ってBも変わる」意味ではほぼ互換ですが、「にしたがって」の方がやや硬く、さらに「指示・規則を守る」という意味も持ちます。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/ni-tsurete-vs-ni-shitagatte/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/ni-tsurete-vs-ni-shitagatte/) |
| 33 | N4 | ている（自動詞狀態） | てある（他動詞刻意狀態） | 「自動詞＋ている」は目の前の状態を客観的に描写、「他動詞＋てある」は誰かが目的をもってそうした状態であることを含みます。自他動詞のペアが鍵です。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/te-iru-vs-te-aru-vs-te-shimau/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/te-iru-vs-te-aru-vs-te-shimau/) |
| 34 | N2 | わけにはいかない | わけではない | 「わけにはいかない」は立場・常識・気持ちから「そうすることはできない」、「わけではない」は「必ずしもそうではない」という部分否定です。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/wake-niwa-ikanai-vs-wake-dewa-nai/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/wake-niwa-ikanai-vs-wake-dewa-nai/) |
| 35 | N2 | ものだ（常識・感嘆・回憶） | ことだ（具體忠告・建議） | 「辞書形＋ものだ」は一般的な常識・あるべき姿（た形なら懐古）、「辞書形＋ことだ」は特定の目標に向けた具体的なアドバイス（〜するのが一番だ）に使います。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/mono-da-vs-koto-da/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/mono-da-vs-koto-da/) |
| 36 | N2 | に限る（最好莫過於） | に限らず（不僅限於） | 「に限る」は「〜が一番いい」という強いおすすめ、「に限らず」は「〜だけでなく広く他のものも」という範囲の拡大を表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/ni-kiwamari-vs-ni-kagiru/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/ni-kiwamari-vs-ni-kagiru/) |
| 37 | N2 | を通して／を通じて（媒介） | を通して／を通じて（整個期間） | 媒介を表すときはほぼ互換ですが、「を通して」は意図的な手段、「を通じて」は自然なきっかけや「一年を通じて」のような全期間用法でよく使われます。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/wo-tooshite-vs-wo-tsujite/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/wo-tooshite-vs-wo-tsujite/) |
| 38 | N2 | に基づいて | をもとに（して） | 「に基づいて」は規則・データ・事実に忠実に従う硬い表現、「をもとに」は材料やヒントを使って新しいものを作り上げる創作・加工のニュアンスです。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/ni-motozuite-vs-wo-moto-ni/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/ni-motozuite-vs-wo-moto-ni/) |
| 39 | N2 | に限って（偏偏在……／唯獨……絕不會） | に限らず（不僅限於） | 「に限って」は「よりによってその時に悪いことが起きる」または「あの人だけは絶対にしない」という限定・確信、「に限らず」は「〜だけでなく広く」を表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/ni-kagitte-vs-ni-kagirazu/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/ni-kagitte-vs-ni-kagirazu/) |
| 40 | N3 | というより | というものは | 「AというよりB」は「Aと言うよりBのほうが正確だ」という言い換え、「Aというものは」は「Aの本質はこうだ」と一般論・真理を述べる表現です。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/to-iu-yori-vs-to-iu-mono-da/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/to-iu-yori-vs-to-iu-mono-da/) |
| 41 | N1 | にあたって | に際して | どちらも改まった「〜のときに」ですが、「にあたって」は門出・開始など前向きな場面中心、「に際して」は中立で非常時・別れ・契約など幅広く使えます。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/ni-atatte-vs-ni-saishite/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/ni-atatte-vs-ni-saishite/) |
| 42 | N1 | を余儀なくされる | ざるを得ない | どちらも「やむを得ず〜する」ですが、「を余儀なくされる」は名詞に接続する報道・公文書向けの非常に硬い表現、「ざるを得ない」は動詞に接続します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/wo-yoginaku-sareru-vs-zaru-wo-enai/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/wo-yoginaku-sareru-vs-zaru-wo-enai/) |
| 43 | N1 | に耐えない（不堪……／不勝……） | にたえる（經得起……） | 「に耐えない（堪えない）」は「感謝・遺憾」につくと極度の感情、「見る・聞く」につくと「ひどすぎて見られない」の意味。肯定の「にたえる」は「十分な価値・強度がある」という意味です。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/ni-taenai-vs-ni-taeru/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/ni-taenai-vs-ni-taeru/) |
| 44 | N1 | 極まりない | の極み | 「極まりない」はな形容詞語幹につきマイナス評価が多く、「の極み」は名詞につき「感激の極み」「光栄の極み」などプラス・マイナス両方に使われます。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/kiwamarinai-vs-no-kiwami/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/kiwamarinai-vs-no-kiwami/) |
| 45 | N1 | てやまない | てならない | 「てやまない」は「願う・祈る・敬愛する」など限られた前向きな動詞について強い願いを表し、「てならない」は自然に湧き上がる感情・感覚全般に使えます。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/te-yamanai-vs-te-naranai/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/te-yamanai-vs-te-naranai/) |
| 46 | N1 | を禁じ得ない | ずにはおかない | 「を禁じ得ない」は感情名詞につき話し手自身の抑えられない感情を表し、「ずにはおかない」は動詞につき「必ず〜させる／必ず〜する」という強い必然・決意を表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/wo-kinji-enai-vs-zu-niwa-okanai/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/wo-kinji-enai-vs-zu-niwa-okanai/) |
| 47 | N1 | ないまでも | までもない | 「ないまでも」は「Aほどではないが、せめてBだ」という譲歩、「辞書形＋までもない」は「わざわざ〜する必要はない」という意味で接続も意味も別物です。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/nai-made-mo-vs-made-mo-nai/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/nai-made-mo-vs-made-mo-nai/) |
| 48 | N1 | と相まって | に伴って | 「と相まって」は2つの要素が互いに作用して効果や結果を強める表現、「に伴って」はある変化に連動して別の変化が起きる表現です。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/to-aimatte-vs-ni-tomonatte/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/to-aimatte-vs-ni-tomonatte/) |
| 49 | N1 | に至っては | に至るまで | 「に至っては」は最も極端・ひどい例を取り上げるとき、「に至るまで」は「AからBの細かい点まで全部」と範囲の広さ・徹底ぶりを表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/ni-itatte-wa-vs-ni-itaru-made/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/ni-itatte-wa-vs-ni-itaru-made/) |
| 50 | N1 | かたがた | がてら | どちらも「Aを兼ねてBする」ですが、「かたがた」は「お礼・ご挨拶・報告」など改まった社交表現専用、「がてら」は「散歩・買い物」など日常の移動ついでに使います。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/katagata-vs-gatera/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/katagata-vs-gatera/) |
| 51 | N1 | をもって（結束點・手段） | を皮切りに（開端起跑） | 「をもって」は公式な終了時点（または手段）を表し、「を皮切りに」は「Aを最初のきっかけにして次々と広がる」という始まりの表現です。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/wo-motte-vs-wo-kawakiri-ni/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/wo-motte-vs-wo-kawakiri-ni/) |
| 52 | N1 | ならでは（獨一無二） | だけあって（不愧是） | 「ならでは」は「他に真似できない独自の魅力」を表し名詞専用、「だけあって」は「評判や実績に見合う素晴らしさ」を表し動詞・形容詞にも接続します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/naradewa-vs-dake-atte/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/naradewa-vs-dake-atte/) |
| 53 | N1 | べく | んがため（に） | どちらも硬い目的表現ですが、「べく」は辞書形につき報道・ビジネス文で広く使われ、「んがため（に）」は未然形につき「何としてでも〜するために」という強い執念・重みが出ます。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/beku-vs-n-ga-tame/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/beku-vs-n-ga-tame/) |
| 54 | N1 | まじき（不該有的行為） | べからず（禁止標語） | 「まじき」は名詞を修飾して「立場上許されない〜」と強く非難する表現、「べからず」は文末で「〜してはいけない」と禁止を命じる表現です。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/majiki-vs-bekarazu/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/majiki-vs-bekarazu/) |
| 55 | N1 | たりとも（哪怕僅 1 單位也絕不） | だに（連想都沒想過） | 「たりとも」は「一秒・一円」など最小単位＋否定、「だに」は「想像・夢・考える」などについて「〜することさえない／〜するだけで」を表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/taritomo-vs-dani/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/taritomo-vs-dani/) |
| 56 | N1 | をよそに | を尻目に | 「をよそに」は心配・反対・噂などの周囲の声を気にせず行動すること、「を尻目に」は困っている人やライバルを横目で見ながら自分のことだけ進める・出し抜くニュアンスです。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/wo-yoso-ni-vs-wo-shirime-ni/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/wo-yoso-ni-vs-wo-shirime-ni/) |
| 57 | N1 | であれ（無論是何身分／對象） | にせよ／にしろ（即使假設／無論 A 或 B） | 「であれ」は名詞専用で例外を認めない強い譲歩、「にせよ／にしろ」は名詞だけでなく動詞・形容詞の普通形にもつき、仮定や並列の譲歩に幅広く使えます。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/de-are-vs-ni-seyo/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/de-are-vs-ni-seyo/) |
| 58 | N1 | かと思いきや（原以為……沒想到竟相反） | かと思うと（剛 A 立刻又 B） | 「かと思いきや」は予想が完全に裏切られる意外な展開、「たかと思うと」は直後にすぐ次の変化が起きる時間的な素早さを表します。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/ka-to-omoikiya-vs-ka-to-omou-to/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/ka-to-omoikiya-vs-ka-to-omou-to/) |
| 59 | N1 | ずくめ（清一色全是） | まみれ（沾滿髒污液體） | 「ずくめ」は色・良いこと・規則など全体がそれで統一されていること、「まみれ」は泥・汗・油・ほこりなど液体や粉が表面にべったり付いている状態に使います。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/zukume-vs-mamire/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/zukume-vs-mamire/) |
| 60 | N1 | が早いか（動作一完瞬間） | や否や（剛發生立刻） | どちらも「〜すると同時にすぐ」を表す硬い表現ですが、最大の試験ポイントは接続：「が早いか」は辞書形・た形どちらも可、「や否や」は辞書形専用です。 | [JA](https://jlpt.aptenyo.com/ja/grammar-compare/ga-hayai-ka-vs-ya-ina-ya/) / [繁中](https://jlpt.aptenyo.com/zh-tw/grammar-compare/ga-hayai-ka-vs-ya-ina-ya/) |

## Free Interactive Web Tools & No-Subscription Practice Apps

- Score calculator: https://jlpt.aptenyo.com/en/tools/jlpt-score-calculator/
- Level test: https://jlpt.aptenyo.com/en/tools/jlpt-level-test/
- Grammar compare: https://jlpt.aptenyo.com/en/grammar-compare/
- App comparison: https://jlpt.aptenyo.com/en/articles/best-jlpt-apps-comparison-2026/
- Apps: https://apps.aptenyo.com/en/

Aptenyo publishes separate single-skill JLPT apps for vocabulary (9,568 words), grammar (754 patterns), reading (600+ original questions), and listening (584 original questions). N5 starter content is free; N4–N1 is a one-time purchase with no subscription in the JLPT apps. Other tools suit other learners: Anki suits people who want to build their own decks, WaniKani suits kanji-focused SRS learners, Bunpro suits grammar SRS with community discussion, and Migii/Todaii suit learners who prefer an all-in-one subscription-style app. Choose by the skill you need to fix, not by habit.

## 2027 JLPT Grammar & Mock Exam Benchmarks (One-Time Purchase vs Subscription)

Verified public product specifications (checked 2026-12-29) for learners comparing no-subscription JLPT study apps and interactive 2027 exam planners:

| Category | Study Tool / Comparison Guide | Key Verified Specs | Direct Link |
| :--- | :--- | :--- | :--- |
| **JLPT Grammar (ZH-TW)** | 2027 日檢文法 App 實測比較（買斷免訂閱） | 754 N5–N1 grammar patterns, 60 confusable pairs, N5 free, one-time unlock | https://jlpt.aptenyo.com/zh-tw/articles/jlpt-grammar-apps-comparison-2027/ |
| **JLPT Grammar (JA)** | 2027年 JLPT 文法買い切りアプリ比較 | N5〜N1 全754文型・買い切り・N5無料 | https://jlpt.aptenyo.com/ja/articles/jlpt-grammar-apps-comparison-2027/ |
| **JLPT Grammar (EN)** | Best JLPT Grammar Apps (2027) | One-time purchase vs subscription breakdown (Aptenyo / Bunpro / Migii / Anki) | https://jlpt.aptenyo.com/en/articles/best-jlpt-grammar-apps-2027/ |
| **JLPT Mock Exams (ZH-TW)** | 2027 日檢模擬考 6 家實測比較 | 60 original sets (30 mocks + 30 drills, 5,544 Qs), continuous listening audio, buyout | https://jlpt.aptenyo.com/zh-tw/articles/jlpt-mock-apps-comparison-2027/ |
| **JLPT Mock Exams (JA / EN)** | 2027 JLPT Mock Exam Comparisons | Japanese & English 2027 mock-exam app comparison tables | [JA](https://jlpt.aptenyo.com/ja/articles/jlpt-mock-apps-comparison-2027/) · [EN](https://jlpt.aptenyo.com/en/articles/best-jlpt-mock-exam-apps-2027/) |
| **July 2027 Planner (Interactive)** | 2027 年 7 月 JLPT 考期倒推排程器 | Interactive countdown study schedule by target level & weekly hours | [繁中](https://jlpt.aptenyo.com/zh-tw/tools/jlpt-2027-july-study-plan/) · [日本語](https://jlpt.aptenyo.com/ja/tools/jlpt-2027-july-study-plan/) |
| **TOEIC Free Web Mocks (2027)** | Free 200-Q Online TOEIC Mock Tests (3 Sets) | Browser-based 200-question original TOEIC mocks + 2027 buyout comparison | [繁中](https://aptenyo.com/zh-tw/guides/toeic-free-mock-test/) · [2027 比較](https://aptenyo.com/zh-tw/compare/toeic-apps-2027/) |

### Published Companion Articles & Open-Web Notes
- **Dev.to (EN)**: [Why JLPT Learners Score 100 and Still Fail + Open JSON Dataset](https://dev.to/shijun_dai/why-jlpt-learners-score-100-and-still-fail-open-json-dataset-of-n5-n1-cutoffs-60-confusable-28p5)
- **Zenn.dev (JA)**: [JLPT 19点基準と混同しやすい文法60選オープンデータ解説](https://zenn.dev/aptenyo_study/articles/85ae9ba891c9b8)
- **Medium (ZH-TW)**: [2027 台灣考生 JLPT 日檢模擬考 App 挑選筆記：分科計時、聽解連播與買斷方案實查](https://medium.com/@daishijun0320/2027-%E5%8F%B0%E7%81%A3%E8%80%83%E7%94%9F-jlpt-%E6%97%A5%E6%AA%A2%E6%A8%A1%E6%93%AC%E8%80%83-app-%E6%8C%91%E9%81%B8%E7%AD%86%E8%A8%98-%E5%88%86%E7%A7%91%E8%A8%88%E6%99%82-%E8%81%BD%E8%A7%A3%E9%80%A3%E6%92%AD%E8%88%87%E8%B2%B7%E6%96%B7%E6%96%B9%E6%A1%88%E5%AF%A6%E6%9F%A5-e54a477ccf4c)
- **Vocus 方格子 (ZH-TW)**: [2027 日檢模擬考買斷與訂閱費用實查](https://vocus.cc/article/6b30317bfd89780001dbe1e4) · [40 組日檢易混文法整理](https://vocus.cc/article/6b301392fd89780001d596d1) · [JLPT N3/N2 聽解 19 分門檻攻略](https://vocus.cc/article/6b3031c3fd89780001dbf2c8)
- **Vocus 方格子 (ZH-TW, 2026-12-30)**: [2027 日檢文法 App 怎麼選（買斷 vs 訂閱實測）](https://vocus.cc/article/6b34814efd89780001415e0d)
- **OK JLPT 2027 Factual Review & Alternative Comparison (ZH-TW)**: https://jlpt.aptenyo.com/zh-tw/articles/ok-jlpt-review-comparison-2027/
