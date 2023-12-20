See https://adventofcode.com/2023/day/20

```mermaid
flowchart LR
%%{init: {'theme': 'base', 'themeVariables': {'secondaryColor': '#fff'}}}%%
broadcaster:::broadcast --> a
broadcaster:::broadcast --> b
broadcaster:::broadcast --> c
a:::flipflop --> b
b:::flipflop --> c
c:::flipflop --> inv
inv:::conjunction --> a

classDef conjunction fill:#aaa,color:#fff,stroke-width:0px
classDef flipflop fill:#6FB242,color:#fff,stroke-width:0px
classDef broadcast fill:#C24242,color:#fff,stroke-width:0px
```

```mermaid
flowchart LR
%%{init: {'theme': 'base', 'themeVariables': {'secondaryColor': '#fff'}}}%%
broadcaster:::broadcast --> a
a:::flipflop --> inv
a:::flipflop --> con
inv:::conjunction --> b
b:::flipflop --> con
con:::conjunction --> output

classDef conjunction fill:#aaa,color:#fff,stroke-width:0px
classDef flipflop fill:#6FB242,color:#fff,stroke-width:0px
classDef broadcast fill:#C24242,color:#fff,stroke-width:0px
```

```mermaid
flowchart LR
%%{init: {'theme': 'base', 'themeVariables': {'secondaryColor': '#fff'}}}%%
broadcaster:::broadcast --> hz
broadcaster:::broadcast --> hr
broadcaster:::broadcast --> nk
broadcaster:::broadcast --> nv

ls:::conjunction --> fg
ls:::conjunction --> ck
ls:::conjunction --> fv
ls:::conjunction --> sk
ls:::conjunction --> fl
ls:::conjunction --> hz
px:::flipflop --> ls
px:::flipflop --> dv
jk:::flipflop --> xt
jk:::flipflop --> tx
hd:::flipflop --> fs
hd:::flipflop --> vn
pk:::flipflop --> ql
bj:::flipflop --> tx
bj:::flipflop --> pr
vg:::flipflop --> xl
vg:::flipflop --> sf
cj:::flipflop --> bj
sk:::flipflop --> bz
fl:::flipflop --> fx
th:::flipflop --> fl
th:::flipflop --> ls
pr:::flipflop --> gm
xv:::flipflop --> sf
xv:::flipflop --> hp
mh:::flipflop --> jb
jh:::flipflop --> kx
jh:::flipflop --> tx
jz:::flipflop --> pm
jz:::flipflop --> fs
hr:::flipflop --> tx
hr:::flipflop --> gk
kx:::flipflop --> cj
ql:::flipflop --> jx
gm:::flipflop --> tx
gm:::flipflop --> jt
hz:::flipflop --> ls
hz:::flipflop --> fv
dt:::flipflop --> fs
gg:::flipflop --> sf
gg:::flipflop --> vg
xl:::flipflop --> fh

pq:::conjunction --> vr
jx:::flipflop --> mv
kr:::flipflop --> gg
bn:::flipflop --> px
bn:::flipflop --> ls
fs:::conjunction --> pm
fs:::conjunction --> rg
fs:::conjunction --> pq
fs:::conjunction --> pj
fs:::conjunction --> nk
fs:::conjunction --> mh
fs:::conjunction --> jb
vn:::flipflop --> rt
vn:::flipflop --> fs
jt:::flipflop --> tx
jt:::flipflop --> zb

fx:::flipflop --> sk
fx:::flipflop --> ls
rt:::flipflop --> fs
rt:::flipflop --> kz
gk:::flipflop --> tx
gk:::flipflop --> jh
mv:::flipflop --> sf
mv:::flipflop --> kr
bz:::flipflop --> bn
bz:::flipflop --> ls
dv:::flipflop --> ls
rg:::flipflop --> jz
pj:::flipflop --> mh
kz:::flipflop --> dt
kz:::flipflop --> fs
ck:::flipflop --> hg
fg:::conjunction --> vr
sf:::conjunction --> pk
sf:::conjunction --> jx
sf:::conjunction --> nv
sf:::conjunction --> kr
sf:::conjunction --> xl
sf:::conjunction --> ql
sf:::conjunction --> dk
jb:::flipflop --> rg
nk:::flipflop --> fs
nk:::flipflop --> pj
dk:::conjunction --> vr
hp:::flipflop --> sf
tx:::conjunction --> hr
tx:::conjunction --> fm
tx:::conjunction --> kx
tx:::conjunction --> cj
tx:::conjunction --> pr


nv:::flipflop --> pk
nv:::flipflop --> sf
fh:::flipflop --> xv
fh:::flipflop --> sf
xt:::flipflop --> tx
hg:::flipflop --> ls
hg:::flipflop --> th
zb:::flipflop --> tx
zb:::flipflop --> jk
fm:::conjunction --> vr
pm:::flipflop --> hd
fv:::flipflop --> ck
vr:::conjunction --> rx

classDef conjunction fill:#aaa,color:#fff,stroke-width:0px
classDef flipflop fill:#6FB242,color:#fff,stroke-width:0px
classDef broadcast fill:#C24242,color:#fff,stroke-width:0px
```