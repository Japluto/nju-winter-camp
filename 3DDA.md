[模型开源](https://huggingface.co/katefgroup/3d_diffuser_actor)
[项目主页](https://3d-diffuser-actor.github.io/)
[代码开源](https://github.com/nickgkan/3d_diffuser_actor)

---

### 第一阶段：仿真 Baseline 复现 (服务器端)

这一步的目标是**跑通代码**。不要急着上真机，先在服务器上确认环境配置正确，并能复现论文在 RLBench 或 CALVIN 上的结果。

#### 1. 环境配置 (Installation)

* **动作：** 在服务器上配置 Python 环境。
* **参考链接：** [GitHub - Installation Section](https://www.google.com/search?q=https://github.com/nickgkan/3d_diffuser_actor%3Ftab%3Dreadme-ov-file%23installation)
* **详细步骤：**
1. **创建虚拟环境：** 论文推荐使用 Conda 创建环境。
```bash
conda create -n 3dda python=3.8
conda activate 3dda

```


2. **安装核心依赖：** 按照 GitHub `README.md` 的指引安装 `torch`, `diffusers` (Hugging Face 的核心库), `PyTorch3D` (处理 3D 点云的关键) 等。
* *注意：* `PyTorch3D` 的安装非常容易报错，务必确保 CUDA 版本与 `pytorch` 版本严格对应。


3. **安装模拟器 (RLBench/CALVIN)：**
* 如果你选 RLBench：按照 [Getting Started with RLBench](https://github.com/nickgkan/3d_diffuser_actor/blob/master/docs/GETTING_STARTED_RLBENCH.md) 文档安装 CoppeliaSim 和 RLBench。
* 如果你选 CALVIN：按照 [Getting Started with CALVIN](https://github.com/nickgkan/3d_diffuser_actor/blob/master/docs/GETTING_STARTED_CALVIN.md) 文档安装。





#### 2. 下载模型权重 (Model Weights)

* **动作：** 获取“老师”给的 Baseline 权重文件。
* **参考链接：** [Hugging Face - katefgroup/3d_diffuser_actor](https://huggingface.co/katefgroup/3d_diffuser_actor)
* **详细步骤：**
1. 打开 Hugging Face 链接，点击 **Files and versions**。
2. 你会看到类似 `checkpoints/` 或具体的 `.pth` / `.ckpt` 文件。
3. **核心操作：** 使用 `huggingface-cli` 或直接 `wget` 下载对应的权重。
* 如果你跑 RLBench，找文件名带 `rlbench` 的权重。
* 如果你跑 CALVIN，找带 `calvin` 的权重。


4. 将下载的文件放到服务器代码库的 `train_logs/` 目录下（或者 GitHub README 中指定的权重加载路径）。



#### 3. 运行评估脚本 (Evaluation)

* **动作：** 验证模型能否在仿真中完成任务。
* **参考链接：** [GitHub - Evaluation Scripts](https://www.google.com/search?q=https://github.com/nickgkan/3d_diffuser_actor%3Ftab%3Dreadme-ov-file%23evaluate-the-pre-trained-weights)
* **详细步骤：**
1. 找到 GitHub 根目录下的 `scripts/` 文件夹。
2. 运行评估命令（以 RLBench 为例）：
```bash
bash scripts/rlbench/eval_peract.sh

```


3. **关键修改：** 你需要编辑这个 `.sh` 脚本，将 `checkpoint_path` 修改为你刚才从 Hugging Face 下载的权重文件的实际路径。
4. **成功标志：** 终端开始打印每个任务的 "Success" 或 "Fail"，并最终输出一个成功率（Success Rate）。



---

### 第二阶段：Franka 机械臂真机部署 (Sim-to-Real)

这一步是将“大脑”（3DDA 模型）接入“身体”（Franka 机械臂）。GitHub 仓库没有直接提供真机运行的 `run_robot.py`，你需要基于它的 **Stand-alone Usage** 接口自己写一个 Python 脚本。

#### 1. 硬件驱动层 (The Body)

* **任务：** 确保你能用 Python 代码读取相机数据并控制机械臂。
* **你需要准备：**
* **Franka 控制接口：** 推荐使用 `franka_ros` 或 `polymetis`，能通过 Python 发送 `(x, y, z, qx, qy, qz, qw)` 指令。
* **Realsense 驱动：** 使用 `pyrealsense2` 读取 RGB 和 **对齐的深度图 (Aligned Depth)**。



#### 2. 模型封装层 (The Brain)

* **参考链接：** [GitHub - Stand-alone usage](https://www.google.com/search?q=https://github.com/nickgkan/3d_diffuser_actor%3Ftab%3Dreadme-ov-file%23model-overview-and-stand-alone-usage)
* **详细步骤：**
在 GitHub 的 README 中，作者明确给出了如何作为一个独立的 Python 包调用模型。你需要写一个 `inference.py`，核心代码如下：
```python
from diffuser_actor import DiffuserActor

# 1. 加载模型 (指向你从 Hugging Face 下载的权重)
model = DiffuserActor(backbone="clip", image_size=256, embedding_dim=120)
model.load_state_dict(torch.load("path/to/your/checkpoint.pth"))
model.cuda()
model.eval()

# 2. 准备指令
instruction = tokenizer("put the block in the bowl").cuda()

```



#### 3. 数据处理层 (The Eyes - 最关键的一步)

* **任务：** 将 Realsense 的数据转成模型能吃的 `pcds` (Point Clouds) 格式。
* **操作指南：**
* 模型需要的输入是 `rgbs` (图像) 和 `pcds` (点云)。
* **RGB 处理：** 调整大小 (Resize) 到 256x256，并归一化 (Normalize)。
* **点云处理：** 这是难点。你需要利用相机的**内参 (Intrinsics)** 将深度图反投影成点云。
* 可以参考 GitHub 仓库中 `utils` 文件夹里可能存在的 `pcd_generation.py` 或类似工具。
* 如果没有，你需要手写一个函数：`Depth Image + Intrinsics -> Point Cloud (XYZ)`。
* **注意坐标系：** 仿真里的点云通常是基于机器人基座坐标系的。你必须乘以**手眼标定矩阵 (Extrinsics)**，把相机坐标系下的点云转到 Franka 基座坐标系下。





#### 4. 推理与执行循环 (The Loop)

* **逻辑：**
```python
while True:
    # Step 1: 获取当前观测
    rgb, depth = realsense.get_frame()
    proprio = franka.get_end_effector_pose() # 获取当前手的位置

    # Step 2: 数据预处理
    pcds = depth_to_point_cloud(depth, intrinsics, extrinsics)
    rgbs_tensor = preprocess_image(rgb)

    # Step 3: 模型推理 (参考 GitHub 提供的 API)
    # 这里的 run_inference=True 是关键，让模型去噪生成轨迹
    action_trajectory = model(
        None, None, rgbs_tensor, None, pcds, instruction, proprio,
        run_inference=True
    )

    # Step 4: 执行动作
    # 3DDA 输出的是一条轨迹，你可以取第一个点或最后一个点作为目标
    target_pose = action_trajectory[0]
    franka.move_to(target_pose)

```



### 总结：你的行动清单

1. **Server:** 去 [GitHub](https://github.com/nickgkan/3d_diffuser_actor) 照着 README 装环境。
2. **Server:** 去 [Hugging Face](https://huggingface.co/katefgroup/3d_diffuser_actor) 下载 `rlbench` 相关的 `.pth` 权重。
3. **Server:** 修改并运行 `scripts/rlbench/eval_peract.sh`，确保仿真能跑通。
4. **Robot:** 编写一个 `real_robot_inference.py`，把 Realsense 的深度图转成点云，喂给 `DiffuserActor`，得到的动作发给 Franka。