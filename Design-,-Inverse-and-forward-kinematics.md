# DESIGN AND KINEMATICS INFORMAITON

## Design of The Robot:

  The robot considered for inverse kinematics manipulation in this project is a five degree of freedom (5DOF) robotic manipulator. There are five joints and a grip as the end effector for picking the object. The mechanical drawing of the robot is shown in figure (4.1).

![image](https://cloud.githubusercontent.com/assets/19586511/25285004/9e0f373a-266d-11e7-8582-8d4471857bb3.png)

Figure 4.1: Structural design of the manipulator
 Kinematics of The Robot:

  “Kinematics is the science of motion that treats the subject without regard to the forces that cause it. Within the science of kinematics, one studies the position, the velocity, the acceleration, and all higher order derivatives of the position variables (with respect to time or any other variable(s)). Hence, the study of the kinematics of manipulators refers to all the geometrical and time-based properties of the motion.” [1]
  In robotics, there are two types of kinematics: Forward Kinematics and Inverses Kinematics. 

## Forward Kinematics:
  Forward Kinematics is the static geometrical problem of computing the position and orientation of the end-effector of the manipulator [1]. Generally, in forward kinematics, a set of joint angles is given and the position of the wrist is to be evaluated.

## Inverse Kinematics:

  Inverse Kinematics is the opposite process of Forward Kinematics where the joint angles are to be calculated given the position of the wrist. Unlike F.K. there is no step by step general solution of I.K. The solution of I.K. depends on the geometric design of the manipulator, number of joint angles, link length etc.



## Finding the Forward Kinematics of the Manipulator:

The simplified vector architecture of the robotic arm is shown in the fig 2


![image](https://cloud.githubusercontent.com/assets/19586511/25285101/fb7c25cc-266d-11e7-8e8d-1bdb1fc46350.png)


Figure 4.2: Joints and links of the manipulator with vector frame

  Any robot can be described kinematically by giving the values of four quantities for each link. Two describe the link itself, and two describe the link's connection to a neighboring link. In the usual case of a revolute joint, theta(the angle) is called the joint variable, and the other three quantities would be fixed link parameters. For prismatic joints, the length of the link is the joint variable, and the other three quantities are fixed link parameters. The definition of mechanisms by means of these quantities is a convention usually called the Denavit—Hartenberg notation[2].
  The link parameters of the robot arm is tabulated in table 4.1 in DH notation

![image](https://cloud.githubusercontent.com/assets/19586511/25285495/45419358-266f-11e7-89bd-13edff4d0aa3.png)

Here,

![image](https://cloud.githubusercontent.com/assets/19586511/25285543/6c2a604e-266f-11e7-82bd-dc64abf179bd.png)

![image](https://cloud.githubusercontent.com/assets/19586511/25285708/0e123b20-2670-11e7-9586-60ebfa7ef34f.png)

![image](https://cloud.githubusercontent.com/assets/19586511/25285809/629b01e0-2670-11e7-968a-8d5747111440.png)

From this equation, the forward kinematics of the manipulator can be obtained 

## Finding the Inverse Kinematics of the Manipulator: 
 
  The geometric approach has been followed in order to find the inverse kinematics of this robotic manipulator. Fig (4.3) shows the manipulator where the tool point is at the position P(X, Y, Z). The joint angles are θ_1, θ_2, θ_3, θ_4. For the Simplicity of the calculation, θ_5 is not considered because for the scope of this project the wrist rotation is not important. The axis, position, angles etc. are shown in color notation for the shake of comprehensibility.

![image](https://cloud.githubusercontent.com/assets/19586511/25285899/bee310a0-2670-11e7-9186-94c3a835f7a5.png)


Figure 4.3: Inverse kinematics calculation

The angle of the first joint can be found easily by,

![image](https://cloud.githubusercontent.com/assets/19586511/25285948/e3808d52-2670-11e7-9179-f0122e0ad1d4.png)

Now, if the portion of the manipulator from joint 2 to joint 3 is considered, it can be considered as a planner manipulator with 2 degrees of freedom. The manipulator is programmed so that the link 3 at the joint 4 always hangs from the joint 4 so that it is always parallel to link 0.Now if the new origin is the end of link 0, i.e. Joint 2,position at the end of link 2,i.e at joint 4, with respect to new origin, 

![image](https://cloud.githubusercontent.com/assets/19586511/25285975/fb1a14f6-2670-11e7-9483-09f5388eb637.png)


Where, a4, d4 and d1 are the length of the end effector, length of the link 3 and the length of the link 0 respectively.
Now,


![image](https://cloud.githubusercontent.com/assets/19586511/25286005/194367ac-2671-11e7-8324-d4c2c677303b.png)


Where,

![image](https://cloud.githubusercontent.com/assets/19586511/25286037/2b52c2d0-2671-11e7-8a1a-315c8252c73b.png)




![image](https://cloud.githubusercontent.com/assets/19586511/25286061/46b4c816-2671-11e7-8b1e-ef16dbc26ca8.png)


