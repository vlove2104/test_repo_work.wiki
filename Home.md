# Project Information

## Progress
```mermaid
graph LR;
   classDef current fill:blue,font-size:1.25em,stroke-width:0,color:white;
   classDef completed fill:white,font-size:0.85em,stroke-width:0,color:green;
   classDef nstarted fill:white,font-size:0.85em,stroke-width:0,color:grey;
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

```