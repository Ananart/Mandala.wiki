En el tercercas, les formes passen a ser triangles:

` triangle(100,60,amplada,80,80,80);
  triangle(0,0,amplada, 60,60,60);
  triangle(0,0,amplada,200,200,200);
  triangle(80,40,amplada,150,150,150);`

Canviem el codi en la part del setup:

` noStroke();
  fill(0)`
I en el else del fuction draw canviem el stroke pel fill per fer els triangles de colors amb transparència:

`fill(random(0,360),150,150,0.1);
    amplada= random(0,600);`

![segona variant, triangles transparents](https://github.com/Ananart/Mandala/blob/master/2-a.png)
![](https://github.com/Ananart/Mandala/blob/master/2-b.png)
![](https://github.com/Ananart/Mandala/blob/master/2-c.png)