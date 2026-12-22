# Three.js 网页动效

[技能入口](SKILL.md) · [最小示例](demo/index.html)

在本目录执行 `python -m http.server 8000`，打开 `http://localhost:8000/demo/`。示例从 CDN 加载固定版本 Three.js，需要网络和 WebGL 2。它用基础几何演示场景、相机、材质与渲染循环，支持暂停、容器缩放和静态替代。引入业务项目时改为项目包管理器安装并锁定版本。

Blender 模型接入：参见 [GLB 工作流](references/blender-glb-workflow.md) 和 [可点击模型示例](demo/model-viewer.html)。将自己的 model.glb 放到 demo 目录后，用本地 HTTP 服务打开示例。
