# Alien: Isolation VR — SfM Tracking Pipeline Handoff

**For:** Saba Kolahchian
**From:** Mark Miller

---

## The Science Goal

We have first-person VR gameplay recordings from ~80 participants playing *Alien: Isolation*. The goal is to extract **6-DOF head motion trajectories** — position and orientation of the headset at every frame — so we can analyze movement patterns across participants.


Based upon what you told me during the call and the one video I was working with the most, it seems like the data I’d expect us to get is:
- Tracking data (head orientation and position relative to the virtual world) for every frame that doesn’t have a menu or loading screen
- Event detections, like menu opens, deaths, and potentially other things I haven’t discovered but you probably know.
## Structure from Motion

SfM (Structure from Motion) reconstructs a 3D scene and camera trajectory from a video by finding the same physical points across many frames and solving for where the camera must have been to produce those observations. It was designed for photography but works on game video because the headset renders a consistent synthetic 3D world — features like rivets, panels, and text are stable across views.

\[Saba - Claude wrote this, lmk whether it’s helpful] **In game dev terms:** think of SfM as building a navmesh and player path from video evidence alone, without access to the game engine's transform data. The output is a point cloud (the scene) and a camera pose (4×4 matrix) for each registered frame.

The tool we're using is **COLMAP**, open-source, runs on the command line. I recall it from my AR startup days - long tine ago, lots of fun.

## Roadmap

This is a fairly large computational project, with an uncertain match between the data and the process. The overall loop for this old-style computer vision is (a) try an approach, (b) see where it fails (c) pick a failure (d) make a heuristic to bridge that failure (larger model, more frames, filter, manual input, etc), (e) see if that fix scales, (f) return to a. 

To give you an example, I’d like to run through the first handful of things I did and why I did them.
- scoping
	- Confirm whether COLMAP is still the right tool
		- Follow-up by confirming it can handle multiple passes of the same scene (it's not only visual odometry)
	- Claude proposes one big run on all frames of the video
	- I disagree - I decide to set up a world model first before running on all frames (based upon my experience and this being on CPU)
- I decide the first step is to see if multiple videos can be registered against each other (arbitrarily selecting 1FPS)
	- I ask Claude to install COLMAP, this takes a while.
	- Claude (autonomously) runs into an Out-Of-Memory error and shrinks the source images by 2x (this is good and what I'd do!)
	- Claude discovers no good pairs and concludes the motion is only rotation with little translation - it is correct that this is the most likely conclusion, but it's probably, idk, 20% likely, but it just assumes it to be the case.
- Now my main question is “why didn’t this work”
	- I ask some clarification questions about whether poses can be hand-estimated in order to build the system if necessary. (Is this a question of possibility or efficiency?)
	- Then I switched to the other machine using the handoff file, Claude installed COLMAP
	- Claude ran COLMAP reconstruction on a passage 5:07-5:19 on 109.mp4 at 4FPS, and got pairs but no calibrated (it wasn't the same problem as before - to Claude's knowledge, it's a pair of images that share planar information but not depth information)
- I try a smaller set
	- Knowing what I know about the dataset, I know there is translation, so I know it's not the content itself. The next thing I ask is to process 0:38-0:42 in 176.mp4 at 15 frames per second. 
	- Claude runs into the same result, and is now more confident it's a clip selection problem. 
	- I get frustrated and insist it has forward motion - now it's time to VISUALIZE by asking it to select 10 frames and run matching between them - this is similar to images I've used in the past with CV - I want to see the feature locations and where the features are.
	- Claude "views" the image and notices the features are all in one part of the image, and so suggests histogram normalization. I think it can't hurt, but it's probably not the problem, and at that point, I was traveling and couldn't take a look at the image, so I just told it to go ahead.
	- Later, I check the image and correct Claude that in fact the points are not just planar.
- We try camera model mismatches
	- Next up, it provides the next plausible answer: camera model mismatch.
	- First we try camera model (distortion - that was something I had in mind but upon checking the frames after it didn't improve things I realized I was wrong)
	- Second we try different focal lengths. There was progress!
	- Now the results did produce uncalibrated pairs. 
	- It runs the mapping process, and the motion was largely forward. Milestone reached!
- Now I want to better estimate the focal length, which involves a larger model
	- No preprocessing is needed ()
	- I want to look at the outliers, had some challenges with the GUI
	- I notice that the frames have 
	- Discover "snap turns" are difficult to parse - with the wrong focal length, turning 30 degrees and no position difference actually looks like a different type of motion. 
- What’s the FPS for those moments?
	- We change the matching rate and it's better - 
	- Now, let's explore minimal FPS rate, at least for this clip - that can probably give me an estimate of the framerate (which is key to runtime) within 4x.
	- I scale it up to the entire modl - it creates 11 models, lots of splits 
- Can we bridge as many of these gaps as possible?
	- so my approach is to add in 15fps between those segments...
	- this takes a lot of fiddling
	- lots of arguing with the model - it doesn't seem like the approach is automatically bridging the hard parts
	- try fooloing around with adaptive sampling
	- had to tweak exhaustive matching, etc... 
	- eventually the bundle adjustment & relaxing match parameters & iterate process ends up bridging one of the snap turn gaps.
- this is when I feel like the unknown unknowns are mostly known unknowns now.


The roadmap I’ve proposed (to use if you want) is:
- Bridge remaining gaps in participant 179’s model
- Try to register a handful of images (an image per ten seconds) from 3-5 other participants and see what works.
- try to register a segment of images at 60 frames per second from a participant that has a working model and see the jitter / tracking loss.
	- validate pose and motion here
	- bundle adjust if necessary
	- make bundle adjustment efficient if necessary
- Draft approach for automated participant registration
- Run automated participant registration and iterate


## Data and Compute

- Each participant has one video file (540×540, 60fps, needs to be cropped to remove letterbox)
- On my laptop from 2020 (I think it has an i5 processor) It took about two hours to run the future extraction, matching, and mapping on the adaptively sampled version of video 179. A decent GPU will speed this up, but I’m not sure how much. There is a good chance you have more experience with GPUs than I do, because i was never a video gamer.


## SfM Pipeline — What Each Step Does

By Claude

| Step                   | COLMAP command       | What it does                                                                                                         |
| ---------------------- | -------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Feature extraction** | `feature_extractor`  | Finds distinctive keypoints (SIFT features) in each image — corners, edges, repeating patterns                       |
| **Matching**           | `vocab_tree_matcher` | Finds pairs of images that share keypoints, without comparing every pair (uses a visual vocabulary index for speed)  |
| **Mapping**            | `mapper`             | Incrementally builds a 3D model by triangulating matched keypoints across image pairs and solving for camera poses   |
| **Registration**       | `image_registrator`  | Given a finished model, registers a new image into it (finds where the camera was for that image)                    |
| **Bundle adjustment**  | `bundle_adjuster`    | Global nonlinear optimization — adjusts all camera poses and 3D points simultaneously to minimize reprojection error |
| **Model merger**       | `model_merger`       | Aligns two separately-built models into one coordinate system using shared frames as anchors                         |

**Reprojection error** is the main quality metric: for each 3D point visible in multiple images, project it back into each image and measure the pixel distance to the original keypoint detection. Under 1.5px is good; over 3px is a sign something is wrong.

---


## Camera Parameters

I don’t know the FOV of the video - initially, I was thinking it was 90°, but both the focal length estimates as well as a visual inspection made me think it was narrower than that. Right now I think it’s estimated to be about 54°, and it should be pretty close to the real version. Getting the right focal length is important because it’s the conversion between rotational motion and translational motion – if it’s too far off, the model won’t converge. 

```
Model:  SIMPLE_PINHOLE
f:      527  (focal length in pixels — confirmed by bundle adjustment on two independent models)
cx, cy: 270, 270  (principal point — image center for 540×540)
```


## What Breaks Tracking

There are two main failure types. **Most** tracking works fine; these are the cases to diagnose when something goes wrong.

### 1. Snap turns
Instantaneous ~30-45 degree rotation in a single frame (the player tapped the joystick). COLMAP's incremental mapper loses the thread because no features match across the discontinuity. Most snap turns do not break the model — the vocab tree matcher finds bridging frames from other times the player looked in that direction. But snap turns are the most common cause of model breaks when they do fail.

### 2. Menus and Screens

Menus in the recording break COLMAP’s assumptions about space – menus are going to be similar across frames and not really be located in 3-D space, the person just moves their head around rotationally. As far as I know, it also looks like menus are used to reset the location of a player, so large gaps in space may make sense when a menu is opened or closed. Death and restart events and loading screens also have this quality.

In order to have some understanding without manually checking frame by frame, Right now, my approach is to detect which scenes have a lot of pixels darker than 2/255. As with all of these characteristics, be prepared to quickly check whether they are valid if it seems like they may be leading to downstream problems.

**Current best filter:** `threshold=2, percentage=95%` — flag a frame as dark if ≥95% of its pixels have grayscale value ≤2. This catches pause/loading screens (which have ~98% of pixels at 0–2) while keeping real dark gameplay (dark corridors, vents have a tail extending through values 2–14). Flags ~18% of frames.

**Death/restart detection is an open problem.** Working hypothesis: death produces a dark frame sequence that returns the player to a fixed spawn location — detectable as a spatial discontinuity in the 3D trajectory combined with a dark frame run. The job is to spot check candidate events, identify the signature, implement a filter, check how well it works, and iterate.

## Validation Criteria

Validation is not a binary unless you define what you’re validating the data for. 

As a first pass, check for:
- The 3D trace of camera positions is spatially continuous — no unexplained jumps in position
- Head orientation changes are continuous — no unexplained large jumps, **except** at known snap turn timestamps
- Frame coverage is high — gaps in registration are explained by dark frames or known model breaks
- Reprojection error stays below ~1.5px across the model

Tools:
- `overview_3d.py` — side-by-side video + 3D trajectory with model color coding; best first look at any result
- `pose_outlier_plot.py` — per-model rank plot of camera distance from centroid; spatial outliers appear top-left

---

## Toolbox

> **Note:** All scripts in this directory are AI-generated (Claude Sonnet). They work, but they may not do the most useful thing, they may do outdated things, they may not do what they are named to do, and they may make assumptions that are difficult to be aware of.

| Script                        | What it does                                                                            |
| ----------------------------- | --------------------------------------------------------------------------------------- |
| `adaptive_sample.py`          | Adaptive frame sampler — extracts frames at variable rate based on visual change        |
| `run_full_v1.py`              | Full pipeline: sample → filter → extract → match → map → report                         |
| `bridge_models.py`            | Bridge two COLMAP models: tries model_merger, falls back to image_registrator           |
| `minimap_bridge.py`           | 60fps window extractor for difficult snap-turn gaps                                     |
| `build_brightness_matrix.py`  | Builds 256×N cumulative pixel histogram matrix from video                               |
| `plot_brightness_heatmap.py`  | Heatmap: X=time, Y=threshold, color=dark pixel fraction                                 |
| `plot_dark_threshold_grid.py` | Grid: X=threshold (0–255), Y=% cutoff, color=images flagged                             |
| `dark_boundary_collage.py`    | Shows 10 borderline-kept and 10 borderline-flagged frames at any (threshold, %) setting |
| `inspect_merged.py`           | Reprojection artifacts, SIFT boundary visualization, trajectory video                   |
| `full_model_video.py`         | 5× speed video of registered frames + 3D trajectory                                     |
| `overview_video.py`           | 10× speed overview with timeline bar and model color coding                             |
| `overview_3d.py`              | Same as overview_video + 3D point cloud panel                                           |
| `pose_outlier_plot.py`        | Per-model log-log rank plot of camera distance from centroid                            |


## Diagnostic Loop

1. Try something you want to do with decent defaults.
2. Understand where the approach breaks well enough to come up with hypotheses that you can check as to why it’s breaking.
3. Test the hypothesis cheaply. If you get the results, you expect, go back to number one. If you don’t, go to number two.
4. Iterate.



## Getting Help

Mark is available to consult on:
- COLMAP failures that don't match the known taxonomy
- Geometry / math questions
- Pipeline design decisions

When something breaks: describe what the overview video shows at the failure point, the reprojection error before and after the gap, and what you tried. A screenshot of the 3D trace and the boundary collage are usually enough to diagnose.
