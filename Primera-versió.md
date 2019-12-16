En el primer cas, el dibuix es crea a base de línies:

` line(-50,-20,amplada,150);
  line(0,0,amplada, 150);
  line(10,10,amplada,90);
  line(0,0,amplada,90);`

Les línies es creen en el centre del canvas i canvien de color aleatoriament amb el codi:

`function draw() {
  //background(220);
  if (angle < 360){
    angle=angle+incangle;
  }
  else{
    angle=0;
    incangle= random(10,20); 
    stroke(random(0,360),150,150);
    amplada= random(10,600);`

![Mandala inicial](https://github.com/Ananart/Mandala/blob/master/0-a.png)
![](https://github.com/Ananart/Mandala/blob/master/0-b.png)

