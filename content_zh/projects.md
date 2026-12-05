<!-- π0.5 LIBERO 项目 -->
<div style="display:grid;grid-template-columns:36% minmax(0,1fr);column-gap:1.25rem;align-items:center;margin-bottom:40px;padding-bottom:30px;border-bottom:1px solid #eaeaea;width:100%;box-sizing:border-box;">
  <div style="display:grid;grid-template-columns:1fr 1fr;gap:6px;width:100%;min-width:0;aspect-ratio:16 / 9;border-radius:8px;overflow:hidden;background:#0f172a;box-shadow:0 4px 10px rgba(15,23,42,0.18);">
    <div style="min-width:0;display:flex;flex-direction:column;justify-content:center;background:#000;">
      <video src="https://raw.githubusercontent.com/SHini-CHi33/pi05-libero-closed-loop/main/media/videos/libero90_task07_open_top_drawer_success_scene.mp4" controls playsinline preload="metadata" style="display:block;width:100%;height:calc(100% - 21px);object-fit:contain;background:#000;"></video>
      <div style="height:21px;display:flex;align-items:center;justify-content:center;background:#14532d;color:#dcfce7;font-size:10px;font-weight:700;letter-spacing:0.08em;">SUCCESS</div>
    </div>
    <div style="min-width:0;display:flex;flex-direction:column;justify-content:center;background:#000;">
      <video src="https://raw.githubusercontent.com/SHini-CHi33/pi05-libero-closed-loop/main/media/videos/libero90_task07_open_top_drawer_timeout_scene.mp4" controls playsinline preload="metadata" style="display:block;width:100%;height:calc(100% - 21px);object-fit:contain;background:#000;"></video>
      <div style="height:21px;display:flex;align-items:center;justify-content:center;background:#78350f;color:#fef3c7;font-size:10px;font-weight:700;letter-spacing:0.08em;">TIMEOUT</div>
    </div>
  </div>
  <div style="width:100%;min-width:0;overflow-wrap:break-word;align-self:center;">
    <h3>π0.5 LoRA 微调与 LIBERO 闭环评估 <a href="https://github.com/SHini-CHi33/pi05-libero-closed-loop" target="_blank" rel="noopener noreferrer">[GitHub]</a></h3>
    <div style="font-style:italic;color:#64748b;margin-bottom:10px;font-size:0.95em;line-height:1.5;">关键词：VLA、π0.5、LoRA-enabled Fine-tuning、Flow Matching、LIBERO、MuJoCo、Robosuite、闭环评估</div>
    <div style="color:#475569;line-height:1.5;font-size:0.88em;">基于 LIBERO 演示数据对预训练 π0.5 进行 10K steps 微调（Batch Size 16），采用 OpenPI LoRA-enabled 配置。搭建 Policy Server / LIBERO Client 闭环仿真评测流程，并整理训练 Loss、episode 记录、任务级统计及代表性成功/超时视频。</div>
    <div style="margin-top:10px;padding:9px 11px;border-left:3px solid #64748b;background:#f8fafc;color:#334155;font-size:0.84em;line-height:1.7;">
      <strong>成功率 · 每个任务 5 次尝试</strong><br/>
      Spatial <strong>50.0%</strong> &nbsp;·&nbsp; Object <strong>84.0%</strong> &nbsp;·&nbsp; Goal <strong>72.0%</strong> &nbsp;·&nbsp; LIBERO-10 <strong>40.0%</strong>
    </div>
    <div style="margin-top:8px;font-size:0.8em;color:#64748b;">当前 checkpoint 尚无同条件 Base 策略对照。</div>
  </div>
</div>

<!-- Unitree RL-Gym G1 源码精读笔记 -->
<div style="display:grid;grid-template-columns:36% minmax(0,1fr);column-gap:1.25rem;align-items:center;margin-bottom:40px;padding-bottom:30px;border-bottom:1px solid #eaeaea;width:100%;box-sizing:border-box;">
  <div style="width:100%;min-width:0;aspect-ratio:16 / 9;border-radius:8px;overflow:hidden;background:#faf8f8;box-shadow:0 4px 10px rgba(15,23,42,0.18);">
    <a href="https://shini-chi33.github.io/unitree-rl-gym-study/" target="_blank" rel="noopener noreferrer" style="display:block;width:100%;height:100%;">
      <img src="https://raw.githubusercontent.com/SHini-CHi33/unitree-rl-gym-study/main/site-assets/homepage-preview.svg" alt="Unitree RL-Gym G1 源码学习平台首页预览" style="display:block;width:100%;height:100%;object-fit:cover;object-position:top center;"/>
    </a>
  </div>
  <div style="width:100%;min-width:0;overflow-wrap:break-word;align-self:center;">
    <h3>Unitree RL-Gym G1 强化学习源码精读笔记 <a href="https://shini-chi33.github.io/unitree-rl-gym-study/" target="_blank" rel="noopener noreferrer">[学习平台]</a> <a href="https://github.com/SHini-CHi33/unitree-rl-gym-study" target="_blank" rel="noopener noreferrer">[GitHub]</a></h3>
    <div style="font-style:italic;color:#64748b;margin-bottom:12px;font-size:0.95em;line-height:1.5;">关键词：Unitree G1、人形机器人行走、PPO、RSL-RL、GAE、LSTM、PD 控制、Reward 设计、Quartz</div>
    <div style="color:#475569;line-height:1.5;font-size:0.88em;">围绕官方 Unitree RL-Gym G1 工程，搭建逐日源码精读笔记平台。目前整理了 13 篇学习笔记，覆盖任务注册、观测与动作、PD 控制、Reward、Rollout / GAE、Actor-Critic、PPO 更新和 LSTM 策略，并记录 Baseline 与 Action Rate Reward 单因素实验设计；Play / Sim2Sim 属于后续学习路线。</div>
  </div>
</div>
