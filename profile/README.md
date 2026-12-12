# Kalanos AI

**Check your robot recordings before training.**

Kalanos audits LeRobot, HDF5, MCAP/ROS 2, CSV, and JSON recordings locally. It flags episodes worth a closer look, with evidence for frozen frames, flatlined signals, and timing issues where those checks apply. The grader is open source under [Apache-2.0](https://github.com/KalanosAI/kalanos/blob/main/LICENSE).

## See one real finding

[![WetLab episode 13, frame 200: front, left-wrist, and right-wrist camera views. The audit flagged 99.8% of left-wrist frames as frozen, compared with 0% from the front camera.](https://raw.githubusercontent.com/KalanosAI/kalanos/main/docs/assets/wetlab-episode-13.jpg)](https://kalanos.ai/resources/episode-replay/wetlab-cap)

In episode 13 of WetLabRoboData's LeRobot dataset, the audit flagged **99.8% of left-wrist frames as frozen, compared with 0% in the front view**. In the replay, the robot moves in the front view while the left-wrist footage barely changes.

[Watch the replay](https://kalanos.ai/resources/episode-replay/wetlab-cap) · [Read the full audit](https://hub.kalanos.ai/d/@kalanos/hf/wetlabrobodata/lerobot-data-cap)

*The audit was incomplete. This finding gives you a reason to replay, without establishing a hardware fault or training readiness.*

## Start here

From an activated Python environment, replace `./recordings` with the path to your local dataset.

```bash
python -m pip install kalanos
kalanos grade ./recordings --report audit.html
```

Open `audit.html` to see the findings and which checks ran. For HDF5 or MCAP, install `"kalanos[hdf5]"` or `"kalanos[mcap]"` instead.

- [Kalanos Grader](https://github.com/KalanosAI/kalanos): Audit your own recordings locally.
- [GitHub Action](https://github.com/KalanosAI/kalanos-action): Run dataset checks in CI and choose which episode verdicts stop the workflow before training.
- [Kalanos MCP](https://github.com/KalanosAI/kalanos-mcp): Use published audits to select episodes and verify that LeRobot loads the intended subset. Source preview for supported LeRobot v3 datasets.
- [Kalanos Tracking](https://github.com/KalanosAI/kalanos-tracking): Log audit results to existing W&B, MLflow, Trackio, or TensorBoard runs. The [current PyPI release](https://pypi.org/project/kalanos-tracking/) requires grader 0.10.x (0.10.3 or later); it does not support 0.11+.

[Visit kalanos.ai](https://kalanos.ai) · [Explore public dataset audits](https://hub.kalanos.ai) · [Ask a question or share a workflow](https://github.com/KalanosAI/kalanos/discussions) · [Report a bug](https://github.com/KalanosAI/kalanos/issues/new/choose)
