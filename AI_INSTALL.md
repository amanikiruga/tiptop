# TiPToP + M2T2 install & LIBERO-bridge journal

Running TiPToP's planner/perception backend on this FASRC node and swapping the
**droid-sim-evals (IsaacLab)** simulator for **LIBERO** (MuJoCo), reusing TiPToP
unchanged and only writing glue on the LIBERO side.

## Why LIBERO instead of droid-sim
- droid-sim-evals needs IsaacLab → **Ubuntu 22.04+**. This node is **Rocky Linux 8.10** → IsaacLab won't run.
- LIBERO is MuJoCo+EGL and already runs here (the `roboprog` repo uses it).
- TiPToP is fully decoupled from the simulator: `tiptop-server` (websocket) / `tiptop-h5` take a
  plain observation and return a joint-space plan. Nothing in `tiptop/` imports droid/isaac.
- LIBERO supplies everything TiPToP needs (verified by probing a real obs): `agentview_image`,
  metric depth (`get_real_depth_map`), intrinsics `K`, `cam2world` extrinsics, and
  `robot0_joint_pos` (7-DOF) → TiPToP's `q_init`. Robot is a Franka **Panda** → TiPToP `robot.type: panda`.

## Node / environment facts
- OS: Rocky Linux 8.10, **glibc 2.28** (key constraint). GPUs: 2× H100 80GB, driver CUDA 12.9, `nvcc` 12.9.
- `~/.bashrc` loads FASRC modules: `gcc/14.2.0`, `cuda/12.9.1`, `cmake/4.1.1` (these leak `CPATH`/`LIBRARY_PATH` — see gotchas).
- Conda env `test2` is unrelated and was **never touched**. TiPToP uses **pixi**, not conda.
- Repos on lab isilon: `/net/holy-isilon/ifs/rc_labs/ydu_lab/Lab/akiruga/{tiptop,M2T2}`.
- `roboprog` (LIBERO+ReKep) repo: `/net/holy-isilon/ifs/rc_labs/ydu_lab/Lab/akiruga/robotprogram`.

## Persistent env (added to ~/.bashrc)
```bash
export PIXI_CACHE_DIR=/net/holy-isilon/ifs/rc_labs/ydu_lab/Lab/akiruga/.pixi_cache  # same FS as repos → pixi hardlinks
```
For every pixi command in both repos also export:
```bash
export CONDA_OVERRIDE_GLIBC=2.31   # host glibc is 2.28; manifests pin >=2.31. Needed for the SOLVE.
```
pixi binary: `~/.pixi/bin/pixi` (v0.69.0). Pixi envs are project-local: `<repo>/.pixi/envs/default`.

## What was installed (all verified working)
1. **pixi** 0.69.0 → `~/.pixi/bin`.
2. **TiPToP base env**: `cd tiptop && pixi install` → torch 2.7.1 + CUDA, H100 visible, `tiptop` imports.
3. **cuRobo + cuTAMP**: `pixi run setup-planners` → cuTAMP **v0.0.5** (matches required), cuRobo solvers import.
   - Verified planning: `pixi run cutamp-demo --env pick_block --robot panda --motion_plan --disable_visualizer -n 256`
     → `Successful plan found!` (cuTAMP optimize + cuRobo IK + MotionGen all run on H100).
4. **M2T2** (cloned to `../M2T2`): env built; `pointnet2_ops` CUDA ext built; weights downloaded
   (`M2T2/weights/m2t2.pth`, md5 `1f8354df8e7f7be10c5edc05cba937a4`).
   - FPS CUDA kernel runs on H100; server `/health` → `{"status":"healthy","model_loaded":true}` on :8123.
5. **tiptop-server dry run**: warms up cuRobo MotionGen for **panda**, listens `ws://0.0.0.0:8765`,
   `/health` → `OK`, and reaches the M2T2 server at the configured `localhost:8123`.

## Gotchas hit & fixes (IMPORTANT — order matters)
1. **glibc 2.28 vs 2.31** — `pixi install` solve fails without `CONDA_OVERRIDE_GLIBC=2.31`. Holds at runtime.
2. **gcc-14 header leak (M2T2 build)** — `~/.bashrc`'s `module load gcc/14.2.0` injects gcc-14 headers via
   `CPATH`, which conda gcc-12 can't parse (`__m256bh`, `amx-complex` errors). Fix: strip them for builds:
   `env -u CPATH -u LIBRARY_PATH -u C_INCLUDE_PATH -u CPLUS_INCLUDE_PATH ...`
3. **CUDA 12.1 `fatbinary` segfault (M2T2 `pointnet2_ops`)** — conda's CUDA 12.1 `fatbinary` dies (signal 11)
   with `-compress-all`. Fix: build with the **system CUDA 12.9** nvcc instead (the one that built cuRobo):
   set `CUDA_HOME=/n/sw/helmod-rocky8/apps/Core/cuda/12.9.1-fasrc01/cuda`, prepend `$CUDA_HOME/bin` to PATH,
   and run the pip installs directly inside `pixi run bash -c` (the `setup` task force-sets `CUDA_HOME=$CONDA_PREFIX`).
   The 12.9-built ext runs fine against the cu121 torch runtime.
4. **open3d glibc (tiptop-server)** — pip `open3d==0.19` wheel needs `GLIBC_2.29` (missing on 2.28); imported by
   `tiptop/recording.py` so the server can't start. Fix: use the **conda-forge** open3d build (glibc 2.17 floor).
   Done by editing `pixi.toml`: moved `open3d` from `[pypi-dependencies]` to `[dependencies]`, then `pixi install`.
   (open3d 0.18 has no py3.12 wheel, so pip downgrade isn't an option.)

## Changes made to the tiptop repo (config/build only — no source code)
- `tiptop/config/tiptop.yml`: `robot.type: fr3_robotiq` → **`panda`** (matches LIBERO's Franka Panda).
- `pixi.toml`: `open3d` moved to conda `[dependencies]` (see gotcha 4). Lock re-solved; torch/cuRobo unchanged.

## How to run the backend (both servers)
```bash
# M2T2 grasp server (terminal 1)
cd /net/holy-isilon/ifs/rc_labs/ydu_lab/Lab/akiruga/M2T2
export PIXI_CACHE_DIR=/net/holy-isilon/ifs/rc_labs/ydu_lab/Lab/akiruga/.pixi_cache CONDA_OVERRIDE_GLIBC=2.31
env -u CPATH -u LIBRARY_PATH ~/.pixi/bin/pixi run server --port 8123

# TiPToP websocket planning server (terminal 2)
cd /net/holy-isilon/ifs/rc_labs/ydu_lab/Lab/akiruga/tiptop
export PIXI_CACHE_DIR=/net/holy-isilon/ifs/rc_labs/ydu_lab/Lab/akiruga/.pixi_cache CONDA_OVERRIDE_GLIBC=2.31
~/.pixi/bin/pixi run tiptop-server          # ws://0.0.0.0:8765, /health → OK
```
Note: the `CPATH`/`LIBRARY_PATH` strip is only needed for *building* (M2T2). Running is fine with modules loaded.
Gemini key: `~/.bashrc` has `GEMINI_API_KEY`; TiPToP's google-genai may want `GOOGLE_API_KEY` — TBD when we run a full inference.

## tiptop-server websocket protocol (the seam we drive from LIBERO)
- **Send** (msgpack via `msgpack_numpy`): `{rgb (H,W,3) uint8, depth (H,W) float32 m, intrinsics (3,3),
  world_from_cam (4,4), task str, q_init (7,)}`. Server first sends a metadata frame on connect (recv+discard).
- **Receive** (JSON): `{success, plan, error, save_dir}` where
  `plan = {version, q_init, steps:[{type:"trajectory", positions, velocities, dt} | {type:"gripper", action:"open"|"close"}]}`.
- TiPToP world frame = robot base. robosuite world ≠ base: Panda base at world `[-0.51, 0, 0.42]`, identity rot →
  `base_from_cam = cam2world` with translation minus `[-0.51,0,0.42]`. Joint vectors/plan are frame-independent.

## LIBERO bridge plan (next; all on roboprog side, TiPToP untouched) — see memory libero-tiptop-faithful-replay
- **Faithful joint-position replay** (NOT ReKep/OSC-delta tracking — user confirmed that "works terribly").
  Confirmed feasible: roboprog env has **robosuite 1.4.1** with a `JOINT_POSITION` controller + `load_controller_config`.
- Files to add under `robotprogram`:
  1. adapter.py: copy `robot0_joint_pos` into `robot_state` (1 line).
  2. small TiPToP websocket client (msgpack send / JSON recv).
  3. base-frame transform helper.
  4. `workflows/libero_tiptop.py` (dynamic-import workflow with `main(args)` — no registry edit needed).
  5. joint-position replayer: env with `JOINT_POSITION` controller, feed plan `positions` as absolute joint targets,
     gripper open/close at gripper steps.
- Scope limit: TiPToP is pick-and-place only — curate the pick-place LIBERO tasks (e.g. LIVING_ROOM basket/plate),
  not the articulated KITCHEN tasks (drawers/stove/microwave).

## LIBERO bridge — built & working (all in robotprogram, TiPToP untouched)
- `src/roboprog/tiptop_bridge.py`: `camera_inputs()` (obs->TiPToP, point cloud validated to 0.0 m vs the
  proven LiberoAdapter) + `query_tiptop()` (msgpack send / JSON recv). Uses LIBERO `agentview`.
  `GOOGLE_API_KEY` is set from `GEMINI_API_KEY`; the key DOES have gemini-robotics-er-1.6-preview access
  (an early 403 was transient).
- `workflows/libero_tiptop.py`: **absolute** joint replay (mirrors droid's LocalPlanClient) — q_init approach,
  stride-subsample to control rate, one absolute-target step per waypoint, settle, gripper holds.
  robosuite 1.4.1 JOINT_POSITION is delta-only; `configure_absolute()` makes it absolute via identity
  scaling (input_max=output_max=±3.2, reset cached action_scale) + kp=150 (reaches targets to <1 mrad).
  MUST re-fetch the controller after every reset (robosuite rebuilds robots[0]).
- `workflows/libero_tiptop_delta.py`: the older soft-delta replayer, kept as a fallback.
- **Grasp height fix (validated):** grasps landed ~2 cm too high (x/y perfect, base frame = link0 = 0.42 correct,
  depth validated) — a uniform vertical offset. Fixed with ONE global constant `GRASP_Z_CALIB=0.02` in
  tiptop_bridge.py (lowers every perceived object in the base frame). Reproducible, not per-object; set to
  0.0 to revert. With it, LIVING_ROOM_SCENE2 (alphabet_soup + tomato_sauce in basket) → check_success=True.
- Diagnostics (offline, reuse the saved plan, no servers): `diag_replay.py` (outcome + video),
  `inspect_grasp.py` (fingertip-vs-object geometry + grasp frames), `probe_abs_control.py`, `test_tiptop_obs.py`.

## Run a LIBERO eval (servers up per the commands above)
```bash
cd $ROBOTPROGRAM && source jobs/env.sh && export TIPTOP_URL=ws://localhost:8765
mamba run -n roboprog python3 -m roboprog.run libero_10 \
  --task "LIVING_ROOM_SCENE2_put_both_the_alphabet_soup_and_the_tomato_sauce_in_the_basket" \
  --workflow libero_tiptop --seed 0
```
Scope: TiPToP is pick-and-place only — use LIVING_ROOM / STUDY pick-place tasks, not the articulated KITCHEN
(drawer/stove/microwave) ones.

## Evaluation results (workflow `libero_tiptop`, absolute replay, seed 0)

### With GRASP_Z_CALIB = 0.02 (the #1 calibration)
| Scene | Task | Result | Notes |
|---|---|---|---|
| LIVING_ROOM_SCENE2 | alphabet_soup + tomato_sauce | ✅ **success** | both cans placed in basket |
| LIVING_ROOM_SCENE1 | alphabet_soup + cream_cheese_box | ❌ False | **wrong object**: placed cream_cheese (correct, box) + **tomato_sauce** (wrong can) instead of alphabet_soup; alphabet_soup never moved. Perception/grounding error, NOT execution. |
| LIVING_ROOM_SCENE2 | cream_cheese_box + butter | ❌ False | not yet diagnosed (grounding vs grasp) |
| STUDY_SCENE1 | book → caddy | ❌ no plan | cuTAMP: "No satisfying particles" (flat book hard to grasp) |
| LIVING_ROOM_SCENE5 | mugs → plates | ❌ error | "need at least one array to concatenate" (perception returned no grasps/objects) |

**Key finding:** motion/grasp/calibration is solid and GENERAL — SCENE1 cleanly grasped+placed a **box** (cream_cheese) AND a **can**, so the 2 cm calib generalizes across object shapes. The remaining failures are upstream: **object grounding** (similar-looking items → wrong can picked) and **task difficulty** (book unplannable; mugs perception empty). SCENE1's "looks successful" video is two objects in the basket, but one is the wrong can.

Video / plan paths (each dir also has `tiptop_plan.json`, `tiptop_result.json`):
- success: `/net/holy-isilon/ifs/rc_labs/ydu_lab/Lab/akiruga/robotprogram/outputs/libero_10/LIVING_ROOM_SCENE2_put_both_the_alphabet_soup_and_the_tomato_sauce_in_the_basket/libero_tiptop/20260531_222928/episode.mp4`
- SCENE1 (wrong-object): `/net/holy-isilon/ifs/rc_labs/ydu_lab/Lab/akiruga/robotprogram/outputs/libero_10/LIVING_ROOM_SCENE1_put_both_the_alphabet_soup_and_the_cream_cheese_box_in_the_basket/libero_tiptop/20260531_223254/episode.mp4`
- SCENE2 cream_cheese+butter: `/net/holy-isilon/ifs/rc_labs/ydu_lab/Lab/akiruga/robotprogram/outputs/libero_10/LIVING_ROOM_SCENE2_put_both_the_cream_cheese_box_and_the_butter_in_the_basket/libero_tiptop/20260531_223413/episode.mp4`
- offline diagnostics (reuse saved plan, no servers): `robotprogram/{diag_replay.py, inspect_grasp.py, check_settle.py, probe_abs_control.py, test_tiptop_obs.py}`

### Baseline GRASP_Z_CALIB = 0.0 (original, before #1) — A/B comparison (same 5 scenes, seed 0)
| Scene | Result (calib=0.0) | Result (calib=0.02) |
|---|---|---|
| SCENE2 alphabet_soup + tomato_sauce | ✅ success | ✅ success |
| SCENE1 alphabet_soup + cream_cheese_box | ❌ False | ❌ False |
| SCENE2 cream_cheese_box + butter | ❌ False | ❌ False |
| STUDY_SCENE1 book → caddy | ❌ no plan ("Shrunk OBB ... half extents <= 0") | ❌ no plan ("No satisfying particles") |
| SCENE5 mugs → plates | ❌ "need at least one array to concatenate" | ❌ same |
baseline videos: `.../LIVING_ROOM_SCENE2_..._tomato_sauce.../libero_tiptop/20260531_225148/episode.mp4` (success),
`.../SCENE1_..._cream_cheese_box.../20260531_225303/episode.mp4`, `.../SCENE2_..._butter.../20260531_225408/episode.mp4`

**CONCLUSION — the 2 cm calibration made NO net difference (confounded result).** Same pass/fail pattern with
and without it. Crucially, SCENE2 (alphabet+tomato) **succeeds with calib=0.0** too — so the earlier "calib fixed
tomato_sauce" was a CONFOUND: it compared calib + a *fresh* plan against no-calib + a *stale* plan (from the
delta-era run). cuTAMP/M2T2 plans vary run-to-run (grasp sampling), so the original tomato miss was plan
stochasticity, not a uniform vertical offset. **`GRASP_Z_CALIB` left at 0.0 (reverted).** Real blockers are
upstream and unchanged by calibration: object grounding (SCENE1 picks the wrong similar can), cuTAMP planning
robustness (caddy OBB / flat book), perception emptiness (mugs), and run-to-run grasp variance → need success
RATES over multiple seeds, not single runs.

## Video index — with vs without calibration (workflow `libero_tiptop`, absolute replay, seed 0)
Path pattern: `/net/holy-isilon/ifs/rc_labs/ydu_lab/Lab/akiruga/robotprogram/outputs/libero_10/<SCENE_DIR>/libero_tiptop/<TS>/episode.mp4`

| Scene | Without calib (0.0) | With calib (0.02) | Outcome |
|---|---|---|---|
| SCENE2 alphabet_soup + tomato_sauce | `20260531_225148` ✅ · `20260531_230308` ✅ (--debug) | `20260531_222928` ✅ | success both settings |
| SCENE1 alphabet_soup + cream_cheese_box | `20260531_225303` ❌ | `20260531_223254` ❌ | wrong object (placed tomato_sauce) both |
| SCENE2 cream_cheese_box + butter | `20260531_225408` ❌ | `20260531_223413` ❌ | fail both |
| STUDY_SCENE1 book → caddy | no video (planning failed) | no video (planning failed) | no plan |
| SCENE5 mugs → plates | no video (perception empty) | no video (perception empty) | no plan |

SCENE_DIR values:
- `LIVING_ROOM_SCENE2_put_both_the_alphabet_soup_and_the_tomato_sauce_in_the_basket`
- `LIVING_ROOM_SCENE1_put_both_the_alphabet_soup_and_the_cream_cheese_box_in_the_basket`
- `LIVING_ROOM_SCENE2_put_both_the_cream_cheese_box_and_the_butter_in_the_basket`

Pre-absolute (delta replayer, no calib, historical) — SCENE2 alphabet+tomato: `20260531_205247` (hit step cap),
`20260531_205646` (alphabet placed, tomato missed). Offline diagnostic: `robotprogram/diag_episode.mp4`.

Takeaway: the calib column changes nothing vs baseline — same outcomes per scene.

## Perception debug flag (off by default)
`python -m roboprog.run libero_10 --task "<...>" --workflow libero_tiptop --seed 0 --debug`
dumps perception to `<run_dir>/perception_debug/`:
- LIBERO inputs (what we send): `sent_rgb.png`, `sent_depth_colormap.png`, `wrist_rgb.png`
- `tiptop_server/` (copied from the server's returned save_dir): `bboxes_viz.png` (Gemini detections = semantics),
  `masks_viz.png` (SAM2 segmentation), `perception/depth.png`, `perception/grasps.pt` (M2T2 grasps),
  `perception/pointcloud.ply`, `perception/masks.npz`, `bboxes.json`, `cutamp_env.pkl`, `metadata.json`,
  `tiptop_plan.json`, and **`tiptop.rrd`** (full Rerun: point cloud + masks + detections + grasps + trajectory)
  — the .rrd is produced only if `tiptop-server` was started with `--rerun-mode save`.
Perception is single-shot (one capture → plan), so these are pictures; the execution is `episode.mp4`.

## Open items
- Object grounding: TiPToP picks the wrong similar-looking object (SCENE1: tomato_sauce vs alphabet_soup). Decide if it's Gemini detection vs instruction-grounding (TiPToP-side).
- Success is stochastic (cuTAMP grasp sampling) — measure success RATES over multiple seeds, not single runs.
- SAM2 (`sam.mode: local`) downloads `sam2.1_hiera_large.pt` on first use.
