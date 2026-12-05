<!-- π0.5 LIBERO 项目 -->
<div style="display:grid;grid-template-columns:36% minmax(0,1fr);column-gap:1.25rem;align-items:center;margin-bottom:40px;padding-bottom:30px;border-bottom:1px solid #eaeaea;width:100%;box-sizing:border-box;">
  <div style="display:grid;grid-template-columns:1fr 1fr;gap:6px;width:100%;min-width:0;aspect-ratio:16 / 9;border-radius:8px;overflow:hidden;background:#0f172a;box-shadow:0 4px 10px rgba(15,23,42,0.18);">
    <div style="min-width:0;display:flex;flex-direction:column;justify-content:center;background:#000;">
      <video src="https://raw.githubusercontent.com/SHini-CHi33/pi05-libero-closed-loop/main/media/videos/libero90_task07_open_top_drawer_success_scene.mp4" controls style="display:block;width:100%;height:calc(100% - 21px);object-fit:contain;background:#000;"></video>
      <div style="height:21px;display:flex;align-items:center;justify-content:center;background:#14532d;color:#dcfce7;font-size:10px;font-weight:700;letter-spacing:0.08em;">SUCCESS</div>
    </div>
    <div style="min-width:0;display:flex;flex-direction:column;justify-content:center;background:#000;">
      <video src="https://raw.githubusercontent.com/SHini-CHi33/pi05-libero-closed-loop/main/media/videos/libero90_task07_open_top_drawer_timeout_scene.mp4" controls style="display:block;width:100%;height:calc(100% - 21px);object-fit:contain;background:#000;"></video>
      <div style="height:21px;display:flex;align-items:center;justify-content:center;background:#78350f;color:#fef3c7;font-size:10px;font-weight:700;letter-spacing:0.08em;">TIMEOUT</div>
    </div>
  </div>
  <div style="width:100%;min-width:0;overflow-wrap:break-word;align-self:center;">
    <h3>π0.5 LoRA 微调与 LIBERO 闭环评估 <a href="https://github.com/SHini-CHi33/pi05-libero-closed-loop" target="_blank" rel="noopener noreferrer">[GitHub]</a> <a href="https://github.com/SHini-CHi33/pi05-libero-closed-loop#results-at-a-glance" target="_blank" rel="noopener noreferrer">[实验结果]</a></h3>
    <div style="font-style:italic;color:#64748b;margin-bottom:12px;font-size:0.95em;line-height:1.5;">关键词：VLA、π0.5、LoRA-enabled Fine-tuning、Flow Matching、LIBERO、MuJoCo、Robosuite、闭环评估</div>
    <div style="color:#475569;line-height:1.5;font-size:0.88em;">基于 LIBERO 演示数据对预训练 π0.5 进行 10K steps 微调（Batch Size 16），采用 OpenPI LoRA-enabled 配置。搭建 Policy Server / LIBERO Client 闭环仿真评测流程，完成五个 Suite 共 130 个任务、650 次 episode 评测，成功 234 次（36.0%）。整理训练 Loss、episode 记录、任务级统计及代表性成功/超时视频。当前 checkpoint 尚无同条件 Base 对照，不据此声称性能提升。</div>
    <div style="margin-top:9px;font-size:0.82em;color:#64748b;">Wrist 视角：<a href="https://raw.githubusercontent.com/SHini-CHi33/pi05-libero-closed-loop/main/media/videos/libero90_task07_open_top_drawer_success_wrist.mp4" target="_blank" rel="noopener noreferrer">成功案例</a> · <a href="https://raw.githubusercontent.com/SHini-CHi33/pi05-libero-closed-loop/main/media/videos/libero90_task07_open_top_drawer_timeout_wrist.mp4" target="_blank" rel="noopener noreferrer">超时案例</a></div>
  </div>
</div>
