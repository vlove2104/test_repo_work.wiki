# Project Information

## Progress
```mermaid
graph LR;
   req(Requirements<br>2024-07-22):::completed;
   des(Design):::current;
   bld(Build):::nstarted;
   tst(Test):::nstarted;
   dpy(Deploy):::nstarted;
   pgs(Post Go-Live Support):::nstarted;
   req-->des;
   des-->bld;
   bld-->tst;
   tst-->dpy;
   dpy-->pgs;
   classDef current fill:blue,font-size:1.25em,stroke-width:0;
   classDef completed fill:green,font-size:0.85em,stroke-width:0;
   classDef nstarted fill:grey,font-size:0.85em,stroke-width:0;
```