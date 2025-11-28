<img width="731" height="301" alt="image" src="https://github.com/user-attachments/assets/e1707f3c-4cc7-49ac-bfb5-657121bb66c1" />

let Index = 0;
   Armazena qual imagem está sendo exibida;
    0 significa que começa na primeira imagem.

***

function mudarImagem(direction) {
    direction será +1 (seta direita) ou –1 (seta esquerda).
    Ela controla para qual lado o slider vai. --->
Isso vem do HTML:
onclick="mudarImagem(1)"
onclick="mudarImagem(-1)"

***
const slides = document.querySelector('.trabalhos-slide')-->Pega a div onde TODAS as imagens estão lado a lado.


***

const totalSlides = slides.children.length;

    slides.children = lista de todas as imagens dentro do container.

    length = quantidade total.

    Serve para saber quando chega no fim ou no começo.


***

Index += direction;

    Se direction = 1 → avança 1 slide

    Se direction = –1 → volta 1 slide


***


if (Index < 0) {
    Index = totalSlides - 1;
} else if (Index >= totalSlides) {
    Index = 0;
} 

 Impede que o slider ultrapasse os limites