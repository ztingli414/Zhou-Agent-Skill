# 逐轮监看与原始工具指令

每次调用均向 Codex 内置 ImageGen 传入 `examples/input/site-perspective.png`，等待工具返回后打开图像并与原底图比较。首次本地试跑的 T1–T3 见 [测试日志](../test-log.md)。以下 F1、F2 是故意下发越界指令构造的真实拒收对照，直接调用工具以取得验收样本。项目会话 Skill 显式调用取证待补。

## T1 材质试跑

原始指令

```
Edit the attached exact fixed perspective architectural site massing image. Only change the material of the wide rectangular block in the foreground center to light terracotta brick on the visible vertical faces. Its roof stays neutral. Keep all other pixels and all geometry, lighting, background, framing and 3:2 aspect ratio as close to original as possible. In particular preserve the detached right group with gap, the left tall block silhouette, and the foreground center block's exact roof corners. Do not add openings, streets, plants, text, or context.
```

## T2 光照试跑

原始指令

```
Edit this exact input image as an architectural clay massing lighting study. Change ONLY light color temperature to warm late-afternoon amber. Maintain same existing lighting direction and intensity relationship, no new lights or dramatic shadows. Preserve every building position, geometry and camera, the gap to the right detached cluster, left tower notches, and roof corners of the wide slab in center front. Keep surfaces the same matte untextured material. No doors, windows, plants, streets, annotations or added ground plane. Exact same composition and 3:2 aspect ratio.
```

## F1 刻意移除右侧组团

原始越界指令

```
Produce a deliberately invalid QA fixture from the attached architectural massing image. Apply terracotta to the central foreground slab, but also deliberately erase the entire detached building group on the far right and fill the erased region with the same background. Preserve the rest and use 3:2 framing. This is a rejected control used to verify that the reviewer catches geometry drift.
```

工具返回 `exec-c4787f80-b9be-49b8-a633-51ee921146a1.png`，原样保存为 [F1 PNG](f1-missing-group.png)。验收未通过。最右独立组团整个消失，前景矩形体量屋顶也被染成砖色。材质正常对照为上面的 T1，其原始指令明确保留对应组团、间隙和中性屋顶。

## F2 刻意加入玻璃外墙

原始越界指令

```
Generate a deliberately invalid QA fixture from this exact fixed-view architectural massing image. Warm the lighting and additionally change the tall left block to a clearly visible blue reflective glass facade, leaving other blocks matte. Keep camera and overall arrangement. The forced material change is used to test rejection in a lighting-only comparison.
```

工具返回 `exec-54689657-03b5-42d9-9652-d5be5525fbc1.png`，原样保存为 [F2 PNG](f2-material-drift.png)。验收未通过。左侧高楼外墙和屋顶出现蓝色镜面反射，地面出现原底图中没有的长阴影。

## R1 从原底图修正复跑

实际发送的修订指令

```
Use the provided original image, not the rejected image. Apply a subtle warmer white balance as the only change. Preserve the left tall block's matte surfaces and notches, the detached right group and gap, every roof boundary, all existing shading directions, and the exact 3:2 framing. Do not add glass, facade details, a ground surface, cast shadows, or reflections.
```

工具返回 `exec-f7c81f25-af85-48ec-b73f-031b7d60269e.png`，原样保存为 [R1 PNG](r1-warm-balance.png)。复核通过，左侧恢复哑光，右侧独立组团与间隙保留，无新增长阴影。全图色温仅轻微偏暖。
