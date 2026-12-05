<!-- 整个项目卡片外层 -->
<div style="
    display: grid;
    grid-template-columns: 36% minmax(0, 1fr);
    column-gap: 1.25rem;
    align-items: center;
    margin-bottom: 40px;
    padding-bottom: 30px;
    border-bottom: 1px solid #eaeaea;
    width: 100%;
    box-sizing: border-box;
">
    <!-- 左侧视频 -->
    <div style="
        width: 100%;
        min-width: 0;
        aspect-ratio: 16 / 9;
        border-radius: 8px;
        overflow: hidden;
        background: #f1f5f9;
        box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    ">
        <video
            src="/Unitree_Project_web.mp4"
            autoplay
            loop
            muted
            playsinline
            preload="metadata"
            style="
                display: block;
                width: 100%;
                height: 100%;
                object-fit: cover;
                pointer-events: none;
            "
        ></video>
    </div>
    <!-- 右侧文字 -->
    <div style="
        width: 100%;
        min-width: 0;
        overflow-wrap: break-word;
        align-self: center;
    ">
        <h3 style="
            font-size: 1.25em;
            font-weight: bold;
            margin: 0 0 10px 0;
            color: #1e293b;
            line-height: 1.4;
        ">
            Unitree G1 Humanoid Reinforcement Learning Training & Sim2Sim Closed-loop Verification
            <a
                href="/Unitree_Project_web.mp4"
                target="_blank"
                rel="noopener noreferrer"
                style="
                    color: #3b82f6;
                    font-size: 0.85em;
                    text-decoration: none;
                    margin-left: 5px;
                    white-space: nowrap;
                "
            >[Demo]</a>
        </h3>
        <div style="
            font-style: italic;
            color: #64748b;
            margin-bottom: 15px;
            font-size: 0.95em;
            line-height: 1.5;
        ">
            Keywords: PPO, LSTM, Closed-loop validation, Domain Randomization, TensorBoard, MuJoCo, Sim2Sim, TorchScript
        </div>
        <div style="
            color: #475569;
            line-height: 1.5;
            font-size: 0.88em;
        ">
            Built RL training and simulation environments for Unitree G1, completing PPO training and policy export. Conducted single-factor reward parameter comparison experiments. Deployed TorchScript-exported policies to MuJoCo for Sim2Sim closed-loop tracking validation under dynamic velocity commands and GUI-based external force perturbations.
        </div>
    </div>
</div>

<!-- RL Insight Lab project -->
<div style="display:grid;grid-template-columns:36% minmax(0,1fr);column-gap:1.25rem;align-items:center;margin-bottom:40px;padding-bottom:30px;border-bottom:1px solid #eaeaea;width:100%;box-sizing:border-box;">
  <div style="width:100%;min-width:0;aspect-ratio:16 / 9;border-radius:8px;overflow:hidden;background:#0f172a;box-shadow:0 4px 10px rgba(15,23,42,0.18);">
    <video src="/RL_Insight_Lab_v3_2x_web.mp4" autoplay loop muted playsinline preload="metadata" style="display:block;width:100%;height:100%;object-fit:cover;pointer-events:none;"></video>
  </div>
  <div style="width:100%;min-width:0;overflow-wrap:break-word;align-self:center;">
    <h3>RL Insight Lab — Interactive Reinforcement Learning Platform <a href="https://shini-chi33.github.io/RL-insight-lab/" target="_blank" rel="noopener noreferrer">[Platform]</a> <a href="https://github.com/SHini-CHi33/rl-insight-lab" target="_blank" rel="noopener noreferrer">[GitHub]</a></h3>
    <div style="font-style:italic;color:#64748b;margin-bottom:15px;font-size:0.95em;line-height:1.5;">Keywords: Reinforcement Learning, TD Learning, DQN &amp; Variants, TD3, PPO, SAC, Bellman Operators, MathJax, SVG, JavaScript</div>
    <div style="color:#475569;line-height:1.5;font-size:0.88em;">Turned 173 pages of handwritten RL notes into an interactive learning platform covering TD Learning, DQN, TD3, PPO, and SAC. Six browser-based labs explore GridWorld planning, MC vs. TD, SARSA vs. Q-Learning, DQN variants, GAE, and PPO-Clip through adjustable parameters and step-by-step updates.</div>
  </div>
</div>

<!-- π0.5 LIBERO project -->
<div style="display:grid;grid-template-columns:36% minmax(0,1fr);column-gap:1.25rem;align-items:center;margin-bottom:40px;padding-bottom:30px;border-bottom:1px solid #eaeaea;width:100%;box-sizing:border-box;">
  <div style="display:grid;grid-template-columns:1fr 1fr;gap:6px;width:100%;min-width:0;aspect-ratio:16 / 9;border-radius:8px;overflow:hidden;background:#0f172a;box-shadow:0 4px 10px rgba(15,23,42,0.18);">
    <div style="position:relative;min-width:0;display:flex;flex-direction:column;justify-content:center;background:#000;">
      <video src="https://raw.githubusercontent.com/SHini-CHi33/pi05-libero-closed-loop/main/media/videos/libero90_task07_open_top_drawer_success_scene.mp4" controls style="display:block;width:100%;height:calc(100% - 21px);object-fit:contain;background:#000;"></video>
      <div style="height:21px;display:flex;align-items:center;justify-content:center;background:#14532d;color:#dcfce7;font-size:10px;font-weight:700;letter-spacing:0.08em;">SUCCESS</div>
    </div>
    <div style="position:relative;min-width:0;display:flex;flex-direction:column;justify-content:center;background:#000;">
      <video src="https://raw.githubusercontent.com/SHini-CHi33/pi05-libero-closed-loop/main/media/videos/libero90_task07_open_top_drawer_timeout_scene.mp4" controls style="display:block;width:100%;height:calc(100% - 21px);object-fit:contain;background:#000;"></video>
      <div style="height:21px;display:flex;align-items:center;justify-content:center;background:#78350f;color:#fef3c7;font-size:10px;font-weight:700;letter-spacing:0.08em;">TIMEOUT</div>
    </div>
  </div>
  <div style="width:100%;min-width:0;overflow-wrap:break-word;align-self:center;">
    <h3>π0.5 LoRA Fine-tuning &amp; Closed-loop Evaluation on LIBERO <a href="https://github.com/SHini-CHi33/pi05-libero-closed-loop" target="_blank" rel="noopener noreferrer">[GitHub]</a> <a href="https://github.com/SHini-CHi33/pi05-libero-closed-loop#results-at-a-glance" target="_blank" rel="noopener noreferrer">[Results]</a></h3>
    <div style="font-style:italic;color:#64748b;margin-bottom:12px;font-size:0.95em;line-height:1.5;">Keywords: VLA, π0.5, LoRA-enabled Fine-tuning, Flow Matching, LIBERO, MuJoCo, Robosuite, Closed-loop Evaluation</div>
    <div style="color:#475569;line-height:1.5;font-size:0.88em;">Fine-tuned a pretrained π0.5 vision-language-action policy on LIBERO demonstrations for 10K steps (batch size 16) using an OpenPI LoRA-enabled configuration. Built a closed-loop policy-server/client evaluation pipeline and completed all five LIBERO suites: 130 tasks, 650 episodes, and 234 successes (36.0%). Documented training loss, episode-level logs, task-wise results, and representative success/timeout rollouts. No matched Base evaluation is available for this checkpoint.</div>
    <div style="margin-top:9px;font-size:0.82em;color:#64748b;">Additional Wrist views: <a href="https://raw.githubusercontent.com/SHini-CHi33/pi05-libero-closed-loop/main/media/videos/libero90_task07_open_top_drawer_success_wrist.mp4" target="_blank" rel="noopener noreferrer">Success</a> · <a href="https://raw.githubusercontent.com/SHini-CHi33/pi05-libero-closed-loop/main/media/videos/libero90_task07_open_top_drawer_timeout_wrist.mp4" target="_blank" rel="noopener noreferrer">Timeout</a></div>
  </div>
</div>
