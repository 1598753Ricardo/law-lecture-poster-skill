# 法律讲座海报 Skill

本仓库提供可公开安装的 `law-lecture-poster` Skill。Skill 包含制作规则、完整工作流程、空白资料模板、视觉规格、院徽，以及用户明确允许公开的**两张完整往期海报参考图**。这两张图中的人物和活动信息仅用于分析视觉，不能作为新讲座资料。除此之外，每场讲座的嘉宾姓名、简介、单独照片、时间、地点、面向对象和报名二维码，都应在制作该场海报时单独提供，不写入本仓库。

## 让豆包工作从 GitHub 安装

打开豆包的**工作模式**，选择**本地电脑**，新建一个任务，把下面整段发给豆包：

> 请从公开 GitHub 仓库 `https://github.com/1598753Ricardo/law-lecture-poster-skill` 安装用户 Skill `law-lecture-poster`。请在当前这台电脑上执行，不要使用云电脑。
>
> 1. 从该仓库下载 `law-lecture-poster.zip`；检查 ZIP 内包含 `law-lecture-poster/SKILL.md`、`law-lecture-poster/assets/院徽.jpg`、`law-lecture-poster/references/任务输入模板.md`、`law-lecture-poster/references/视觉规格与反例.md`、`law-lecture-poster/references/完整制作流程.md`、`law-lecture-poster/references/自动提取与版面落位.md`，以及 `law-lecture-poster/assets/reference-posters/` 下的两张参考图。ZIP 不应含原始人物资料包、单独人物照片或简历。
> 2. 找到**当前豆包工作配置**实际使用的 `.user_skills` 目录；不要猜测其他电脑或其他配置的路径。如果有多个配置，先确定当前任务所属配置。
> 3. 将 ZIP 解压出的**整个** `law-lecture-poster` 文件夹安装到该目录，使最终路径为 `.user_skills/law-lecture-poster/SKILL.md`。不要把 ZIP 本身放进技能目录，也不要多套一层目录。
> 4. 如果已经有同名 Skill，先备份旧文件夹，再用本仓库版本完整覆盖；这是我要求更新此 Skill 的明确授权。安装完成后，报告实际安装路径和文件清单。
> 5. 请说明还需要我新建豆包工作任务或重启应用来验证加载；仅看到文件存在，不等于已经加载。除包内已获准公开的两张原海报外，不要把其他往期或本场嘉宾资料写进 Skill 或上传到 GitHub。

安装完成后，新建豆包工作任务，发送这句验证：

> 请调用 `law-lecture-poster` Skill，读取 `SKILL.md`、`自动提取与版面落位.md`、`视觉规格与反例.md`、`完整制作流程.md`，并实际查看两张参考海报，暂不制作新海报。告诉我：如果我只发讲座通知、简历和人物照片，你会自行提取什么、把身份与业务证据放在哪里；除大标题外最多几档字号、设计色板最多几色；正式交付前做哪两轮复核。请说明你实际读取的 Skill 路径。

若回答包含“四档字号、六种设计颜色、`assets/院徽.jpg`、缩小看整体与放大看细节、每场制作时单独提供嘉宾资料”，并能指出本机实际 Skill 路径，即可开始按本场资料制作海报。豆包工作模式的安装位置与验证要求参见[火山引擎官方说明](https://docs.volcengine.com/docs/agent-toolkit/agent-auto-install-guide?lang=zh)。

## 日常制作：直接发原始资料

新建豆包工作任务，附上本场已有的讲座通知、嘉宾简介、人物照片、校徽和本场二维码等文件；有些信息只写在聊天里也可以。无需预先填写字段表、挑选简历重点或指定版式。可直接说：

> 使用 `law-lecture-poster` Skill 制作这场讲座海报。请先读取 `自动提取与版面落位.md`，自行从我发的文字、文件和人物图片中提取事实、筛选上墙信息、决定照片处理和每项内容的位置，再制作海报。只把资料中真正缺失或冲突、且影响正式发布的事项集中告诉我；不要用往期参考图里的日期或二维码代替本场资料。

如果本场暂未提供校徽、报名二维码或某项正式活动信息，豆包可以先完成文案和概念稿；资料补齐后再交可发布成稿。
