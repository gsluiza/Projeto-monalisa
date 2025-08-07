# Projeto-monalisa
Este projeto é uma recriação artística da pintura **Monalisa**, de Leonardo da Vinci, utilizando a biblioteca [p5.js](https://p5js.org/), voltada para arte generativa e visualizações interativas em JavaScript.

## 🛠 Como foi feito

A imagem foi recriada com formas geométricas simples, como **retângulos, círculos e linhas**, ou, em algumas versões, através da leitura de pixels de uma imagem base.
function setup() {
  createCanvas(400, 400);
}

function draw() {
  background('rgb(0,210,255)');
  fill('red');
  circle(200, 200, 200);
  fill('white');
  circle(160, 170, 50);
  circle(240, 170, 50);
  fill('black');
  circle(160, 170, 10);
  circle(240, 170, 10);
  fill('orange');
  triangle(200, 190, 220, 220, 180, 220);
  line(150, 250, 240, 230);
  
  if(mouseIsPressed){
    console.log(mouseX, mouseY);

    https://editor.p5js.org/luiza.gabrielli.souza/sketches/cLM-dqQtM
  }
  
}
