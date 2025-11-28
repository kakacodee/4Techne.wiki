<img width="1182" height="574" alt="image" src="https://github.com/user-attachments/assets/19014939-01ed-4aff-b954-94b55cc0f661" />
<!DOCTYPE html>
<html lang="pt-br">
 Define que o documento é HTML5 e o pt-br indica a linguagem do site.

***

Tudo dentro do <head> não aparece na tela, mas é importante para o navegador.
<meta charset="UTF-8"> -> Define que o site usa caracteres UTF-8 (acentos funcionam corretamente).

<meta name="viewport" content="width=device-width, initial-scale=1.0">
A parte `width=device-width` define a largura da página para se ajustar à largura da tela do dispositivo (que varia dependendo do dispositivo).
A parte `initial-scale=1.0` define o nível de zoom inicial quando a página é carregada pela primeira vez no navegador.

***


<link rel="icon" href="img/logoof.png" type="image/x-icon"> ->  Define o ícone que aparece na aba do navegador.
<link rel="stylesheet" href="style.css"> ->  Importa o arquivo CSS externo para estilizar a página.

***
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    Otimiza o carregamento de fontes do Google (deixa mais rápido).

***
<script src="script.js" defer></script> ->  Importa um arquivo JavaScript externo. O defer faz o script carregar após o HTML, evitando travamentos.

***

<title>4Techne</title> ->  titulo que aparece na aba do navegador.

***
<img width="637" height="189" alt="image" src="https://github.com/user-attachments/assets/e8cfc877-35bc-4289-b211-89f3699f4325" />
Um container (div) chamado topo.
O logotipo, que é clicável e volta para o inicio do site.
Um menu de navegação (nav) com links internos:
“Sobre nós” -> rola até a pagina sobre nós
“Serviços” -> rola até a pagina serviços
"Trabalhos" -> rola até a pagina de trabalhos realizados
"Contatos" -> rola até a pagina contatos 
E Um ícone de usuário

***

<img width="549" height="109" alt="image" src="https://github.com/user-attachments/assets/170ad8b5-069b-40a0-80c4-9bcf444b1edb" />
Um container para o banner principal. 
e o hr é a divisória padrão do site