# Income and Wealth Inequality: Top Shares, Distributional National Accounts and Redistributive Policy

- **Date**: 2026-12-03 21:07 (Asia/Shanghai)
- **Field**: Economics
- **Status**: Open — formal statement, NOT proved (open-conjecture stub, proof unfinished)
- **Repository type**: Nobel-track candidate topic · bilingual ZH/EN review

> This repository is part of the "Nobel frontier candidate topics" series. The selection is based on public visibility, scholarly influence and existing academic recognition; it **does not constitute a prediction of any prize outcome**, nor an original research result or policy position.

## 1. Background

Income and wealth inequality is a long-standing core topic in economics. Over the past two decades, researchers including Thomas Piketty, Emmanuel Saez and Gabriel Zucman have used tax records, survey data and national accounts to reconstruct long-run, cross-country income and wealth distribution series, estimate the income and wealth shares of top groups, and develop the method of "distributional national accounts", which decomposes macroeconomic national income and wealth across population groups.

### Milestone work (verified)

- **Capital in the Twenty-First Century**: by French economist and Paris School of Economics professor Thomas Piketty. The French original appeared in 2013; the English edition was published by Harvard University Press in 2014. Drawing on more than 300 years of wealth and income data from over twenty European and North American countries, it argues that inequality has widened after World War II, advances the core judgement that the rate of return on capital exceeds the growth rate of the economy (r > g), and advocates a global progressive wealth tax to improve distribution.
- **Top income share estimates**: Piketty, Saez, Zucman and collaborators reconstructed income and wealth share series for the top 1%, top 0.1% and other groups in the U.S. and several countries, adjusting for inflation, taxes, transfers and non-cash benefits to characterise growth across income percentiles.
- **Distributional national accounts**: the three collaborated on decomposing national-account aggregates by population group, providing a unified framework for comparing pre-/post-tax income and wealth distribution.
- **Tax avoidance and wealth tax research**: Zucman has long studied global tax avoidance, offshore wealth and progressive wealth-tax proposals; public reporting relays his proposal to levy an annual wealth tax at a set rate (such as 2%) on the wealthiest groups, a claim that remains academically and politically contested.

### Existing recognition and scope note

- A 2023 Yicai report notes that Saez, Piketty, Zucman and others "could be recognised for their work on income and inequality"; as of this repository's creation, **none of the three has yet been awarded the Nobel Prize in Economic Sciences**.
- This topic avoids already-awarded directions: institutions and prosperity (Acemoglu, Johnson, Robinson, 2024), gender differences in labour markets (Goldin, 2023), development-economics randomised trials (Duflo et al., 2019), and micro-foundations of macroeconomic stabilisation policy (Hall, Woodford, 2026).

## 2. Open questions (review directions)

1. How can long-run, cross-country income and wealth distribution series be reconstructed on a comparable basis, and how are measurement biases corrected?
2. How does the relationship between the return on capital and the growth rate of the economy affect wealth concentration under different institutional, technological and demographic conditions?
3. How should the long-run effects of progressive income taxes, wealth taxes, inheritance taxes and public transfers on top shares and intergenerational mobility be assessed?
4. How do distributional national accounts connect to macroeconomic growth, fiscal sustainability and international tax coordination?

> Note: the `Topic.lean` file in this repository is only an open placeholder stub; the economic questions above have not been formally stated, and `sorry` does not represent a completed proof.

## 3. Expected contribution

- Provide a bilingual, source-traceable basic review of inequality research for later comparative study and policy reading reference.
- Separate verified authors, institutions, publication years and data definitions from critical or policy-oriented interpretation.
- Leave a structure for possible future thematic notes, data-definition comparison or terminology compilation.

## 4. Limitations and risks

- "Prize-track" is a selection judgement based on public visibility and scholarly influence; it **does not predict the future Nobel Prize in Economic Sciences**.
- This repository does not represent an original research conclusion, a tax-policy position or a value verdict; economists disagree substantially on the causes of inequality and on redistributive options.
- Some article volume/issue/pages, specific share figures and tax-rate proposals were not checked one by one this round; return to original papers, official statistics and primary works when citing.
- The cloud environment has no Lean toolchain or Mathlib cache; `lake build` is **not guaranteed to pass**, and `sorry` does not represent a completed proof.

## 5. References

1. Jinan University IESR, Lu Jingliang, "Promoting distributional national accounts: Thomas Piketty's ambition" (publication and core arguments of Capital in the Twenty-First Century): https://iesr.jnu.edu.cn/2019/0910/c17210a416277/page.htm
2. Jiemian News, "Six truths you may not know about economic inequality" (Piketty, Saez, Zucman top-income estimates and growth distribution): https://m.jiemian.com/article/1551032.html
3. Peking University HSBC Finance Institute, interview with Philippe Aghion (orientation of Piketty's and Zucman's research): https://hfri.phbs.pku.edu.cn/2022/thirteenth_1125/1990.html
4. Yicai, "The last prize is released tomorrow: how are the Nobel economics laureates chosen?" (potential recognition direction for Saez, Piketty, Zucman): https://m.yicai.com/news/101870946.html
5. Reference News (reposted on Toutiao), "Gabriel Zucman: the French economist favoured by the left" (relayed views on tax avoidance research and wealth tax): http://m.toutiao.com/group/7683805829123932718/
6. China.com.cn (reposted on Toutiao), "Piketty: how can the wealth gap be reversed?" (core judgement in Capital in the Twenty-First Century): http://m.toutiao.com/group/4177986904/

## 6. Repository structure

```
doubao-nobel-income-wealth-inequality-skill/
├── README.md          # Chinese abstract (this file)
├── README.en.md       # English abstract, aligned section by section with the Chinese
├── Topic.lean         # Lean 4 open-conjecture stub (sorry, proof unfinished)
├── lakefile.toml      # Lean project config, lean_lib named NobelDaily
├── lean-toolchain     # Toolchain pin: leanprover/lean4:v4.37.0-rc1
├── .gitignore
└── CHANGELOG.md       # 0.1.0 initial entry (bilingual ZH/EN)
```

## 7. License

The content of this repository is released under the **Apache-2.0** license. Scholar names, institution names and public evaluations remain the property of their respective rights holders. When citing the review in this repository, please also verify the original sources listed in References.
