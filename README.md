# Meta-OS Project — LCS レイヤー・認知重心判定プロンプト

一般公開用プロトタイプ **Ver.0.4**（2026年12月20日版）

## 研究目的

LCS（レイヤー認知構造）は、文章に表れた認知の特徴や、その認知が何に繰り返し向かうかを記述するための仮説です。特定の人物を分類・診断するのではなく、第三者が同じ観測を試し、根拠を検討し、反証や別の説明を示して、判定基準を改良できるようにすることが目的です。

## 使い方

1. [プロンプト原文（Ver.0.4）](./LCS-Prompt-Ver.0.4.txt)を開き、全文を新しいAIチャットに貼り付けます。
2. 比較に使う文章を1件ずつ送ります。自作または利用許可のある文章を使い、個人を識別できる情報は入力・投稿しないでください。
3. 送り終えたら「分析開始」と入力します。1記事の場合は文章上の特徴を観察し、人物の認知重心は保留します。
4. 複数記事を比較する場合は、テーマや目的が異なるものを選びます。出力された分類だけでなく、根拠となった一文、別の説明、未観測の範囲を確認してください。

結果は検証中の仮説であり、人格・能力・精神状態の診断には使えません。

## 検証・反証・改良の提案

[Issues](../../issues)に、①対象の版と箇所、②再現条件（AI名・モデル名、必要なら個人を含まない架空例）、③観測できた事実、④解釈や別の説明、⑤どの結果なら判定を見直すか、を分けて書いてください。とくに、違う説明が成立した例や、結論の一文を除いたときに読みが変わった例を歓迎します。具体的な文章や手順の変更案はPull Requestで提案できます。

## ライセンス

[プロンプト原文](./LCS-Prompt-Ver.0.4.txt)は [CC BY-SA 4.0 国際](https://creativecommons.org/licenses/by-sa/4.0/) で公開します。クレジット表記：Meta-OS Project（[@marodeoja01-maro01](https://github.com/marodeoja01-maro01)）。改変して再配布する場合は変更を明示し、適用される継承条件に従ってください。


## 研究仮説・未解決課題 / Research hypotheses and open questions

判定プロンプトとは独立した[研究仮説・未解決課題の一覧](research/README.md)を設けました。最初の研究仮説は [H001：言語構造と認知重心の表出に関する仮説](research/H001_language_and_cognitive_expression.md) です（未検証）。仮説は今後も追加され、検証結果に応じて修正、統合、棄却される可能性があります。第三者による検証、反証、比較研究、派生研究、新しい観測指標の提案を歓迎します。

The [research hypotheses and open questions index](research/README.md) is maintained independently of the assessment prompt. The first entry is [H001: Language Structure and the Expression of Cognitive Centers of Gravity](research/H001_language_and_cognitive_expression.md) (untested). Hypotheses may be added, revised, combined, or rejected in light of testing results. Independent testing, refutation, comparative and derivative research, and proposals for new observational indicators are welcome.


- [H002：人間構造認知仮説（新構造主義）](research/H002_human_structural_cognition.md)（独自基礎理論としての提示を撤回・研究経緯と観測課題の記録、未検証、2026-12-29）／[H002: Human Structural Cognition Hypothesis (Neo-Structuralism)](research/H002_human_structural_cognition.md) (Withdrawn as a proposed original foundational theory; research history and observational questions, untested, 2026-12-29)
