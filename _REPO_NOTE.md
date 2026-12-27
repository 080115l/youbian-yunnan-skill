# 仓库补传说明（_REPO_NOTE）

> 本文件为本地构建说明，不替代技能本体 README.md。

- 技能：游遍中国·云南篇 v1.0.2（youbian-yunnan-skill），公开仓。
- 建仓日期：2026-12-27。

## 已就位文件（远端尺寸与本地一致）

- README.md（1677）
- SKILL.md（16015）
- references/quiz.md（7437）
- references/itineraries.md（8000）
- references/attractions-full-list.md（6486）

## 待补传文件（本地 staging 已备齐，待具备 git/PAT 凭据后一次性幂等上传）

- scripts/map-links.js
- templates/guide-template.html
- references/routes.md
- references/transport.md
- references/regions.csv
- references/foods.md
- references/photo-spots.md
- references/shopping.md
- references/attractions.md
- assets/manifest.json
- assets/cover.png（512×512，289350 字节）

## 本地全量产物

-  staging 目录：本地 GitHub 骨架副本（16 文件，正本与 v1.0.2 哈希一致，封面为新增）。
- 全量打包：`youbian-yunnan-github-v1.0.2.zip`（含封面与全量 16 文件，平铺根目录、无 .git）。

## 补传方式

具备勾选 `repo` 权限的 classic PAT 后，走 Contents API 幂等直推：文本按 UTF-8 明文、封面 PNG 按 base64；已存在文件先取 blob SHA 比对，一致则跳过，不一致再覆盖；推完逐文件回读 size 与 SHA-256 校验。令牌只走环境变量，不写入任何文件、提交或日志。
