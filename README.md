<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>逆运动学 (IK) 骨骼跟随系统</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    margin: 0;
    overflow: hidden;
    background: #0d1117;
    font-family: 'Segoe UI', system-ui, sans-serif;
  }
  canvas {
    display: block;
    cursor: grab;
  }
  canvas:active { cursor: grabbing; }
  .controls {
    position: fixed;
    top: 16px;
    left: 16px;
    background: rgba(13, 17, 23, 0.92);
    border: 1px solid #30363d;
    border-radius: 12px;
    padding: 16px 20px;
    color: #c9d1d9;
    font-size: 13px;
    backdrop-filter: blur(12px);
    box-shadow: 0 8px 32px rgba(0,0,0,0.4);
    max-width: 260px;
    user-select: none;
  }
  .controls h3 {
    margin: 0 0 12px 0;
    color: #58a6ff;
    font-size: 15px;
    font-weight: 600;
  }
  .control-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin: 8px 0;
    gap: 12px;
  }
  .control-row label {
    color: #8b949e;
    font-size: 12px;
  }
  input[type="range"] {
    -webkit-appearance: none;
    width: 120px;
    height: 4px;
    background: #21262d;
    border-radius: 2px;
    outline: none;
  }
  input[type="range"]::-webkit-slider-thumb {
    -webkit-appearance: none;
    width: 14px;
    height: 14px;
    background: #58a6ff;
    border-radius: 50%;
    cursor: pointer;
    transition: transform 0.15s;
  }
  input[type="range"]::-webkit-slider-thumb:hover {
    transform: scale(1.2);
  }
  .value-display {
    color: #58a6ff;
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    min-width: 30px;
    text-align: right;
  }
  .btn-group {
    display: flex;
    gap: 6px;
    margin-top: 10px;
  }
  .btn {
    flex: 1;
    padding: 6px 10px;
    border: 1px solid #30363d;
    background: #21262d;
    color: #c9d1d9;
    border-radius: 6px;
    cursor: pointer;
    font-size: 12px;
    transition: all 0.2s;
  }
  .btn:hover {
    background: #30363d;
    border-color: #58a6ff;
  }
  .btn.active {
    background: #1f6feb;
    border-color: #1f6feb;
    color: #fff;
  }
  .hint {
    margin-top: 10px;
    padding-top: 10px;
    border-top: 1px solid #21262d;
    color: #6e7681;
    font-size: 11px;
    line-height: 1.5;
  }
  .code-panel {
    position: fixed;
    bottom: 16px;
    left: 16px;
    right: 16px;
    background: rgba(13, 17, 23, 0.95);
    border: 1px solid #30363d;
    border-radius: 12px;
    padding: 14px 18px;
    color: #c9d1d9;
    font-family: 'JetBrains Mono', 'Fira Code', monospace;
    font-size: 12px;
    backdrop-filter: blur(12px);
    box-shadow: 0 8px 32px rgba(0,0,0,0.4);
    max-height: 180px;
    overflow-y: auto;
    line-height: 1.6;
  }
  .code-panel .keyword { color: #ff7b72; }
  .code-panel .function { color: #d2a8ff; }
  .code-panel .string { color: #a5d6ff; }
  .code-panel .comment { color: #8b949e; }
  .code-panel .number { color: #79c0ff; }
  .code-panel .method { color: #7ee787; }
  .code-panel .var { color: #ffa657; }
  .toggle-code {
    position: fixed;
    bottom: 16px;
    right: 16px;
    width: 40px;
    height: 40px;
    border-radius: 50%;
    border: 1px solid #30363d;
    background: #21262d;
    color: #58a6ff;
    cursor: pointer;
    font-size: 16px;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.2s;
    z-index: 100;
  }
  .toggle-code:hover {
    background: #30363d;
    transform: scale(1.1);
  }
</style>
</head>
<body>

<div class="controls">
  <h3>🦴 逆运动学 (IK) 骨骼系统</h3>
  <div class="control-row">
    <label>骨骼数量</label>
    <input type="range" id="boneCount" min="3" max="20" value="12">
    <span class="value-display" id="boneCountVal">12</span>
  </div>
  <div class="control-row">
    <label>骨骼长度</label>
    <input type="range" id="boneSize" min="15" max="60" value="35">
    <span class="value-display" id="boneSizeVal">35</span>
  </div>
  <div class="control-row">
    <label>线条粗细</label>
    <input type="range" id="lineWidth" min="1" max="6" value="2" step="0.5">
    <span class="value-display" id="lineWidthVal">2</span>
  </div>
  <div class="btn-group">
    <button class="btn active" id="modeDrag">拖拽模式</button>
    <button class="btn" id="modeAuto">自动摆动</button>
  </div>
  <div class="hint">
    🖱️ 拖拽末端节点控制骨骼链<br>
    🔧 调整参数实时观察效果<br>
    📐 基于你图片中的 follow() 算法
  </div>
</div>

<button class="toggle-code" id="toggleCode" title="显示/隐藏代码">📋</button>

<div class="code-panel" id="codePanel" style="display:none;">
  <div><span class="keyword">class</span> <span class="var">Bone</span> {</div>
  <div style="margin-left:16px;"><span class="function">follow</span>(iter) {</div>
  <div style="margin-left:32px;"><span class="keyword">var</span> x = <span class="keyword">this</span>.parent.x;</div>
  <div style="margin-left:32px;"><span class="keyword">var</span> y = <span class="keyword">this</span>.parent.y;</div>
  <div style="margin-left:32px;"><span class="keyword">var</span> dist = ((<span class="keyword">this</span>.x - x) ** <span class="number">2</span> + (<span class="keyword">this</span>.y - y) ** <span class="number">2</span>) ** <span class="number">0.5</span>;</div>
  <div style="margin-left:32px;"><span class="keyword">this</span>.x = x + <span class="keyword">this</span>.size * (<span class="keyword">this</span>.x - x) / dist;</div>
  <div style="margin-left:32px;"><span class="keyword">this</span>.y = y + <span class="keyword">this</span>.size * (<span class="keyword">this</span>.y - y) / dist;</div>
  <div style="margin-left:32px;"><span class="keyword">this</span>.absAngle = <span class="method">Math.atan2</span>(<span class="keyword">this</span>.y - y, <span class="keyword">this</span>.x - x);</div>
  <div style="margin-left:32px;"><span class="keyword">this</span>.relAngle = <span class="keyword">this</span>.absAngle - <span class="keyword">this</span>.parent.absAngle;</div>
  <div style="margin-left:32px;"><span class="keyword">this</span>.<span class="function">updateRelative</span>(<span class="keyword">false</span>, <span class="keyword">true</span>);</div>
  <div style="margin-left:32px;"><span class="keyword">if</span> (iter) {</div>
  <div style="margin-left:48px;"><span class="keyword">for</span> (<span class="keyword">var</span> i = <span class="number">0</span>; i < <span class="keyword">this</span>.children.length; i++) {</div>
  <div style="margin-left:64px;"><span class="keyword">this</span>.children[i].<span class="function">follow</span>(<span class="keyword">true</span>);</div>
  <div style="margin-left:48px;">}</div>
  <div style="margin-left:32px;">}</div>
  <div style="margin-left:16px;">}</div>
  <div>}</div>
</div>

<canvas id="canvas"></canvas>

<script>
class Bone {
  constructor(parent, size, angle) {
    this.parent = parent;
    this.size = size;
    this.relAngle = angle || 0;
    this.absAngle = 0;
    this.children = [];
    this.x = 0;
    this.y = 0;

    if (parent) {
      this.x = parent.x + Math.cos(angle) * size;
      this.y = parent.y + Math.sin(angle) * size;
      parent.children.push(this);
    }
  }

  // 核心算法 - 完全还原图片中的代码
  follow(iter) {
    var x = this.parent.x;
    var y = this.parent.y;
    var dist = ((this.x - x) ** 2 + (this.y - y) ** 2) ** 0.5;
    this.x = x + this.size * (this.x - x) / dist;
    this.y = y + this.size * (this.y - y) / dist;
    this.absAngle = Math.atan2(this.y - y, this.x - x);
    this.relAngle = this.absAngle - this.parent.absAngle;
    this.updateRelative(false, true);
    if (iter) {
      for (var i = 0; i < this.children.length; i++) {
        this.children[i].follow(true);
      }
    }
  }

  updateRelative(updateChildren, updateAngle) {
    if (updateAngle && this.parent) {
      this.absAngle = this.parent.absAngle + this.relAngle;
    }
    this.x = this.parent.x + Math.cos(this.absAngle) * this.size;
    this.y = this.parent.y + Math.sin(this.absAngle) * this.size;
    if (updateChildren) {
      for (var i = 0; i < this.children.length; i++) {
        this.children[i].updateRelative(true, true);
      }
    }
  }

  draw(ctx, lineWidth) {
    // 绘制骨骼线
    ctx.beginPath();
    ctx.moveTo(this.parent.x, this.parent.y);
    ctx.lineTo(this.x, this.y);
    ctx.strokeStyle = 'rgba(200, 210, 230, 0.85)';
    ctx.lineWidth = lineWidth;
    ctx.lineCap = 'round';
    ctx.stroke();

    // 绘制关节点
    ctx.beginPath();
    ctx.arc(this.x, this.y, lineWidth * 1.5, 0, Math.PI * 2);
    ctx.fillStyle = 'rgba(88, 166, 255, 0.9)';
    ctx.fill();

    // 绘制小分支（模拟图片中的羽毛/细节）
    var midX = (this.parent.x + this.x) / 2;
    var midY = (this.parent.y + this.y) / 2;
    var perpAngle = this.absAngle + Math.PI / 2;
    var branchLen = this.size * 0.25;

    ctx.beginPath();
    ctx.moveTo(midX, midY);
    ctx.lineTo(midX + Math.cos(perpAngle) * branchLen, midY + Math.sin(perpAngle) * branchLen);
    ctx.strokeStyle = 'rgba(200, 210, 230, 0.35)';
    ctx.lineWidth = lineWidth * 0.5;
    ctx.stroke();

    ctx.beginPath();
    ctx.moveTo(midX, midY);
    ctx.lineTo(midX - Math.cos(perpAngle) * branchLen, midY - Math.sin(perpAngle) * branchLen);
    ctx.stroke();
  }
}

class IKSkeleton {
  constructor() {
    this.canvas = document.getElementById('canvas');
    this.ctx = this.canvas.getContext('2d');
    this.bones = [];
    this.root = null;
    this.dragging = false;
    this.dragBone = null;
    this.mouse = { x: 0, y: 0 };
    this.autoMode = false;
    this.autoTime = 0;
    this.boneCount = 12;
    this.boneSize = 35;
    this.lineWidth = 2;

    this.resize();
    this.initBones();
    this.bindEvents();
    this.animate();
  }

  resize() {
    this.canvas.width = window.innerWidth;
    this.canvas.height = window.innerHeight;
  }

  initBones() {
    this.bones = [];
    const cx = this.canvas.width / 2;
    const cy = this.canvas.height / 2;

    // 根节点（固定点）
    this.root = { x: cx, y: cy, absAngle: -Math.PI / 2, children: [], parent: null };
    this.root.updateRelative = () => {};

    let parent = this.root;
    let angle = -Math.PI / 2;

    for (let i = 0; i < this.boneCount; i++) {
      const bone = new Bone(parent, this.boneSize, 0.15);
      bone.absAngle = angle;
      bone.updateRelative(false, false);
      this.bones.push(bone);
      parent = bone;
      angle += 0.1;
    }
  }

  reach(targetX, targetY) {
    // 从末端开始反向传播（FABRIK 风格的逆运动学）
    const endBone = this.bones[this.bones.length - 1];
    endBone.x = targetX;
    endBone.y = targetY;

    // 反向：从末端向根节点
    for (let i = this.bones.length - 1; i >= 0; i--) {
      const bone = this.bones[i];
      const parent = bone.parent;
      const dx = bone.x - parent.x;
      const dy = bone.y - parent.y;
      const dist = Math.sqrt(dx * dx + dy * dy);

      if (dist > 0) {
        const ratio = bone.size / dist;
        parent.x = bone.x - dx * ratio;
        parent.y = bone.y - dy * ratio;
      }
    }

    // 固定根节点位置
    const rootX = this.canvas.width / 2;
    const rootY = this.canvas.height / 2;
    const dx = rootX - this.root.x;
    const dy = rootY - this.root.y;
    this.root.x = rootX;
    this.root.y = rootY;

    // 正向：从根节点向末端，使用 follow() 算法
    for (let i = 0; i < this.bones.length; i++) {
      const bone = this.bones[i];
      bone.x += dx;
      bone.y += dy;
      bone.follow(true);
    }
  }

  draw() {
    const ctx = this.ctx;
    ctx.clearRect(0, 0, this.canvas.width, this.canvas.height);

    // 绘制网格背景
    ctx.strokeStyle = 'rgba(48, 54, 61, 0.3)';
    ctx.lineWidth = 1;
    const gridSize = 40;
    for (let x = 0; x < this.canvas.width; x += gridSize) {
      ctx.beginPath();
      ctx.moveTo(x, 0);
      ctx.lineTo(x, this.canvas.height);
      ctx.stroke();
    }
    for (let y = 0; y < this.canvas.height; y += gridSize) {
      ctx.beginPath();
      ctx.moveTo(0, y);
      ctx.lineTo(this.canvas.width, y);
      ctx.stroke();
    }

    // 绘制根节点
    ctx.beginPath();
    ctx.arc(this.root.x, this.root.y, 8, 0, Math.PI * 2);
    ctx.fillStyle = 'rgba(248, 81, 73, 0.9)';
    ctx.fill();
    ctx.strokeStyle = 'rgba(248, 81, 73, 0.5)';
    ctx.lineWidth = 2;
    ctx.stroke();

    // 绘制骨骼
    for (const bone of this.bones) {
      bone.draw(ctx, this.lineWidth);
    }

    // 绘制末端节点（可拖拽）
    const endBone = this.bones[this.bones.length - 1];
    ctx.beginPath();
    ctx.arc(endBone.x, endBone.y, 12, 0, Math.PI * 2);
    ctx.fillStyle = this.dragging ? 'rgba(35, 197, 94, 0.9)' : 'rgba(88, 166, 255, 0.9)';
    ctx.fill();
    ctx.strokeStyle = 'rgba(255, 255, 255, 0.5)';
    ctx.lineWidth = 2;
    ctx.stroke();

    // 绘制鼠标目标点
    if (this.dragging || this.autoMode) {
      ctx.beginPath();
      ctx.arc(this.mouse.x, this.mouse.y, 6, 0, Math.PI * 2);
      ctx.fillStyle = 'rgba(210, 168, 255, 0.6)';
      ctx.fill();
    }

    // 绘制连接线（目标到末端）
    if (this.dragging) {
      ctx.beginPath();
      ctx.setLineDash([4, 4]);
      ctx.moveTo(endBone.x, endBone.y);
      ctx.lineTo(this.mouse.x, this.mouse.y);
      ctx.strokeStyle = 'rgba(210, 168, 255, 0.4)';
      ctx.lineWidth = 1;
      ctx.stroke();
      ctx.setLineDash([]);
    }
  }

  animate() {
    if (this.autoMode) {
      this.autoTime += 0.02;
      const cx = this.canvas.width / 2;
      const cy = this.canvas.height / 2;
      const radius = Math.min(this.canvas.width, this.canvas.height) * 0.35;
      this.mouse.x = cx + Math.cos(this.autoTime) * radius * 0.8;
      this.mouse.y = cy + Math.sin(this.autoTime * 1.3) * radius * 0.6 + Math.sin(this.autoTime * 0.7) * 50;
      this.reach(this.mouse.x, this.mouse.y);
    } else if (this.dragging) {
      this.reach(this.mouse.x, this.mouse.y);
    }

    this.draw();
    requestAnimationFrame(() => this.animate());
  }

  bindEvents() {
    window.addEventListener('resize', () => {
      this.resize();
      this.initBones();
    });

    this.canvas.addEventListener('mousedown', (e) => {
      const rect = this.canvas.getBoundingClientRect();
      const x = e.clientX - rect.left;
      const y = e.clientY - rect.top;
      const endBone = this.bones[this.bones.length - 1];
      const dist = Math.sqrt((x - endBone.x) ** 2 + (y - endBone.y) ** 2);

      if (dist < 40) {
        this.dragging = true;
        this.mouse.x = x;
        this.mouse.y = y;
      }
    });

    this.canvas.addEventListener('mousemove', (e) => {
      const rect = this.canvas.getBoundingClientRect();
      this.mouse.x = e.clientX - rect.left;
      this.mouse.y = e.clientY - rect.top;
    });

    window.addEventListener('mouseup', () => {
      this.dragging = false;
    });

    // 触摸支持
    this.canvas.addEventListener('touchstart', (e) => {
      e.preventDefault();
      const rect = this.canvas.getBoundingClientRect();
      const touch = e.touches[0];
      const x = touch.clientX - rect.left;
      const y = touch.clientY - rect.top;
      const endBone = this.bones[this.bones.length - 1];
      const dist = Math.sqrt((x - endBone.x) ** 2 + (y - endBone.y) ** 2);

      if (dist < 50) {
        this.dragging = true;
        this.mouse.x = x;
        this.mouse.y = y;
      }
    }, { passive: false });

    this.canvas.addEventListener('touchmove', (e) => {
      e.preventDefault();
      const rect = this.canvas.getBoundingClientRect();
      const touch = e.touches[0];
      this.mouse.x = touch.clientX - rect.left;
      this.mouse.y = touch.clientY - rect.top;
    }, { passive: false });

    window.addEventListener('touchend', () => {
      this.dragging = false;
    });

    // 控制面板事件
    document.getElementById('boneCount').addEventListener('input', (e) => {
      this.boneCount = parseInt(e.target.value);
      document.getElementById('boneCountVal').textContent = this.boneCount;
      this.initBones();
    });

    document.getElementById('boneSize').addEventListener('input', (e) => {
      this.boneSize = parseInt(e.target.value);
      document.getElementById('boneSizeVal').textContent = this.boneSize;
      this.initBones();
    });

    document.getElementById('lineWidth').addEventListener('input', (e) => {
      this.lineWidth = parseFloat(e.target.value);
      document.getElementById('lineWidthVal').textContent = this.lineWidth;
    });

    document.getElementById('modeDrag').addEventListener('click', () => {
      this.autoMode = false;
      document.getElementById('modeDrag').classList.add('active');
      document.getElementById('modeAuto').classList.remove('active');
    });

    document.getElementById('modeAuto').addEventListener('click', () => {
      this.autoMode = true;
      document.getElementById('modeAuto').classList.add('active');
      document.getElementById('modeDrag').classList.remove('active');
    });

    document.getElementById('toggleCode').addEventListener('click', () => {
      const panel = document.getElementById('codePanel');
      panel.style.display = panel.style.display === 'none' ? 'block' : 'none';
    });
  }
}

// 启动
new IKSkeleton();
</script>

</body>
</html>
