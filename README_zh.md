# CrownRoute — 框监督荔枝树冠实例分割

[English](README.md)

这是 CrownRoute 论文的配套代码，研究如何从无人机 RGB 航片中逐株分割荔枝树冠。给一棵树画框容易，但框里可能同时有邻树和地面。要训练实例分割模型，还得知道框内哪些像素属于这棵树。CrownRoute 结合图像和标注框，为每个目标构建训练掩码。

[运行 CPU 示例](#在-cpu-上运行监督构建) · [学生训练与评价](#学生训练评价与-tsu) · [复算时序指标](tsu/summarize.py)

## 一个树冠框怎样变成一个训练目标

这两组荔枝园无人机实拍图来自论文图 5。每组从左到右依次为**黄框标注的树冠、FastSAM 关联候选、CrownRoute 构建的训练掩码**。

**路径 I · 候选细化**　红色步道旁的树冠轮廓已经比较完整，细化主要调整边缘。

<p align="center">
  <img src="docs/figures/orchard/refine-path-box.png" width="32%" alt="红色步道旁的荔枝树冠">
  <img src="docs/figures/orchard/refine-path-candidate.png" width="32%" alt="候选边界贴合大部分树冠">
  <img src="docs/figures/orchard/refine-path-output.png" width="32%" alt="细化后保留树冠轮廓">
</p>

**路径 II · RGB–框重建**　候选把黄框下方的邻树也圈了进来，CrownRoute 根据框内的 RGB 像素重新构建掩码。

<p align="center">
  <img src="docs/figures/orchard/rebuild-overlap-box.png" width="32%" alt="图块上方的目标树冠">
  <img src="docs/figures/orchard/rebuild-overlap-candidate.png" width="32%" alt="候选延伸到下方邻树">
  <img src="docs/figures/orchard/rebuild-overlap-output.png" width="32%" alt="重建掩码集中在上方框内">
</p>

<details>
<summary>再看两组双路径实例，以及一组未纳入训练的重建结果</summary>

**路径 I · 图块边缘的树冠**

<p align="center">
  <img src="docs/figures/orchard/refine-edge-box.png" width="32%" alt="图块左侧边缘的树冠">
  <img src="docs/figures/orchard/refine-edge-candidate.png" width="32%" alt="深色屋顶旁的候选">
  <img src="docs/figures/orchard/refine-edge-output.png" width="32%" alt="细化后的边缘树冠">
</p>

**路径 II · 候选只覆盖局部枝叶**

<p align="center">
  <img src="docs/figures/orchard/rebuild-fragment-box.png" width="32%" alt="左上方的目标树冠">
  <img src="docs/figures/orchard/rebuild-fragment-candidate.png" width="32%" alt="候选只有一小块">
  <img src="docs/figures/orchard/rebuild-fragment-output.png" width="32%" alt="根据 RGB 和弱框重建的掩码">
</p>

**Final-C · 未纳入标准训练的重建结果**　论文图 2 样例 C 中，右图橙色区域是重建掩码。这条记录未通过接纳判定。

<p align="center">
  <img src="docs/figures/orchard/excluded-box.png" width="48%" alt="黄框标出右上角屋顶旁的目标树冠">
  <img src="docs/figures/orchard/excluded-output.png" width="48%" alt="橙色标出未接纳的重建掩码">
</p>

</details>

FastSAM-s 为每幅图块生成一次候选池，每个树冠框独立从中关联候选。CrownRoute 根据关联评分、候选外接框与弱框的重叠程度、候选像素落在框内的比例，优先判断能否走细化路径。

| 候选情况 | 构建方式 | 学生训练怎么用 |
| --- | --- | --- |
| 候选与目标框匹配可靠 | **路径 I** 细化候选，并对掩码做统一规范化。 | 记为 **Final-A**，纳入标准监督。 |
| 候选较困难，但具备重建资格 | **路径 II** 从 RGB 与框重建掩码，经过同一规范化步骤，再用关联时保存的特征检查固定接纳条件。 | 接纳后记为 **Final-B**，纳入标准监督。 |
| 无有效候选、不具备路径资格或未通过接纳 | 该记录退出标准构建流程。 | 记为 **Final-C**，不进入标准训练集。 |

论文的标准训练集包含 **4,778 条 Final-A 和 2,079 条 Final-B，共 6,857 条实例记录**。每条记录向 Mask R-CNN 学生模型提供 RGB 图块、单株掩码及其外接框。同一图块可对应多株树和多条记录。[构建规则与输入格式](docs/c1-sources.md)

## 候选会在哪些地方出错？

论文图 1 展示了六种常见偏差。每组从左到右依次为**弱框（黄）、关联候选（青）、构建掩码（绿）**。

**相邻树冠混入**　候选跨过小路，把两株树连在一起。

<p align="center">
  <img src="docs/figures/orchard/adjacent-box.png" width="32%" alt="黄框标注上方树冠">
  <img src="docs/figures/orchard/adjacent-candidate.png" width="32%" alt="候选跨过小路连成两株树冠">
  <img src="docs/figures/orchard/adjacent-output.png" width="32%" alt="构建掩码覆盖上方树冠">
</p>

**候选覆盖不足**　候选只覆盖黄框右下方的一小块。

<p align="center">
  <img src="docs/figures/orchard/undercoverage-box.png" width="32%" alt="蓝色屋顶之间的树冠">
  <img src="docs/figures/orchard/undercoverage-candidate.png" width="32%" alt="候选只覆盖框内下方一小块">
  <img src="docs/figures/orchard/undercoverage-output.png" width="32%" alt="重建结果覆盖框内更大范围的冠层">
</p>

<details>
<summary>展开另外四组实拍对照 · 背景干扰、不规则树冠、建筑物混淆和细长背景结构</summary>

**背景干扰**

<p align="center">
  <img src="docs/figures/orchard/background-box.png" width="32%" alt="小路旁的目标树">
  <img src="docs/figures/orchard/background-candidate.png" width="32%" alt="候选延伸到路面">
  <img src="docs/figures/orchard/background-output.png" width="32%" alt="框内构建的树冠掩码">
</p>

**截断或不规则树冠**

<p align="center">
  <img src="docs/figures/orchard/irregular-box.png" width="32%" alt="边缘处的不规则冠层">
  <img src="docs/figures/orchard/irregular-candidate.png" width="32%" alt="候选覆盖局部区域">
  <img src="docs/figures/orchard/irregular-output.png" width="32%" alt="构建结果覆盖分散的枝叶">
</p>

**建筑物混淆**

<p align="center">
  <img src="docs/figures/orchard/roof-box.png" width="32%" alt="白色屋顶旁的树冠">
  <img src="docs/figures/orchard/roof-candidate.png" width="32%" alt="候选覆盖白色屋顶">
  <img src="docs/figures/orchard/roof-output.png" width="32%" alt="同一弱框的构建结果对照">
</p>

**细长背景结构**

<p align="center">
  <img src="docs/figures/orchard/thin-structure-box.png" width="32%" alt="细线穿过的树冠">
  <img src="docs/figures/orchard/thin-structure-candidate.png" width="32%" alt="候选沿细线延伸">
  <img src="docs/figures/orchard/thin-structure-output.png" width="32%" alt="构建掩码覆盖目标树冠">
</p>

建筑物混淆一例中的候选与构建结果来自不同批次，两者对应同一弱框，可对照观察覆盖范围。

</details>

## 困难候选值得重建吗？

论文图 5 与补充材料 S5 固定了同一批 6,857 个训练实例和学生训练协议。每次运行取观测到的最佳验证检查点，在含 888 株人工标注树冠的 235 个图块上评价。把困难候选从“继续细化”改为“RGB–框重建”后，种子 42、43、44 的平均 Mask AP 从 **41.012 提高到 43.409，增加 2.40 个 AP 点**。

![固定训练成员时，三种子的验证 Mask AP 均值 ± 样本标准差分别为 CrownRoute 43.409 ± 0.237、困难候选继续细化 41.012 ± 0.854、候选按框裁剪 41.354 ± 0.652、全部用 RGB–框重建 38.887 ± 0.888。](docs/figures/fixed-members-zh.png)

## 只看最佳检查点，会错过什么？

在另一批训练中，研究比较了三种监督配置。**标准配置**含 6,857 条记录。**边界放宽**额外加入 1,152 条恢复记录，共 8,009 条。**固定规模置换**用这 1,152 条恢复记录替换等量 Final-B，仍为 6,857 条。每次运行均完成 27,422 次优化器更新。下图根据论文补充数据 S1 绘制，保留每种配置的全部 47 个验证观测点，各点取三个种子的均值。[三种配置的组装方法](docs/c2-configurations.md)

![三种监督配置在训练过程中的验证 Mask AP。横轴为成功优化器更新次数，每个观测点取种子 42、43、44 的均值。](docs/figures/training-curves-zh.png)

在这一次预先确定的等量置换中，相比标准配置，验证曲线的归一化面积（**nAUC**）增加 **1.276 个 AP 点**，训练最后四分之一阶段的平均值（**Late**）增加 **1.034 个 AP 点**，三个种子的这两项指标均有提高。以种子 44 为例，最佳点反而**下降 0.995**，但 nAUC **提高 1.144**。时序监督效用（TSU）分析在训练结束后读取验证轨迹，用来区分这两种表现。[TSU 计算代码](tsu/summarize.py)

在另一组图块清查比较中（论文表 6），以置信度 0.50 为工作点，加入重建监督后，相比仅使用 Final-A，每幅图块的平均绝对计数误差从 **1.626 株降至 1.428 株**。匹配覆盖率从 54.73% 升到 59.12%，精确率从 88.10% 降到 85.88%。[清查指标与评价方法](docs/student-and-tsu.md)

## 在 CPU 上运行监督构建

此演示已在 Python 3.12 环境下验证。请在仓库根目录运行以下命令，使用两个新目录分别存放合成输入和构建结果。五个弱框分别展示 Final-A、Final-B 及三种进入 Final-C 的情形。

```sh
python -m pip install -r configs/requirements-c1.txt
python -m scripts.make_c1_demo demo-input
python -m scripts.build_supervision --manifest demo-input/patches.json --output demo-output
python -m unittest discover -s tests -p test_c1.py
```

`demo-output/meta/route_outcomes.json` 记录五个输入实例的去向。`demo-output/split/train.txt` 列出产生标准监督的两个实例。使用自备图块和本地 FastSAM-s 权重时，输入格式、命令及掩码坐标约定见 [C1 说明](docs/c1-sources.md)。

## 学生训练、评价与 TSU

| 任务 | 从仓库根目录调用的入口 | 输入 |
| --- | --- | --- |
| C1 固定成员学生比较 | `python student/train_c1.py --help` | 实例记录、成员清单、验证参考与模型初始化 |
| C2 标准配置及边界放宽 | `python student/train_c2.py --help` | 对应冻结成员与统一的验证坐标 |
| C2 固定规模替换 | `python student/train_fixed_n.py --help` | 固定规模成员与同一训练预算 |
| 表 4 选定模型的统一回放 | `python student/evaluate_table4.py --help` | 修正后的 COCO 验证参考与已保存的分割预测，使用官方 COCOeval |
| 表 6 果园清查指标 | `python student/agricultural_metrics.py --help` 导出逐图、逐种子和三种子汇总，单次运行也可在表 4 入口追加 `--inventory` | 按置信度筛选后最大化总掩码 IoU，再保留 IoU ≥ 0.50 的匹配对 |
| 训练中的逐点评价 | `python student/evaluate.py --help` | 单次验证的预测，使用训练期 final5b 评价程序 |
| 四项 TSU 读数 | `python tsu/summarize.py --help` | 三种配置、三个种子的逐坐标验证轨迹 |

C1 固定成员比较按八轮训练。C2 比较按 27,422 次成功更新训练，各次运行共享 47 个实际观察点。精确复现 C2 需获得授权的原始图像、冻结成员清单、修正后的人工验证参考及相同的模型初始化。三种配置的组装方式见 [C2 说明](docs/c2-configurations.md)。

学生训练及验证所需的环境、参数与文件布局见[学生与 TSU 说明](docs/student-and-tsu.md)。配置好相应环境后，执行 `python student/smoke_cpu.py` 可用合成输入检查一次网络前向及完美预测、空预测的掩码 AP。执行 `python student/smoke_matching.py` 可核对重复预测和存在多个可匹配树冠时的不同评价规则。CPU 合成检查仅验证这些组件；论文数值的来源是原正式运行和保存的预测。

补充材料 S11 节的不确定性估计见 [Bootstrap 分析说明](docs/s11-bootstrap.md)。

拿到论文的两份补充 CSV 后，将它们放到当前目录，用 Python 标准库即可复算全部端点。脚本先在单次训练内计算四项读数，再汇总三个种子的均值与样本标准差。

```sh
python tsu/summarize.py Supplementary_Data_S1_Trajectories.csv --verify Supplementary_Data_S2_Endpoints.csv
```

## 数据和版本

本仓库提供论文配套源码、CPU 合成示例，以及论文图 1、图 2 和图 5 中的实拍对照图。研究团队另行保存论文全文、原始航片、人工标注、完整训练监督集及模型权重。第三方组件及其使用条款见[发布范围说明](docs/distribution.md)。
