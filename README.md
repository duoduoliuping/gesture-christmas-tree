# Gesture-Controlled Christmas Tree · 手势粒子圣诞树

用手势把 3000 颗粒子从「星云爆炸」切换成「圣诞树」的 WebGL 互动作品。

- ✋ 张开手掌 → 粒子炸开成星云（自动旋转）
- ✊ 握拳 → 粒子收拢成圣诞树，点亮顶部金星
- 右下角 SENSOR VIEW 显示摄像头画面与手部骨架

基于 [AllenBei/Gesture_Controlled_ChristmasTreeParticles](https://github.com/AllenBei/Gesture_Controlled_ChristmasTreeParticles)（React + Three.js + MediaPipe Hands）构建。

## 使用

打开页面 → 点 **START MAGIC** → 允许摄像头权限 → 把整只手掌放进画面做手势。

没识别到手时也可以直接点左下角的 **TREE / EXPLODE** 手动切换，不用手势也能看到圣诞树。

手势识别需要 **HTTPS**（GitHub Pages 已满足）和 Chrome / Safari 等支持摄像头的浏览器。光线不足或手出画面时识别会不稳定。

## 本地构建

```bash
npm install
npm run build
npx vite preview   # 或任意静态服务器
```

## 构建时的改动

- 移除 `Environment preset="sunset"`（会拉取外部 HDR 贴图，网络不通时整页崩溃），改用灯光 + Bloom
- 相机距离 40 → 48，整体缩放 0.92 并下移，避免树顶被标题遮挡、星星出画
- 移除 index.html 中指向不存在的 `/index.css` 引用

## 技术栈

Vite · React 19 · @react-three/fiber · @react-three/postprocessing · MediaPipe Hands
