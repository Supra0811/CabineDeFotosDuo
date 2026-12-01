# Cabine de Fotos Duo

Aplicacao web para captura fotografica sincrona em tempo real entre dois utilizadores atraves de salas privadas, com geracao automatica de tiras fotograficas no formato 2x6" personalizaveis.

**Demonstracao:** [cabinedefotos-364fb.web.app](https://cabinedefotos-364fb.web.app/)
<img width="1024" height="572" alt="image" src="https://github.com/user-attachments/assets/e4cc662a-0148-4602-ae3a-45a06f4a08de" />


---

## Visao Geral

O **Cabine de Fotos Duo** resolve o desafio da captura fotografica remota conjunta, permitindo que um anfitriao (*Host*) crie uma sessao e partilhe um codigo alfanumerico de 6 caracteres com um convidado. A aplicacao sincroniza os disparos das camaras e compila as capturas numa tira fotografica pronta a descarregar.

## Funcionalidades Principais

* **Gestao de Salas:** Criacao de sessoes privadas (Host) e acesso imediato via codigo unico de 6 digitos (Convidado).
* **Captura Sincrona:** Coordenacao do temporizador e disparo remoto entre os participantes ligados a mesma sala.
* **Composicao Visual (2x6"):** Pre-visualizacao em tempo real e montagem automatica das fotografias no formato classico de cabine.
* **Personalizacao de Molduras:** Selecao de temas, padroes graficos e aplicacao automatica da data na tira final.
* **Exportacao Local:** Geracao e transferencia direta da imagem final no navegador sem necessidade de processamento externo.

## Arquitetura e Tecnologias

* **Front-end:** HTML5, CSS3, JavaScript (ES6+)
* **Processamento Grafico:** HTML5 Canvas API para manipulacao de imagem, composicao de grelha e renderizacao da tira final
* **Comunicacao e Media:** WebRTC / MediaDevices API para acesso e transmissao de fluxo de video
* **Infraestrutura e Alojamento:** Firebase Hosting e sincronizacao de estado em tempo real

## Estrutura do Projeto

* `index.html` - Estrutura principal da aplicacao e interface de sala
* `404.html` - Pagina de redirecionamento para rotas invalidas
* `firebase.json` - Configuracoes de deploy e regras do Firebase Hosting
* `logo.png` - Identidade visual da aplicacao
* `preview.jpg` - Imagem de demonstracao para documentacao

## Execucao Local

1. Clonar o repositorio: `git clone https://github.com/Supra0811/cabinedefotos.git`
2. Aceder ao diretorio do projeto: `cd cabinedefotos`
3. Iniciar um servidor HTTP local (necessario para permissoes da camara): `npx serve .`

## Autor

**Joao Pedro Fonseca Faria**
* GitHub: [@Supra0811](https://github.com/Supra0811)
* Contacto: joao.pedro.fonseca.faria@gmail.com
