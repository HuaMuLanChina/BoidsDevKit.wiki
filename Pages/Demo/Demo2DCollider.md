## _Summary_

   Demo2DCollider is the Demo scene to show basic usage of 2D kit collider and collider setup scenairo.

## _Hints_

   For creating 2d kit colliders, add empty Unity gameobject and attach proper
   kit collider to it. The important point is that give the gameobject with
   kit collider a Tag. And this Tag will be used in TagedWMCollider rule.
   TagedWMCollider rule will find collider by its ColliderTag setting.
   
   ![kit collider tag](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Images/Demo/Demo2DCollider-Tag.png)
   ![kit collider rule](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Images/Demo/Demo2DCollider-Rule.png)
   
   For flock setting, after add flock rules(Seperation,Alignment,Cohension...)
   , add TagedWMCollider rule to flock rules. Set proper tag used by kit collider.
   In simulation flock with TagedWMCollider rule will try to  avoid kit collider.
   
## _ScreenShot_

   ![ScreenShot](https://github.com/HuaMuLanChina/BoidsDevKit/wiki/Images/Demo/Demo2DCollider-ss.png)
   
## _VideoLink_

[bilibili](https://www.bilibili.com/video/av35041909/?p=5)
[youtobe](https://www.youtube.com/watch?v=mIUsoG1EIbc)