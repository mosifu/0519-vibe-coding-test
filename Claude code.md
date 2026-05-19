Claude Code 常用命令速查表（可直接复制）
一、会话与基础控制（必记）
/help          # 显示所有命令、快捷键及说明（新手必用）
/clear         # 清空当前会话全部对话历史，重启会话
/compact [说明]# 压缩长对话为摘要，释放上下文（例：/compact 保留核心代码）
/exit / /quit  # 退出 Claude Code 交互会话
/status        # 查看当前会话状态（模型、token用量等）
二、项目与记忆管理（开发核心）
/init          # 在当前目录生成CLAUDE.md（项目级记忆/规范）
/memory        # 编辑全局/项目记忆文件（添加规则、业务背景）
/save          # 保存当前会话记忆到默认文件（memory.json）
/load          # 从文件加载记忆，恢复项目上下文
三、模型与成本控制（高频）
/model haiku   # 切换轻量模型（快速、便宜，适合简单任务）
/model sonnet  # 切换平衡模型（默认，适合日常编码）
/model opus    # 切换最强推理模型（适合架构/复杂重构）
/cost / /usage # 查看当前会话token用量、费用、剩余配额
/effort low/medium/high # 设置模型思考深度
四、文件与代码工具（开发常用）
/review        # 触发代码审查（分析diff、找bug、提优化）
/add-dir <路径> # 添加工作目录到上下文（跨目录识别项目）
/copy          # 复制最近一次回复到剪贴板
/export <文件名> # 导出整个对话到文件（例：/export chat.txt）
五、配置与系统（运维/排错）
/config        # 打开设置界面（改快捷键、主题、权限等）
/doctor        # 诊断安装健康度（认证、依赖、配置）
/permissions   # 管理工具权限（文件编辑、命令执行等）
/bug           # 提交bug报告（发送当前对话给Anthropic）
六、启动与CLI命令（终端使用）
claude         # 启动交互式会话（最常用）
claude "问题"   # 直接提问，不进入交互模式
claude -p "提示" # 一次性查询并退出（适合脚本）
claude -c      # 恢复当前目录最近一次对话
cat file.txt | claude -p "分析日志" # 管道输入文件处理
七、高频组合（直接套用）
1. 新项目：/init → /memory → /model sonnet
2. 长会话：每1-2小时执行 /compact
3. 成本控制：简单任务用 /model haiku，复杂用 /model opus，随时查 /cost
4. 代码审查：改完代码执行 /review
5. 换任务：/clear 重新开始