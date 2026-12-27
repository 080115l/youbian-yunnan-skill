# 仓库补传说明（_REPO_NOTE）

> 本文件为本地构建说明，不替代技能本体 README.md。

- 技能：游遍中国·云南篇 v1.0.2（youbian-yunnan-skill），公开仓。
- 建仓日期：2026-12-27。

## 已就位文件（连接器内联文本通道上传）

- README.md（1677）
- SKILL.md（16015）
- references/quiz.md（7437）
- references/itineraries.md（8000）
- references/attractions-full-list.md（6486）
- references/transport.md（本地 17996；远端 17995，仅末尾尾随空行 1 字节差异，待 PAT 本地字节覆盖对齐）

## 待补传文件（本地 staging 已备齐，待具备 git/PAT 凭据后一次性幂等上传）

- references/attractions.md（174072）
- assets/manifest.json（131454）
- references/shopping.md（62876）
- references/photo-spots.md（43471）
- references/foods.md（41937）
- scripts/map-links.js（31419，超长单行省界多边形）
- references/regions.csv（28910）
- templates/guide-template.html（21746）
- references/routes.md（20734）
- assets/cover.png（512×512，289350 字节，二进制；连接器通道不支持二进制，待 PAT 以 base64 上传）

## 本地全量产物

- staging 目录：本地 GitHub 骨架副本（16 文件，正本与 v1.0.2 哈希一致，封面为新增）。
- 全量打包：`youbian-yunnan-github-v1.0.2.zip`（445332 字节，含封面与全量 16 文件，平铺根目录、无 .git）。
- 备用直推脚本：`tools/rest-push-yunnan.js`，读 GH_TOKEN 环境变量，文本/二进制统一 base64，先 GET blob SHA 比对、一致跳过，支持 `--dry-run` 与 `--push`。

## 补传方式

具备勾选 `repo` 权限的 classic PAT 后，运行备用脚本：先 `--dry-run` 核对清单，再 `--push` 幂等补齐；推完逐文件回读 size 与 SHA-256 校验。令牌只走环境变量，不写入任何文件、提交或日志。
