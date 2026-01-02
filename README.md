# Laser Image Projector

A laser-based image projector capable of drawing simple programmed shapes by precisely steering a laser beam with mirrors.  
The system uses an STM32 microcontroller, servo-driven mirror assemblies, and a mechanically damped drive train to achieve smooth, repeatable motion.
![img1](images/img3.jpg)  
## Features

- **STM32-based control**  
  An STM32 microcontroller generates precise PWM signals to control mirror position and motion.

- **Servo-driven mirror system**  
  Two servos control the mirror angles, allowing the laser to move in 2D space.

- **Geared + capstan drive for precision**  
  Each servo is geared down and then coupled through a capstan drive to:
  - Further reduce output speed  
  - Minimize backlash  
  - Improve positional stability and smoothness
![img2](images/img2.jpg)  
- **3D-printed mechanical structure**  
  Frame, gears, mounts, and capstan components are all designed for 3D printing.

- **Programmable motion paths**  
  The laser can trace arbitrary shapes defined in software, including continuous parametric paths.

## How It Works

1. The STM32 outputs PWM signals to two servos.  
2. Each servo drives a mirror axis through a reduction gear train.  
3. Motion is further damped and slowed using a capstan drive.  
4. The mirrors deflect the laser beam in X and Y.  
5. By coordinating both axes, the laser traces programmed shapes on a projection surface.

## Example Patterns

- Lines and simple geometric shapes  
- Circles and parametric curves  
- A simulated “ball” bouncing inside a bounded square  
- Any custom path definable in firmware

## Printing Notes

- Recommended material: PLA or PETG  
- Print gears with higher infill (40–60%)  
- Capstan components benefit from smooth surface finish  
- Ensure mirror mounts are printed with sufficient wall thickness for rigidity

## Assembly

1. Print all mechanical components.  
2. Install servos and reduction gears.  
3. Assemble the capstan drive system.  
4. Mount mirrors to the output stages.  
5. Assemble the frame and align the mirror axes.  
6. Install the laser module.  
7. Connect the STM32 and verify PWM outputs.
![img3](images/img1.jpg)  
## Usage

- Upload firmware to the STM32.  
- Power the servos and laser module.  
- Select or upload a motion program.  
- The laser will trace the defined path in real time.

## Files
