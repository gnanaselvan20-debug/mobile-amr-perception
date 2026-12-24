# Mobile AMR Perception — prototype

A browser-based Android camera perception demo using TensorFlow.js and COCO-SSD.

## Run it
1. Extract the ZIP.
2. Host the `mobile-amr-perception` folder on any HTTPS static host (for example GitHub Pages, Netlify, or Cloudflare Pages), or run a local development server.
3. Open the HTTPS URL in Chrome on Android.
4. Allow camera permission, wait for **MODEL READY**, then tap **Start camera**.

Camera access normally requires HTTPS (or localhost). The first model load requires an internet connection because TensorFlow.js and COCO-SSD are loaded from jsDelivr CDN.

## Included
- Rear/front camera switching
- Live common-object detection with bounding boxes and confidence
- Detection list and left/centre/right image zones
- Rough near/mid/far image-size heuristic
- Heuristic least-occupied image direction
- Optional audible warning and PNG snapshot

## Limitations
- COCO-SSD is a general-purpose model. It does not reliably identify warehouse-specific objects such as pallet-rack beams, rack bays, pallet loads or AMRs.
- Near/mid/far is NOT a metric distance measurement. It is estimated from bounding-box area and is affected by object size and camera perspective.
- Free-direction is only a heuristic based on detection counts; it is not free-space segmentation.
- No SLAM, depth sensor fusion, collision avoidance, robot control or safety certification.
- Do not use this prototype to control a moving robot or as a personnel safety system.

## Next engineering steps
1. Add a warehouse-specific labelled dataset and train/fine-tune a detector for pallets, racks, forklifts, AMRs and people.
2. Add monocular/stereo depth estimation with calibration and uncertainty display.
3. Add semantic free-space segmentation.
4. Add visual-inertial odometry / SLAM and map persistence.
5. Integrate ROS 2 through a separate robot-side gateway with safety-rated obstacle sensing.
