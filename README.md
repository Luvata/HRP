# Heuristic Residual Policy — talk videos

Simulation clips that go with the Heuristic Residual Policy slides (Beamer version 4, December 2026).
Browse them on the GitHub Pages site for this repository: https://luvata.github.io/HRP/

The main page is a short scrolling story: twelve findings, one per screen, each with its result and a set of clips. Press the down arrow, Page Down or Space for the next finding, and the left and right arrows for other clips of the same finding. The full set is on a second page, https://luvata.github.io/HRP/all.html, which follows the order of the talk and ends with two parts beyond the talk: the G programs, which are not on the main page, and C v5, a program for four kinds of disturbance, which is the fourth part of the main page. Each block there names the slide it supports, restates the point with its numbers, and shows the clips behind it. A gold frame marks steps where the program replaces the policy's commands, a purple frame marks the handwritten Retry baseline, and a dashed frame marks steps where the stuck-joint program changes the low-level controller.

| Part of the talk | Slides | Clips in `videos/` |
|---|---|---|
| Before the rebuild: the November rule | 4, B2 | `problem_*`, `fail_stall_*`, `best_1p6_*`, `phase1_*` (18 earlier clips) |
| 1. Friction change | 7–10 | `plate`; held-out rescues `fr-125-*`, `fr-130-*`; beyond the tuned range `fr-140-*`, `fr-150-*`, `fr-160-*` |
| 2. Object displacement | 11–14, B6 | `cup`, `s2-cand-object`, `s2-cand-long`; held-out rescues `dr-cosmos-*`, `dr-oft-*`, `dr-pi05-*`; one case on three policies `tr-cross`, `tr-2` to `tr-6`, and cases where d10 also breaks runs, `trc-1`, `trc-2`; a learned student trained on d10's corrections against d10, `bc-1` to `bc-4`; `s2-cross`, `s2-oft`, `s2-pi`, `s2-pi-loss`, `bowl`, `d10-slide`, `s3-d10-false` |
| 3. Stuck joint | 15–20, B7 | `joint1`; L2 rescues `jt-*`; commands against the controller `jt4-*`; `joint2` |
| 4. G programs: one program for many kinds of trouble | beyond the talk | round 1 against round 2 `g3-s1`, `g3-s2`; validation `g3-v1` to `g3-v4`; frozen G1B `g1b-shove`, `g1b-slide`, `g1b-oft`; a one-decision rule against Retry `g6-drop`, `g6-slide`, `g6-oft-drop` |
| 5. C v5: one program for four kinds of disturbance | beyond the talk | Cosmos `c5-milk`, `c5-drop`, `c5-shove`, `c5-bowl`, `c5-revisions`; new policies `c5-pi-slide`, `c5-oft-milk`, `c5-pi-bowl`, `c5-pi-mug`, `c5-pi-milk`, `c5-counter-c`, `c5-counter-o`, `c5-counter-p`; practice runs `c5-practice-bowl`, `c5-practice-juice`, `c5-practice-sauce` |

Each part has a group of held-out test cases where the program turns a native failure into a success. The friction clips are reruns of test starts with cameras on; the stuck-joint clips replay the logged actions; the displacement clips and the round 1, round 2 and validation G clips use the frames recorded in the test runs; the G1B clips come from earlier recordings, with their edit frame redrawn in gold; the one-decision rule clips replay the logged actions. The student clips use the frames recorded in the Study 4 runs. The C v5 test clips replay the actions logged in the test runs and the practice clips use the recorded camera frames; they play in real time and carry their labels in the frame.

`posters/` holds a still image for each player clip. Friction levels in the November clips are not comparable with the current setting.

Simulations ran on the MGHPCC AI Computing Resource (AICR) and the Northeastern Explorer cluster.
