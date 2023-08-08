### Nutshell
CRAM serves as a comprehensive toolbox intended for the creation, implementation, and deployment of software on self-governing robots. Within this framework, a variety of tools and libraries are available to facilitate the process of robot software development. This includes features like geometric reasoning and swift simulation mechanisms, which contribute to the formulation of cognition-driven control programs. These programs are designed to bestow a high degree of autonomy upon robots.

Furthermore, CRAM offers introspection tools that empower robots to engage in reflective analysis of their past actions. Through this capability, robots can enhance their performance by independently refining their plans. The associated repository contains all the necessary components for development within the "bullet world," alternatively referred to as "rapid fire projection." Within this simulated environment, robots appear to execute actions with remarkable speed, sometimes resembling teleportation. This is attributed to the utilization of the bullet world, a tool that expedites the creation and testing of new robot plans.


### Directory
* **cram_3rdparty** 3rd party Lisp libraries wrapped into ROS packages.
* **cram_bullet_world** Bullet physics engine-based and OpenGl offscreen rendering-based reasoning mechanisms.
* **cram_interfaces* Common libraries and interfaces building on top of CRAM core. 
* **cram_core** Tools and Interfaces for writing Cognition-Enabled Reactive Concurrent Plans.
* **cram_demos** All of the demos that CRAM official has.
* **cram_locations** Costmap and Semantic Map for all the locations.
* **cram_tutorials** Tutorials for: [cram-turtorials](http://cram-system.org/tutorials).

### urdf_environment_manipulation
cram_urdf_environment_manipulation
=================================

CRAM packages related to ...


Navigating towards a location for conveniently opening / closing drawer:

```lisp

(urdf-proj:with-projected-robot
    (let ((?arm :left)
          (?container-desig
            (an object
                (type drawer)
                (urdf-name sink-area-left-middle-drawer-main)
                (part-of kitchen))))
      (exe:perform (an action
                       (type navigating)
                       (location
                        (a location
                           (reachable-for pr2)
                           (arm ?arm)
                           (object ?container-desig)))))))

```

Opening or closing a drawer:

```lisp

(urdf-proj:with-projected-robot
  (perform (an action
               (type opening)
               (arm right)
               (object (an object
                           (type drawer)
                           (urdf-name sink-area-left-upper-drawer-main)
                           (part-of kitchen)))
               (distance 0.3))))

```

Opening or closing a fridge:

```lisp

(urdf-proj:with-simulated-robot
  (exe:perform
   (an action
       (type opening)
       (arm right)
       (distance 0.6)
       (object
        (an object
            (type fridge)
            (urdf-name iai-fridge-door)
            (part-of kitchen))))))

```

Navigating and opening / closing the fridge (this requires fetch and place plans library):

```lisp

(urdf-proj:with-simulated-robot
  (exe:perform
   (an action
       (type accessing)
       (arm right)
       (distance 0.4)
       (location
        (a location
           (in
            (an object
                (type container-revolute)
                (urdf-name iai-fridge-door)
                (part-of kitchen))))))))

```

When using this package some assumptions are put on the URDF of the environment, which is to be manipulated:

- There are 3 types of joints: :FIXED, :PRISMATIC, :REVOLUTE
  - so when we find a joint that's not :FIXED we know it's the joint we are interested in to manipulate
- Connecting joints (those which are revolute or prismatic and connect a container with the rest of the environment)
  - Have proper limits set
  - Are above their container-link in the URDF hierarchy
    - That's why for opening the fridge one has to open the fridge-door instead of the fridge itself
- Handles
  - Handle-links have the string "handle" in their name
    - Otherwise error in find-handle-under-link
  - Prismatic containers have a horizontal handle
  - Revolute containers have a vertical handle
  - Exceptions in the iai-kitchen:
    - "oven_area_area_left_drawer_main"
    - "oven_area_area_right_drawer_main"
    - both are prismatic but have vertical handles
- Rotation axis for revolute joints is Z (in world)
- Every container-link has a rigid-body with a pose
- A container's URDF joints don't branch. (Only the first "to-joint" of an link is followed when going down the hierarchy to find a handle or joint-type)

### actions
## Holding

Holding behaves like picking-up, but does no lift motion after the object was grasped. Actually, inside of CRAM, after the action of type holding was resolved the pick-up method in cram-mobile-pick-place-plans is called with the key :hold being T.

Holding needs the object it should hold, which arm it should use and how it should orientate its gripper to hold the object specified with the keywords :left-hold or :right-hold. The poses of these grasps have to be definied in the CRAM package cram-object-knowledge for each object type. The holding action is called like this:


```

(exe:perform (desig:an action
                               (type holding)
                               (object ?object-to-slice)
                               (arm ?arm-to-hold) 
                               (grasp ?grasp-to-hold)))


```


More examples of this action can be found in the demo.lisp of cram_pr2_cut_pour_demo.

## Slicing

Slicing is implemented as a chain of approaching motions, which are calculated during execution in cram-manipulation-interfaces::get-action-trajectory methods. 

Slicing needs the object to slice since its bounding box is used to calculate how often it should be sliced. Moreover, it needs the arm which holds the object during the slicing process. The start slice-position is currently specified with the keywords :right-top or :left-top. right-top indicates the object should be sliced from the top right to the left (vice-versa for left-top).

This action needs for every object it should slice concrete poses in its object frame which specify where each slicing process starts and ends. These slicing poses will then be used with an offset n times to slice the object in n pieces. 

The object designator `?object-to-slice` needs to hold the objects type, name and pose for the successful calculation of the slicing trajectory. Furthermore, the slicing actions allows to pass a collision-mode too (:avoid-all, :allow-all, :allow-hand). The holding action is called like this:


```

(exe:perform (desig:an action
                               (type slicing)
                               (object ?object-to-slice)
                               (arm ?arm-slicing-with) 
                               (grasp ?slice-position)))

```

More examples of this action can be found in the demo.lisp of cram_pr2_cut_pour_demo.

## Pouring

Pouring is implemented as a chain of approach and tilting events, which in the end make it possible to move arms in sequence. The tilting rotates the object from which should be poured from always around 100 degrees.

Pouring needs the object to pour into, the arms which should be used for this action and from which side the object should be filled from, which is passed with the paramter `grasp` (`:left-side`, `:right-side`, `:front`, `:back`). The object designator `?object-to-pour-into` needs to hold the objects type, name and pose for the successful calculation of the pouring trajectory. 

First, the robot approaches the object `?object-to-pour-into` with the object it holds in its arm(s). From this pose the tilting motion is initiated. Since this pose depends on the object `?object-to-pour-into`'s size and from which side it should be filled from, one has to specify these approach poses. The translation in this approach pose is used as an offset from the object and is therefore applied in robot frame on the objects position. The orientation of the approach poses is used to define the orientation of the gripper in the robot frame.

The parameter in `grasp` depends on the robot position. Therefore, the grasp `:front` matches with the x-coordinate of the robot and results in pouring from the direction the robot base is facing to (`:left-side` matches with the y-coordinate of the robot, `:back` with the -x-coordinate, `right-side` with the -y-coordinate). Due to that, the objects orientation does not matter for pouring. To summarize, for pouring from the left one should like in the example pass `:left-side`; for pouring from the right, `:right-side`; for pouring from the back, `:back`; and for pouring from the front, `:front`. Furthermore, the pouring actions allows to pass a collision-mode too (:avoid-all, :allow-all, :allow-hand).

```

(desig:an action
                        (type pouring)
                        (object ?object-to-pour-into)
                        (arms (left))
                        (grasp left-side))

```

More examples of this action can be found in the demo.lisp of cram_pr2_cut_pour_demo and cram_pr2_popcorn_demo.

