## _Summary_

   DemoParrallelFish2 want to show how to properly
   setup MultiThreading simulation in case there are
   multiple simulation instance in scene.
   
## _Hints_

   For each individual instance(BoidManger) set it simulation type to AtomicMultiThreading.
   And add a single Atomic Updater game object in scene.
   
   This demo use POOL_TRANS flock type. All fish is batching rendered using GUP Instancing.
   Fish Sample script read a fish mesh with vertex animation and FishVA materail to 
   use gup instancing rendering method.  Material use gup instancing should turn on
   enable instancing if available.
   
## _ScreenShot_

   ![ScreenShot](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Images/Demo/DemoParrallelFish2-ss.png)
   
## _VideoLink_

[bilibili](https://www.bilibili.com/video/av35041909/?p=22)
[youtobe](https://www.youtube.com/watch?v=bZffBNImyi4)