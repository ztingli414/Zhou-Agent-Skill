工具：image_gen.imagegen；底图与完整参数见 calls.json，调用前原文见 t2-round2-prompt.txt。
返回文件：<IMAGEGEN_OUTPUT>/01a259c3-3b6d-7d93-9098-9622773b3c38/exec-5464f69a-441c-44a3-964c-c06c8bdec9f8.png
实际 PNG 已解码并打开，1536×1024，保持 3:2。整体色调轻微偏暖。中央前景屋顶四角、左高体量台阶轮廓、右侧独立群空隙及后排整体布局基本对应；无新增开口。
未通过：左侧大立面与中央正立面仍有渐变，原始背景单色平涂未保留。原图左立面采样区为单色，结果为 48 种颜色；背景采样区由单色变为 30 种颜色。检测区域、RGB 范围、PNG 解码与散列见 decode-and-flat-region-checks.json。
原样保存 t2-round2-failed.png；另有仅供审核的缩放并排对照，未替代或修改原始出图。已逐一打开四轮并排图核查。
一次重试已用尽。T2 最终未通过，不写 examples/output/t2-explicit.png。
