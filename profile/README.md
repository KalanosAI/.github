# Kalanos AI

**Check your robot recordings before training.**

Kalanos audits LeRobot, HDF5, MCAP/ROS 2, CSV, and JSON recordings locally. It flags episodes worth a closer look, with evidence for frozen frames, flatlined signals, and timing issues where those checks apply.

## See one real finding

[![WetLab episode 13, frame 200: front, left-wrist, and right-wrist camera views. The audit flagged 99.8% of left-wrist frames as frozen, compared with 0% from the front camera.](https://raw.githubusercontent.com/KalanosAI/kalanos/main/docs/assets/wetlab-episode-13.jpg)](https://kalanos.ai/resources/episode-replay/wetlab-cap)

In episode 13 of WetLabRoboData's LeRobot dataset, the audit flagged **99.8% of left-wrist frames as frozen, compared with 0% in the front view**. In the replay, the robot moves in the front view while the left-wrist footage barely changes. That's a cue to replay, not a hardware diagnosis. The audit was incomplete, so this finding does not verify training readiness.

[Watch the replay](https://kalanos.ai/resources/episode-replay/wetlab-cap) · [Read the full audit](https://hub.kalanos.ai/d/%40kalanos/hf/wetlabrobodata/lerobot-data-cap)

## Start here

- [Kalanos Grader](https://github.com/KalanosAI/kalanos): Audit your own recordings locally.
- [GitHub Action](https://github.com/KalanosAI/kalanos-action): Run dataset checks in CI and choose which episode verdicts stop the workflow before training.
- [Kalanos MCP](https://github.com/KalanosAI/kalanos-mcp): Use published audits to select episodes and verify that LeRobot loads the intended subset. Source preview for supported LeRobot v3 datasets.

[Explore public dataset audits](https://hub.kalanos.ai) · [Ask a question or share a workflow](https://github.com/KalanosAI/kalanos/discussions) · [Report a bug](https://github.com/KalanosAI/kalanos/issues/new/choose)
