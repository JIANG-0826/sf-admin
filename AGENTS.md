# AGENTS.md — 《静悄悄的工位》工程仓 · Agent 入口

> 本文件是 AI agent 进入本仓库的第一读物。规范正本在 Google Drive「00_企划与规范」，
> 本文件只放项目实话、目录归属与禁区；细节以 Drive 正本为准（链接见文末）。

## 项目实话
- 游戏：《静悄悄的工位》，抖音小游戏，个人主体，纯广告变现（IAA），不开内购
- 引擎：Cocos Creator 3.8 + TypeScript
- 团队：2 人。A = 程序 + 系统；B = 内容 + 视觉。用户本人是制作人
- 当前阶段：工程骨架期。场景视角（正交俯视 vs 等距）尚未拍板，拍板前禁止量产 tiles 与 characters 素材

## 目录归属（谁能动哪里）
- A：assets/scripts/、assets/scenes/、assets/prefabs/、assets/bundles 标记、tools/ 脚本编写
- B：assets/art/（除 vfx/）、assets/audio/、assets/configs/、素材与文案制备；tools/ 脚本由 B 在提交前运行校验
- 豁免条款：全仓库所有 .meta 文件由 A 生成与修改（导入参数如最近邻采样、图集配置归 A），
  B 只交素材本体（PNG/MP3），不手动建 .meta。这条优先于上面的目录禁区

## 硬规则
- Cocos 工程就建在仓库根目录，不要再套一层子文件夹（assets/、settings/ 直接位于仓库根下）
- 分支与合包：两人各自在 feature 分支开发，禁止直推 main；每周五合包时由 A 合并到 main 并打版号标签
- 资源根只有 assets/；configs/、art/、audio/ 在编辑器中勾选为 Asset Bundle，程序走 assetManager.loadBundle 加载，
  不要用 resources.load 直读这些目录
- 替换素材只覆盖文件本体，不动 .meta；新增素材由 B 交纯文件，A 在编辑器打开后自动生成 .meta 并提交
- docs/ 是 Drive 正本的只读镜像，禁止直接编辑；只在正本升版时单向同步
- 素材命名：全小写英文 + 下划线，类别前缀 + 对象 + 状态/序号（如 chr_npc_manager_walk_03.png），细则见《素材命名与规格规范》
- 数据字段以《数据契约》为准：字段没写进契约，就不进游戏；改字段先改契约
- 音频入包格式 MP3（单声道 64–96 kbps），母带 WAV 只存 Drive，不进仓库

## 规范正本（Google Drive「静悄悄的工位_源文件仓 / 00_企划与规范」）
- 总文件夹：https://drive.google.com/drive/folders/1LUV-GRO7mTgWSW6BHP7B0HgsHakQ8wbX
- 项目规范总则 / 素材命名与规格规范 / 数据契约 均在 00_企划与规范 内，版本以文件末尾标注为准
