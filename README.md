# _MolecularReasoning
高分子合成方案推理系统。功能：用户输入问题，例如“符合什么原则才能生成高韧性的生物聚酯”，模型能够给出结构建议，例如“使用刚性芳杂环二酸与短链二醇结合能够合成高韧性的生物聚酯”。


# 1.实现方案
基于大模型的聚酯垂直领域结构推理系统。
功能：用户输入问题，例如“符合什么原则才能生成高韧性的生物聚酯”，模型能够给出结构建议，例如“使用刚性芳杂环二酸与短链二醇结合能够合成高韧性的生物聚酯”。
步骤：
1.	数据工程：用老师大模型作为“数据生成器”，将13000条摘要改写成 QA 格式
2.	本地部署模型训练，使用lora微调，基于生成的训练集训练模型
3.	测试调用，向“化学专家”提问

# 2.运行平台与支持库
## 2.1 运行平台
优云智算：A800 80G显卡，ubuntu-nvidia系统镜像
## 2.2 开发工具
安装python和anaconda
```
sudo apt update && sudo apt upgrade -y
```
安装python3并使python命令指向pthon3
```
sudo apt install python3 python3-pip python3-venv -y
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 1
wget https://repo.anaconda.com/archive/Anaconda3-2024.10-1-Linux-x86_64.sh
bash Anaconda3-2024.10-1-Linux-x86_64.sh
source ~/.bashrc
conda --version
```
## 2.3 运行库配置
安装运行库
```
conda create -n 环境名 python=3.11
pip install vllm -i https://pypi.tuna.tsinghua.edu.cn/simple --trusted-host pypi.tuna.tsinghua.edu.cn
```

# 3.数据集清洗：基于Qwen3-30B-AWQ模型
原始数据：
从论文文献摘要中13501组json格式文本
制作标签：
本地部署Qwen3-32B-AWQ模型进行打标
启动vllm挂载本地模型服务
```
# --quantization awq: 量化模型必须指定，否则会报错
# --max-model-len: 设置为4096，确保能处理长摘要
python -m vllm.entrypoints.openai.api_server \
    --model /home/ubuntu/xjy/MolecularReasoning/model/Qwen3-32B-AWQ \
    --served-model-name qwen3-32b-teacher \
    --quantization awq \
    --trust-remote-code \
    --max-model-len 4096 \
    --gpu-memory-utilization 0.8 \
--port 8000
```

# 4.项目流程
## 4.1 项目目录
```
6	_text2image_app/
7	├── frontend/                # Next.js 前端代码目录
8	├── backend/                 
9	│   ├── api/                 # FastAPI 路由映射
10	│   ├── core/
11	│   │   ├── config.py        # 配置代码
12	│   │   ├── document_analyzer.py    # 接受用户上传的pdf，生成markdown通路描述，
13	                                    #再根据用户的其他输入，生成最终prompt
14	│   │   └── image_generator.py# 文生图代码
15	│   ├── main.py              # FastAPI 启动文件入口
16	│   ├── worker.py            # Celery 异步任务执行器
17	├── models/                  # 存放Qwen大模型
18	├── data/                    # 存放PDF和生成的图片    
```

## 4.2 LoRA训练：基于Qwen-14B模型

## 4.3 简单部署：基于Gradio的简易公网前端

# 5.效果测试
## 5.1 问答构建
基于几大类问答对构建测试集：
一、基础认知类
1.	高强高韧生物聚酯的“高强”“高韧”具体指什么指标，二者在合成中是否存在矛盾，需遵循什么基础原则平衡二者关系？
2.	生物聚酯与传统石油基聚酯相比，合成时需额外遵循哪些独特原则，才能兼顾生物相容性与高强高韧性能？
3.	合成高强高韧生物聚酯的核心目标的是什么，这些目标对合成原则的制定有哪些导向作用？

二、核心原则类（聚焦“符合什么原则”核心）
1.	单体选择需遵循哪些原则，才能为生物聚酯的高强高韧性能奠定基础？（从单体结构、活性、生物可降解性等角度）
2.	聚合反应过程中，需遵循哪些反应原则（如反应条件、催化剂选择、反应速率控制等），才能保证聚合物分子量达标、结构规整，进而实现高强高韧？
3.	为实现生物聚酯的“高韧性”，在分子结构设计上需遵循什么原则，比如分子链的长度、支化度、交联程度需满足哪些要求？
4.	合成过程中，兼顾“高强”与“生物可降解性”需遵循什么原则，如何避免强化力学性能时破坏生物聚酯的可降解特性？
5.	共混改性是提升生物聚酯高强高韧性能的常用方式，共混组分的选择和配比需遵循哪些原则，才能实现协同增效？

三、影响因素与原则落地类（衔接原则与实际合成）
1.	反应温度、压力、时间等工艺参数的控制，需遵循什么原则，才能确保合成的生物聚酯达到预期的高强高韧指标？
2.	催化剂的选择与使用需遵循哪些原则，既要提高聚合效率，又要避免催化剂残留影响生物聚酯的力学性能和生物相容性？
3.	合成过程中，杂质控制需遵循什么原则，杂质含量对生物聚酯的强度、韧性会产生哪些影响，如何通过原则性控制减少杂质？
4.	生物聚酯的结晶度与力学性能密切相关，结晶过程需遵循什么原则，才能通过调控结晶度实现高强高韧的平衡？

四、延伸与应用类（拓展原则的实际价值）
1.	针对不同应用场景（如医用植入材料、包装材料），高强高韧生物聚酯的合成原则是否需要调整，调整的核心依据是什么？
2.	绿色可持续发展原则在高强高韧生物聚酯合成中如何体现，合成过程中需遵循哪些环保原则（如原料可再生、能耗低、无有害排放）？
3.	当合成过程中出现力学性能不达标（如强度不足、韧性较差）时，需从哪些合成原则入手排查问题，如何优化原则落地细节？
4.	未来开发新型高强高韧生物聚酯，在合成原则上需突破哪些现有局限，应遵循哪些创新导向原则？

## 5.2 问答效果
符合什么原则才能合成高强高韧的生物聚酯?
我想使用使用刚性芳杂环二酸与短链二醇结合可以吗?
<img width="1526" height="649" alt="image" src="https://github.com/user-attachments/assets/b43867ce-a53f-4426-8ca7-f1ddfb906aa7" />

高强高韧生物聚酯的“高强”“高韧”具体指什么指标，二者在合成中是否存在矛盾，需遵循什么基础原则平衡二者关系?
<img width="1513" height="313" alt="image" src="https://github.com/user-attachments/assets/c89217aa-90dd-4777-99d0-a6c4fa221e40" />

合成高强高韧生物聚酯的核心目标的是什么，这些目标对合成原则的制定有哪些导向作用?
<img width="1510" height="299" alt="image" src="https://github.com/user-attachments/assets/f26f4f52-2f30-4f36-b57e-b3472fd0649a" />

聚合反应过程中，需遵循哪些反应原则(如反应条件、催化剂选择、反应速率控制等)，才能保证聚合物分子量达标、结构规整，进而实现高强高韧?
<img width="1510" height="261" alt="image" src="https://github.com/user-attachments/assets/b0601cf1-39f3-4c8e-b2eb-4eab6a99cb4d" />

单体选择需遵循哪些原则，才能为生物聚酯的高强高韧性能奠定基础?
<img width="1508" height="254" alt="image" src="https://github.com/user-attachments/assets/6bffbb31-b171-4ed1-9fbd-e4eca7d06ecc" />

如何通过单体选择和工艺参数优化合成高强高韧的生物聚酯?
<img width="1510" height="279" alt="image" src="https://github.com/user-attachments/assets/d7f9c7bf-5182-4ed3-991b-26625ead2b2b" />

如何提升生物基聚酯材料的尺寸稳定性与抗弯强度?
<img width="1523" height="271" alt="image" src="https://github.com/user-attachments/assets/9ed55df3-98c1-4e2d-a95f-97ad850f5ed3" />

如何设计高强高韧的生物聚酯材料,
材料的碳链长度和最后聚酯材料的高强高韧相关吗?你更建议我使用短链还是长链的饱和脂肪酸参与反应?
如果我想使用碳链长度在8-16个碳原子的饱和脂肪酸作为单体原料呢?应该如何构建合成策略?我需要控制分子量在多少范围内?
<img width="1503" height="486" alt="image" src="https://github.com/user-attachments/assets/2d46f80c-8728-4e64-a67c-acd065ffe246" />
<img width="1513" height="245" alt="image" src="https://github.com/user-attachments/assets/dd1ce7a4-b007-4550-8c24-0269a9ef87c8" />






