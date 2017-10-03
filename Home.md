Papers + Datasets:

* "Learning Tactile Characterizations Of Object- And Pose-specific Grasps". No data set. Achieves "kernel-logistic regression model of pose- and touch-conditional grasp success probability". No particularly impressive (since the prediction is object specific) but shows simple regression problem in the pre-deep learning era. Probably a good cite. 
* "Columbia Grasp Database". (http://grasping.cs.columbia.edu/). Pre-computed grasps on 3D objects using a variety of robotic hands. 
* "Cornell Robot Learning Lab Database" (http://pr.cs.cornell.edu/grasping/rect_data/data.php). Dataset contains images of objects, point clouds and grasping rectangles. 
* "Dex-Net" (http://bair.berkeley.edu/blog/2017/06/27/dexnet-2.0/) "Datasets of parallel-jaw grasps across thousands of 3D CAD object models". Gives synthetic point clouds and grasps with robustness labels.
* "Google Grasping Dataset" (https://sites.google.com/site/brainrobotdata/home/grasping-dataset) "650,000 examples of robot grasping attempts.  The examples are grouped into batches that have identical feature keys"
* "Google Pouring Dataset" (https://sites.google.com/site/brainrobotdata/home/pouring-dataset) "We report results on two demonstrated tasks: door opening and liquid pouring. We collected about a dozen training videos for each task using a smart phone" (I think?)
* "Google Pushing Dataset" (https://sites.google.com/site/brainrobotdata/home/push-dataset) "59,000 examples of robot pushing motions, including one training set (train) and two test sets of previously seen (testseen) and unseen (testnovel) objects."
* Using Geometry to Detect Grasps in 3D Point Clouds https://arxiv.org/abs/1501.03100
* Grasp pose detection consists of three steps: sampling a large number of grasp candidates, classifying these candidates as viable grasps or not, and clustering viable grasps which are geometrically similar. https://github.com/atenpas/gpd