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
    <!-- Visual cover -->
    <div style="
        width: 100%;
        min-width: 0;
        aspect-ratio: 16 / 9;
        border-radius: 8px;
        overflow: hidden;
        background: linear-gradient(135deg, #0f172a 0%, #1e3a8a 52%, #164e63 100%);
        box-shadow: 0 4px 10px rgba(15,23,42,0.18);
        padding: 16px;
        display: flex;
        flex-direction: column;
        justify-content: space-between;
        color: #f8fafc;
        font-family: Arial, sans-serif;
    ">
        <div>
            <div style="font-size: 0.68rem; letter-spacing: 2px; color: #bfdbfe; font-weight: 700;">RL INSIGHT LAB</div>
            <div style="font-size: 1.32rem; font-weight: 700; line-height: 1.18; margin-top: 8px;">Understand the mechanism,<br>not just the formula.</div>
            <div style="font-size: 0.72rem; color: #cbd5e1; margin-top: 7px;">Interactive Reinforcement Learning</div>
        </div>
        <div style="display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 5px; font-size: 0.62rem; text-align: center;">
            <div style="padding: 6px 3px; border: 1px solid rgba(191,219,254,0.35); border-radius: 4px; background: rgba(255,255,255,0.08);">Bellman</div>
            <div style="padding: 6px 3px; border: 1px solid rgba(191,219,254,0.35); border-radius: 4px; background: rgba(255,255,255,0.08);">TD</div>
            <div style="padding: 6px 3px; border: 1px solid rgba(191,219,254,0.35); border-radius: 4px; background: rgba(255,255,255,0.08);">DQN</div>
            <div style="padding: 6px 3px; border: 1px solid rgba(191,219,254,0.35); border-radius: 4px; background: rgba(255,255,255,0.08);">GAE</div>
            <div style="padding: 6px 3px; border: 1px solid rgba(191,219,254,0.35); border-radius: 4px; background: rgba(255,255,255,0.08);">PPO</div>
            <div style="padding: 6px 3px; border: 1px solid rgba(191,219,254,0.35); border-radius: 4px; background: rgba(255,255,255,0.08);">Labs</div>
        </div>
    </div>
    <!-- Project description -->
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
            RL Insight Lab — Interactive Reinforcement Learning Platform
            <a href="https://shini-chi33.github.io/rl-insight-lab/" target="_blank" rel="noopener noreferrer" style="color: #3b82f6; font-size: 0.85em; text-decoration: none; margin-left: 5px; white-space: nowrap;">[Platform]</a>
            <a href="https://github.com/SHini-CHi33/rl-insight-lab" target="_blank" rel="noopener noreferrer" style="color: #3b82f6; font-size: 0.85em; text-decoration: none; margin-left: 5px; white-space: nowrap;">[GitHub]</a>
        </h3>
        <div style="
            font-style: italic;
            color: #64748b;
            margin-bottom: 15px;
            font-size: 0.95em;
            line-height: 1.5;
        ">
            Keywords: Reinforcement Learning, TD Learning, DQN & Variants, TD3, PPO, SAC, Bellman Operators, MathJax, SVG, JavaScript
        </div>
        <div style="
            color: #475569;
            line-height: 1.5;
            font-size: 0.88em;
        ">
            Based on 173 pages of handwritten reinforcement learning notes, developed an interactive knowledge system and algorithm-visualization platform. It covers TD Learning, DQN and its extensions, TD3, PPO, and SAC, preserving key mathematical derivations, algorithmic mechanisms, and conceptual connections. Six browser-based labs support interactive exploration: GridWorld planning with Value Iteration, Policy Iteration, and Truncated Policy Iteration; MC vs. TD; SARSA vs. Q-Learning; DQN vs. Double DQN; GAE; and PPO-Clip. Users can adjust parameters, inspect step-by-step calculations, and dynamically visualize Bellman operators and value-vector transformations.
        </div>
    </div>
</div>

