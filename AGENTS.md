# DustDrift-Repo 维护说明

个人 APT 源（`https://w1nddust.github.io/Repo/`）。GitHub Pages 直接发布 main 分支根目录，
所以 `Packages` / `Packages.gz` / `Release` / `index.html` 等生成文件都要提交。

## 不可改动

- 源名：`Origin` / `Label` 都是 `DustDrift-Repo`，Suite `stable`（`scripts/config.json`）。
- 分组：固定 5 个、顺序固定 —— Application、System、TrollStore、半生华年 [一切从简]、Tools
  （`scripts/config.json` 的 `sections`，兜底 `default_section` = System）。分组名与顺序都不改，
  已归组的包也不要重排；确实需要时才在 `sections` 末尾追加新分组。
- 包级归属写在 `scripts/sections.json`（`"包 ID": "分组名"`，优先于 deb control 里的 `Section`）。

## 上传一个包

1. **先同步**：`git_fetch` + `git_pull`（只快进）。工作区不在 main 远端最新点时不要开始改，
   否则提交后推送会被判为非快进而拒绝。
2. 把 deb 放进 `debs/<Package>_<Version>_<Architecture>.deb`。
3. 在 `scripts/sections.json` 加一行指派分组。声明 `iphoneos-arm64e` 的包若没有显式指派，
   会回落到 `default_section`（System），所以一定要写。
4. 重建索引与站点（本机 python3 是 3.9，`web/build_depiction.py` 用了 `str | None` 注解，
   需要让它在 `from __future__ import annotations` 下运行）：

   ```sh
   python3 scripts/gen_index.py .          # Packages / Packages.gz / Release
   python3 web/build_data.py               # data/packages.json
   # build_depiction 用下面的方式跑，避免 Python 3.9 的注解报错
   python3 - <<'EOF'
   src = open('web/build_depiction.py', encoding='utf-8').read()
   src = src.replace('import json', 'from __future__ import annotations\nimport json', 1)
   exec(compile(src, 'web/build_depiction.py', 'exec'),
        {'__name__': '__main__', '__file__': 'web/build_depiction.py'})
   EOF
   python3 scripts/gen_index.py .          # 再跑一次，补上 SileoDepiction 行
   python3 web/build_data.py
   python3 web/build.py                    # 生成站点页面（会校验 APT 文件未被改动）
   ```

   顺序要紧：`build_depiction` 读 `data/packages.json`，`gen_index` 只给已存在的
   `depictions/<包 ID>.json` 写 `SileoDepiction` 行。
5. `git_commit`（提交 debs、depictions、Packages、Packages.gz、Release、data、pages、scripts）。
6. `git_push`。推送后 CI 会自动提交「重建源索引 / 重新生成站点」，所以**推完再
   `git_fetch` + `git_pull` 一次**，让本地重新跟上，下次上传才不会又落后。

## 推送规则

- 远端 main 上有 CI 自己提交的重建提交，本地很容易落后。Luros 的 git 工具在当前仓库
  生成不了带远端父提交的合并提交，所以一旦「本地有提交且落后」，推送必被拒。
  解法只有一个：**动手前先 pull，推完再 pull**，让每次推送都是快进。
- 永远不要 force push，也不要把 CI 的提交丢掉。

## 校验

- `Packages` 里每个包都要有 `Section`，且取值必须是 5 个分组之一，否则
  `web/build_data.py` 会直接失败。
- `data/packages.json` 的 `stats.by_section` 与 `repo.sections` 是分组结构的唯一真相，
  改完核对数量与顺序。
