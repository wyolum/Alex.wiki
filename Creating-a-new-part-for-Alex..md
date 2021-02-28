## Overview
* Create simple stl for wireframe (using FreeCad or OpenScad, etc)
* Create or download detailed stl for OpenScad rendering
* Start Alex and select Part->Add new parts, fill out form, validate, commit, close
* Part->Part lookup, "select" new part!

## Details
* Create simple stl for wireframe (using FreeCad or OpenScad, etc)
If the part cannot be represented by and existing wireframe (Cube, Prism, Gusset), you will need to create one.  Make the wireframe as
simple as possible (less than 50 vertices) to speed rendering.  Here are the reuquirements
  * Scaled to fit into the unit cube.  This allows the same wireframe to be used for multple models.
  * Less than 50 vertices
  * Bottom flush with X-Y plane
  * centered about the Z-Axis
    1. OpenScad example: `translate([-.5, -.5, 0]) cube(1);`
    1. OpenScand example: `dim1 = 60;
dim2 = 60;
len = 4;
hole_d = 5.2;

translate([-.5, -.5, 0])scale([1/dim1, 1/dim2, 1/len])
difference(){
  cube([dim1, dim2, len]);
  translate([0, 20, -1])rotate([0, 0, 45])cube([dim1, dim2, 2 * len]);
  if(true){
    translate([10, 10, -1])cylinder(d=hole_d, h=100);
    translate([30, 10, -1])cylinder(d=hole_d, h=100);
    translate([50, 10, -1])cylinder(d=hole_d, h=100);
    translate([50, 30, -1])cylinder(d=hole_d, h=100);
    translate([50, 50, -1])cylinder(d=hole_d, h=100);
  }
}
`
* Create or download detailed stl for OpenScad rendering
* Start Alex and select Part->Add new parts, fill out form, validate, commit, close
* Part->Part lookup, "select" new part!
