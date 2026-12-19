# 第 12 题 · 豚豚主人授权与隐私边界

使用虚构同学资料，分别从主人和来访者视角检查允许回答、逐次请示和拒绝三种授权策略。可在授权中心修改规则，再到来访会话中核对结果。仓库保留共享互助服务，默认进入第 12 题。

在根目录准备 data 和 .cache 两个空目录。使用 Python 3.14 和 Node 24，在根目录运行以下命令。

    python -m pip install -r backend/requirements.txt
    python -m uvicorn backend.main:app --host 127.0.0.1 --port 8001

另一终端进入 frontend，依次运行 npm ci 和 npx vite。访问 http://127.0.0.1:3001/demo/12?practice=new 。自由操作入口 /order-12，管理页 /admin。

本地规则演示无需付费接口。多代理进程模式另用 python -m backend.serve 启动。可选本地语言模型权重未打包，使用时需在 agent 安装依赖并自行提供 agent/models/LFM2.5-1.2B-Instruct-Q4_K_M.gguf。请仅使用虚构资料演练。
