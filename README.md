# Open Models Data

Memory needs, licenses and sources for 67 open-weight AI models (text, image, video and audio), and 61 GPUs with their memory and launch prices. Every row links to its source and has the date it was checked.

This is the data behind [Open Models Now](https://openmodelsnow.com/en/), a site in English and Japanese that lists AI models you can run on your own hardware.

[日本語の説明](#日本語)

## Files

Each table comes as JSON and CSV with the same content.

| File | Rows | What it holds |
|---|---:|---|
| `data/models` | 67 | Models: size, memory, smallest GPU that fits, commercial use, license, sources |
| `data/quantizations` | 246 | Quantized versions of those models, with file sizes |
| `data/gpus` | 61 | GPUs: memory, power, launch price, sources |

## How the memory numbers work

`memory_basis` says where `memory_gb` comes from:

| Value | Meaning |
|---|---|
| `maker_stated` | The maker says the model runs with this much memory |
| `maker_estimate` | A guide figure published by the maker |
| `calculated` | No official figure, so this is a file size: the original file, or a 4-bit version if the original does not fit on an 8 GB card |
| `system_ram` | Runs in system RAM, not on a GPU |
| empty | Not calculated: models over 60B, and video models without an official figure |

`smallest_gpu_gb` is the smallest GPU memory size in `data/gpus` that fits the model. For `maker_stated` it uses the number as it is. For `maker_estimate` and `calculated` it adds 20% for context and working memory.

**Limits**

- The `calculated` values are estimates from file sizes. They have not been tested on real hardware.
- Long contexts need more than the 20% margin.
- For image models, `calculated` covers only the main image model, not the text encoder or VAE.

## Fields that need a note

- `params_b`, `active_params_b`: billions of parameters. `active_params_b` is for mixture-of-experts models. Where the maker gives a range, it is the upper value.
- `context_tokens_approx`: rounded, not the exact limit.
- `released`: when the weights became available to download, not when the model was announced. If `release_date_confirmed` is `false`, the date comes from the download page, not from an official announcement.
- `commercial_use`: `yes`, `conditional` or `no`. This is a summary, not legal advice. Read the license before you rely on it.
- `by_maker`: `true` if the quantized version comes from the maker of the model. Other versions are up to three per model, chosen by number of likes on Hugging Face.
- `launch_price_usd`: the US suggested retail price the maker announced at launch, before tax, for the lowest-priced version. It is not a current price. Empty if no official price was found. The Radeon AI PRO R9700 price is from AMD's product page as of October 2025.
- `page`: the model's page on the site, in Japanese. For the English page, add `/en` after the domain.

## License

[CC BY 4.0](LICENSE). You can use, change and share the data, also commercially, if you credit the source with a link:

> Data: [Open Models Now](https://openmodelsnow.com/) (CC BY 4.0)

The license covers this data only. Each model has its own license. Company, product and model names belong to their owners, and this project is not affiliated with them.

## Corrections

Found a mistake? Open an issue here or use the [contact form](https://openmodelsnow.com/en/contact/?type=error). Please include a link to an official source.

---

## 日本語

自分のパソコンやサーバーで動かせる生成AIモデル67個の、必要なメモリ・ライセンス・出典と、GPU 61個のメモリ・発売時の価格をまとめたデータです。サイト「[Open Models Now](https://openmodelsnow.com/)」で使っているものと同じです。1行ずつ、出典のリンクと確認した日が付いています。

- 形式はJSONとCSVで、中身は同じです。
- `memory_basis` が `calculated` の数字は、ファイルの大きさから計算した目安です。実際に動かして確かめたものではありません。
- 商用利用の可否は、ライセンスを短くまとめたものです。使う前に、元のライセンスを読んでください。
- ライセンスは [CC BY 4.0](LICENSE) です。サイト名とリンクを書けば、仕事でも自由に使えます。書き方の例：「データ：[Open Models Now](https://openmodelsnow.com/)（CC BY 4.0）」
- まちがいを見つけたら、このページのIssueか、サイトの[お問い合わせ](https://openmodelsnow.com/contact/?type=error)から教えてください。
