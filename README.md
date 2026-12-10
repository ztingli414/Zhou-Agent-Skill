# 固定视角空间材质与光照对照

Thesis Design × AI 协作课程 Part II。Skill 名称为 `fixed-view-material-render`。

采用路径 B。Codex 读取固定机位设计底图，登记视角和构件检查点，组织编辑指令，核查并保存结果。支持参考图编辑的 ImageGen 负责生成图像。对于 Rhino 输入，先由用户在 Rhino 中导出 PNG/JPG。

## 依赖与运行

1. 在能读取项目文件且提供参考图编辑工具的 Codex 会话中打开仓库目录。
2. 选择项目中的 `fixed-view-material-render`，用 `$fixed-view-material-render` 显式调用。提供底图路径、唯一允许变化的属性及目标 PNG 路径。
3. 查看实际工具调用记录，对照底图和结果中的主要外轮廓、构件相对位置、开口和取景。通过的结果保存在指定路径。
4. T2 使用同一原图，指定另一种合法变化并给出新的目标路径，便于并排比较。

适用于方案表现比选。参考图编辑可能产生构件漂移、细节偏差或比例变化。目视复核无法验证尺寸与工程构造，工程判断请以原模型为准。

## 当前状态

复测底图来自用户提供的 `220261204_185645.3dm`。本地使用 rhino3dm 读取保存的透视相机及已有网格，以灰模方式投影并重新取景。该底图保留场地和建筑体量关系，属于模型派生图。原始 3DM 文件保留在本地。

- [固定视角底图](examples/input/site-perspective.png)
- [T1 陶土砖饰面正式通过图](examples/output/t1-presentation.png)
- [T2 暖色光照正式通过图](examples/output/t2-presentation.png)

T1–T3 已在项目 CLI 中显式调用。T1、T2 在课堂展示尺寸验收中均通过，T3 通过缺项检查。早期各组的拒收原图和原判定均已保留。

- [完整测试日志](tests/test-log.md)
- [第一组正式复测失败图与指令](tests/evidence/explicit-retest-20261209-01/)
- [修订规则后的第二组失败图、原始指令与对照](tests/evidence/explicit-retest-20261209-02/README.md)
- [课堂展示复测指令与验收](tests/evidence/presentation-retest/)
- [T3 CLI 原始事件](tests/evidence/t3-explicit.jsonl)

## 资料来源

课程提供的《Final Presentation and GitHub Submission 任务书》《Agent Skill 编写、测试与 GitHub 发布学生指南》和《AIHero 空间出图 Skill 自然语言撰写指南》用于核对交付和工作流要求。仓库中的 Skill 规则为本次编写。

## 澳門民生街巷模式

場地為俾利喇街與連勝馬路之間的民生街區。模式鎖定道路、建築與街巷尺度，以暖調漫射光、招牌高光控制和自然分佈的示意行人進行設計比選。需要可辨識招牌及立面的 Rhino 街道視角。公開樣例的兩張通過圖屬於灰模體量測試。街巷模式 T3 已通過。街景照片模式已本地試跑，四輪生成均拒收，另完成兩級局部遮罩對照。街景原片、衍生圖與原始證據留在本地。詳見測試日誌。

公開版已用占位符替換本機路徑。
