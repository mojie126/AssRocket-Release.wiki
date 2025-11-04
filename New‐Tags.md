# List of new override tags

##  Font scale 
`\fsc<scale>`

Similar to aggregate \fscx<scale>\fscy<scale>. Animatable by \t.

*Example*

`\fsc200` — make the text double size.

##  Leading 
`\fsvp<leading>`

Changes text leading. Animatable by \t.

*Example*

`{\r\fsvp0}\fsvp0{\r\fsvp10}\fsvp10{\r\fsvp-10}\fsvp-10`

![fsvp example](https://mirrors.vmoe.info/vsfiltermod/doc/img/1.jpg)

`{\r\fsvp10}\fsvp10{\r\frz10}\frz10{\r\fsvp0}\fsvp0{\r\fsvp-10}\fsvp-10`

![fsvp example 2](https://mirrors.vmoe.info/vsfiltermod/doc/img/2.jpg)

##  Baseline obliquity 
 \frs<angle>

Character's baseline obliquity. Rotation anchor depends from style definition and \an tag. Animatable by \t.

*Example*

`{\frs90\frz-90}\frs90\frz-90`

![](https://mirrors.vmoe.info/vsfiltermod/doc/img/3.jpg)

`{\frs45\frz-45\fsp5}\frs45\frz-45\fsp5`

![](https://mirrors.vmoe.info/vsfiltermod/doc/img/4.jpg)

##  Z coordinate 
`\z<arg>`

Sets z coordinate. It may be signified as a distance from screen to text. It's noticeable in case of using \frx and \fry tags. Animatable by \t.

*Example*

`{\z100\t(\z0\frx360)}a`

`{\z100\t(\z0\fry360)}a`

##  Distortion 
`\distort(u1,v1,u2,v2,u3,v3)`

Distorts text by moving corner pins to specifed relative coordinates. Animatable by \t.

![](https://mirrors.vmoe.info/vsfiltermod/doc/img/5.jpg)

*Example*

```
{\distort(1,0,1.2,1,-0.2,1)}\distort(1,0,1.2,1,-0.2,1)
{\distort(1,-0.3,1,1.3,0,1)}\distort(1,-0.3,1,1.3,0,1)
{\distort(1,0,1.1,1,0.1,1)}\distort(1,0,1.1,1,0.1,1)
```

![](https://mirrors.vmoe.info/vsfiltermod/doc/img/ce9b31019906.png)



##  Boundaries deforming 
`\rnd<arg>`

`\rndx<arg>`

`\rndy<arg>`

`\rndz<arg>`

Moves border points on random number of pixels from (-arg,arg) interval in selected direction. Animatable by \t.

*Example*

```
{\r\rnd1}\rnd1{\r\rndx1}\rndx1{\r\rndy1}\rndy1{\r\rndz1}\rndz1
{\r\rnd3}\rnd3{\r\rndx3}\rndx3{\r\rndy3}\rndy3{\r\rndz3}\rndz3
{\r\rnd5}\rnd5{\r\rndx5}\rndx5{\r\rndy5}\rndy5{\r\rndz5}\rndz5
{\r\rnd10}\rnd10{\r\rndx10}\rndx10{\r\rndy10}\rndy10{\r\rndz10}\rndz10
{\r\rnd15}\rnd15{\r\rndx15}\rndx15{\r\rndy15}\rndy15{\r\rndz15}\rndz15
```

![](https://mirrors.vmoe.info/vsfiltermod/doc/img/9.jpg)

##  Gradients 
`\$vc(left-top-color,right-top-color,left-bottom-color,right-bottom-color)`

`\$va(left-top-transparency,right-top-transparency,left-bottom-transparency,right-bottom-transparency)`

Creates gradients by using anchor colors or opacity levels. May be slow. Animatable by \t.

![](https://mirrors.vmoe.info/vsfiltermod/doc/img/6e0b6374e7f9.png)

*Example*

```
{\1vc(&H00FFFF&,&HFFFF00&,&HFF00FF&,&H000000&)}\1vc(&H00FFFF&,&HFFFF00&,&HFF00FF&,&H000000&)
{\1vc(&H00FFFF&,&H000000&,&H00FFFF&,&H000000&)}\1vc(&H00FFFF&,&H000000&,&H00FFFF&,&H000000&)
{\1vc(&HFFFFFF&,&HFFFFFF&,&H000000&,&H000000&)}\1vc(&HFFFFFF&,&HFFFFFF&,&H000000&,&H000000&)
{\1vc(&H0000FF&,&H000000&,&H000000&,&H0000FF&)}\1vc(&H0000FF&,&H000000&,&H000000&,&H0000FF&)
{\3va(&HFF&,&HFF&,&H00&,&H00&)}\3va(&HFF&,&HFF&,&H00&,&H00&)
{\3va(&HFF&,&H00&,&HFF&,&H00&)}\3va(&HFF&,&H00&,&HFF&,&H00&)
```

![](https://mirrors.vmoe.info/vsfiltermod/doc/img/fff25b6247fd.png)

##  Images instead of color fills 
`\$img(path_to_png_file[,xoffset,yoffset])`

Replaces color fill with repeated image pattern. Parameters are slashed (/) path to image and optional fill's base offset. Path may be relative to current subtitle file location. First VSFilterMod loads attached images and if fails trys to find them localy. VSFilterMod supports only 24 or 32 bit truecolor pngs with or without transparency channel. Offset is animatable by \t. Note that \be and \blur tag will not blur image but only mask which is used to place fill.

*Example*
 
![](https://mirrors.vmoe.info/vsfiltermod/doc/img/13.jpg)
 
![](https://mirrors.vmoe.info/vsfiltermod/doc/img/12.png)
and`{\3vc(&HFF00FF&,&HFFFF00&,&H00FFFF&,&HFFFFFF&)\1img(Z:/subs/as.png,0,0)\pos(300,250)\bord10\p1}m -150 0 b -150 -80 -80 -150 0 -150 80 -150 150 -80 150 -1 150 80 80 150 4 150 -80 150 -150 80 -150 0{\p0}`

##  Polar move 
`\mover(x1,y1,x2,y2,angle1,angle2,radius1,radius2[,t1,t2])`

It works like \move but now it's possible to use rounded, oval or spiral trajectories.

*Example*

`\mover(10,10,60,60,0,0,0,0)` — it's equivalent to \move(10,10,60,60).
   
`\mover(0,0,0,0,-90,0,150,150)` — moves relatively to upper left screen corner along an arc of a circle (-90,0) with radius 150 points.

##  Spline-move 
`\moves3(x1,x2,x2,y2,x3,y3[,t1,t2])`

`\moves4(x1,x2,x2,y2,x3,y3,x4,y4[,t1,t2])`
 
It moves subtitle by spline curve trajectory. Functions with three or four base points are available, they produce cubic or bicubic Bezier curve trajectory.

##  Shaking  
`\jitter(left,right,up,down,period[,seed])`

It performs subtitle position shaking. First four parameters adjust maximum offset in every direction, fifth parameter sets shaking period in milliseconds, sixth parameter sets the initial seed for random number generator so the form shaking will not change upon calls. Animatable by \t.

##  Moveable vector clip 
`\movevc(x1,y1)`
 
`\movevc(x1,y1,x2,y2[,t1,t2])`

It moves vector clips (\clip, \iclip) independently to subtitles (unaffected by \move or \pos). Parameters are same to \move. Pixel precision.

*Example*

`{\pos(80,140)\movevc(0,-60,0,60)\clip(m 46 84 l 120 141 146 206 188 144 268 102 155 130)}Nya`

![](https://mirrors.vmoe.info/vsfiltermod/doc/img/14.gif)

## Lua Extension

`\lua(somemethod, args)`

`\somemethod(args)`

Used to custom tag and call _somemethod_ function defined in a Lua file. See [Lua-Extension page](Lua-Extension).

# New tags in Vmoe mod

## Orthogonal projection

`\ortho0` - default perspective projection

`\ortho1` - orthogonal projection

*Example*

`{\ortho1\frx45\fry45\t(\fry405\fry360)}ortho1`

`{\ortho0\frx45\fry45\t(\fry405\fry360)}ortho0`

![ortho_sample](https://user-images.githubusercontent.com/6381290/179325347-0c06f903-36d2-44e4-a4d1-d2f3f26b1d97.gif)

## Directional blur

`\xblur<arg>`

`\yblur<arg>`

Similar to \blur but only blurs in x or y direction. Animatable by \t.

*Example*

```
{\yblur20\bord0}\yblur20\bord0{\r\xblur20\bord0} \xblur20\bord0{\r\blur20\bord0} \blur20\bord0
{\yblur5\bord0}\yblur5\bord0{\r\xblur5\bord0} \xblur5\bord0{\r\blur5\bord0} \blur5\bord0
{\yblur2\bord0}\yblur2\bord0{\r\xblur2\bord0} \xblur2\bord0{\r\blur2\bord0} \blur2\bord0
```

![blur_sample](https://user-images.githubusercontent.com/6381290/179325320-a787db20-b13a-4137-8e53-96f71f83bf26.png)

## Indents

`\fshp<indents>`

Change text indents. Behaviour like \fsvp, but spacing horizontally. Animatable by \t.

## Blending mode

Available mode: normal, **over**lay, **add**, **sub**stract, **mult**iply, **scr**een, **diff**erence

`\blend<[0-6]>` - [0-6]: index in available mode

`\blend(<bold_part_of_available_mode>)`

Decide how to composit RGB colours instead of just alpha blending. Can be applied on textures defined by \img tags.

Note: Blending colours from video is currently not supported. You should only see blending with video in Aegisub through CSRI.

*Example*

Blend_modes_1.png ([source](https://en.wikipedia.org/wiki/Blend_modes#/media/File:Blend_modes_1.-top-layer.jpg))

![Blend_modes_1](https://user-images.githubusercontent.com/6381290/179326783-80cb4043-9804-4192-bea7-4324e3e439e6.png)

Blend_modes_2.png ([source](https://en.wikipedia.org/wiki/Blend_modes#/media/File:Blend_modes_2.-bottom-layer.jpg))

![Blend_modes_2](https://user-images.githubusercontent.com/6381290/179326789-38ed2b8a-c24d-4398-b568-99fe766b2646.png)

```
{\fad(1000,1000)\p1\bord0\shad0\1img(Blend_modes_1.png)\fshp-0\fsvp120}m 0 0 l 0 461 l 463 461 l 463 0
{\fad(1000,1000)\p1\bord0\shad0\1img(Blend_modes_1.png)\fshp-480\fsvp120}m 0 0 l 0 461 l 463 461 l 463 0
{\fad(1000,1000)\p1\bord0\shad0\1img(Blend_modes_1.png)\fshp-960\fsvp120}m 0 0 l 0 461 l 463 461 l 463 0
{\fad(1000,1000)\p1\bord0\shad0\1img(Blend_modes_1.png)\fshp-0\fsvp720}m 0 0 l 0 461 l 463 461 l 463 0
{\fad(1000,1000)\p1\bord0\shad0\1img(Blend_modes_1.png)\fshp-480\fsvp720}m 0 0 l 0 461 l 463 461 l 463 0
{\fad(1000,1000)\p1\bord0\shad0\1img(Blend_modes_1.png)\fshp-960\fsvp720}m 0 0 l 0 461 l 463 461 l 463 0
{\blend1\p1\bord0\shad0\1img(Blend_modes_2.png)\fshp-0\fsvp120}m 0 0 l 0 461 l 463 461 l 463 0
{\blend2\p1\bord0\shad0\1img(Blend_modes_2.png)\fshp-480\fsvp120}m 0 0 l 0 461 l 463 461 l 463 0
{\blend3\p1\bord0\shad0\1img(Blend_modes_2.png)\fshp-960\fsvp120}m 0 0 l 0 461 l 463 461 l 463 0
{\blend(mult)\p1\bord0\shad0\1img(Blend_modes_2.png)\fshp-0\fsvp720}m 0 0 l 0 461 l 463 461 l 463 0
{\blend(scr)\p1\bord0\shad0\1img(Blend_modes_2.png)\fshp-480\fsvp720}m 0 0 l 0 461 l 463 461 l 463 0
{\blend6\p1\bord0\shad0\1img(Blend_modes_2.png)\fshp-960\fsvp720}m 0 0 l 0 461 l 463 461 l 463 0
{\fshp-0\fsvp0}overlay\N1
{\fshp-480\fsvp0}add\N2
{\fshp-960\fsvp0}substract\N3
{\fshp-0\fsvp600}multiply\N4
{\fshp-480\fsvp600}screen\N5
{\fshp-960\fsvp600}difference\N6
```
![img000064](https://user-images.githubusercontent.com/6381290/179327134-14e7f0f2-5a15-4e0b-bec3-ade3405d923e.png)
