# Nodes:
## 1. Effex Nodes:
These set of nodes are used to modify matrices. It mimics effector system of cinema 4D.
### 1.1 Formula Effex:

This node modifies matrices based on given formula. There are certain predefined functions, operators and variables are available to make variety of formulas.

```
Inputs:
    - Formula - A text field for typing formula.
    - Matrices - The matrices to offset.
    - Falloff - A falloff to use as a factor.
    - Translation - The offset translation vector.
    - Rotation - The offset rotation euler.
    - Scale - The offset scale vector.
Outputs:
    - Matrices - The new matrices after formula is applied.
    - Values - List of floats produced by formula.
Advanced Node Settings:
    - Mix Type - Falloff mix type
    - Include Position variables - includes px,py,pz variables.
    - Include Rotation variables - includes rx,ry,rz variables.
    - Include Scale variables - includes sx,sy,sz variables.
    - Include Falloff variable - includes falloff variable.
```
```
Supported functions:
    - abs(x),sqrt(x),cbrt(x),round(x),floor(x),ceil(x),trunc(x),
      clamp(x),exp(x),log(x),radians(x),degrees(x),sin(x),cos(x),tan(x),
      sinh(x),cosh(x),tanh(x),asin(x),acos(x),atan(x),atan2(x,y),mod(x,y),pow(x,y),
      rem(x,y),max(x,y),min(x,y),copysign(x,y),dist(x,y),rnd(x)
Supported operators:
    - '+' (add),'-' (sub),'*' (mul),'**' (pow),'/' (div),'%' (mod)
Supported constants and variables:
    - pi,tau,e
    - id,count,frame,px,py,pz,rx,ry,rz,sx,sy,sz,falloff
```
- Example
![formula effex](https://i.ibb.co/x5rhVHP/formula-effex-preview-01.gif)


### 1.2 Inheritance Effex:

This node mixes matrices with given translation, rotation and scale based on falloff.

```
Inputs:
    - Matrices - The matrices to mix.
    - Falloff - A falloff to use as a factor.
    - Translation - The offset translation vector.
    - Rotation - The offset rotation euler.
    - Scale - The offset scale vector.
Outputs:
    - Matrices - The new matrices after inheritance effect is applied.
    - Values - List of floats produced by inheritance effex.
Advanced Node Settings:
    - Matrices & Components (default)
    - Matrices & Matrices
    - Vectors & Vectors
```
- Example
![inheritance effex](https://i.ibb.co/hgLMyxv/inheritance-effex-preview-01.gif)


### 1.3 Step Effex:

This node create step effect or linear gradient to matrices with given translation, rotation and scale.

```
Inputs:
    - Matrices - The matrices to offset.
    - Falloff - A falloff to use as a factor.
    - Translation - The offset translation vector.
    - Rotation - The offset rotation euler.
    - Scale - The offset scale vector.
Outputs:
    - Matrices - The new matrices after step effect is applied.
    - Values - List of floats produced by step effex.
Advanced Node Settings:
    - Mix Type (Add|Multiply|Max|Min) - falloff mix type
```
- Example
![step effex](https://i.ibb.co/6HPsMLL/step-effex-preview-01.gif)



### 1.3 Time Effex:

This node create continuous translation, rotation or scale to given matrices.

```
Inputs:
    - Matrices - The matrices to offset.
    - Time - Animation time.
    - Infinite - If enabled the effect continues even after given duration.
    - Duration - Animation duration.
    - Speed - speed multiplier
    - Falloff - A falloff to use as a factor.
    - Translation - The offset translation vector.
    - Rotation - The offset rotation euler.
    - Scale - The offset scale vector.
Outputs:
    - Matrices - The new matrices after time effect is applied.
    - Values - List of floats produced by time effex.
Advanced Node Settings:
    - Mix Type (Add|Multiply|Max|Min) - falloff mix type
```
- Example
![time effex](https://i.ibb.co/2NPXCBp/time-effex-preview-01.gif)
