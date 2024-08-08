# Project Information

## Progress
```mermaid
graph LR;
   %% Defines formatting for the current phase
   classDef current fill:blue,font-size:1em,stroke-width:0,color:white;
   %% Defines formatting for a phase that is completed
   classDef completed fill:white,font-size:0.85em,stroke-width:0,color:green;
   %% Defines formatting for a phase that have not started
   classDef nstarted fill:white,font-size:0.85em,stroke-width:0,color:grey;
   %% To mark a phase as completed, change the class to `completed` and add `<br>[Completed Date (YYY-MM-DD)]` to the label
   req(<b>Requirements</b><br>ST 2024-05-05<br>ED 2024-07-22):::completed;
   des(<b>Design</b><br>ST 2024-07-23):::current;
   bld(<b>Build</b>):::nstarted;
   tst(<b>Test</b>):::nstarted;
   dpy(<b>Deploy</b>):::nstarted;
   pgs(Post Go-Live Support):::nstarted;
   %% Do not update the next 5 lines. They are used to build out the diagram
   req-->des;
   des-->bld;
   bld-->tst;
   tst-->dpy;
   dpy-->pgs;

```