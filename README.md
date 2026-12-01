Cabine de Fotos Duo

Aplicação web para captura fotográfica síncrona em tempo real entre dois utilizadores através de salas privadas, com geração automática de tiras fotográficas no formato 2x6" personalizáveis.

Demonstração: cabinedefotos-364fb.web.app

Visão Geral

O Cabine de Fotos Duo resolve o desafio da captura fotográfica remota conjunta, permitindo que um anfitrião (Host) crie uma sessão e partilhe um código alfanumérico de 6 caracteres com um convidado. A aplicação sincroniza os disparos das câmaras e compila as capturas numa tira fotográfica pronta a descarregar.

Funcionalidades Principais

Gestão de Salas: Criação de sessões privadas (Host) e acesso imediato via código único de 6 dígitos (Convidado).

Captura Síncrona: Coordenação do temporizador e disparo remoto entre os participantes ligados à mesma sala.

Composição Visual (2x6"): Pré-visualização em tempo real e montagem automática das fotografias no formato clássico de cabine.

Personalização de Molduras: Seleção de temas, padrões gráficos e aplicação automática da data na tira final.

Exportação Local: Geração e transferência direta da imagem final no navegador sem necessidade de processamento externo.

Arquitetura e Tecnologias

Front-end: HTML5, CSS3, JavaScript (ES6+)

Processamento Gráfico: HTML5 Canvas API para manipulação de imagem, composição de grelha e renderização da tira final

Comunicação e Média: WebRTC / MediaDevices API para acesso e transmissão de fluxo de vídeo

Infraestrutura e Alojamento: Firebase Hosting e sincronização de estado em tempo real

Estrutura do Projeto

├── index.html          # Estrutura principal da aplicação e interface de sala
├── 404.html            # Página de redirecionamento para rotas inválidas
├── firebase.json       # Configurações de deploy e regras do Firebase Hosting
├── logo.png            # Identidade visual da aplicação
└── preview.jpg         # Imagem de demonstração para documentação


Execução Local

Para executar o projeto localmente:

Clonar o repositório:

git clone https://github.com/Supra0811/cabinedefotos.git


Aceder ao diretório do projeto:

cd cabinedefotos


Iniciar um servidor HTTP local (necessário para permissões da MediaDevices API / câmara):

npx serve .


(Alternativamente, utilizar a extensão Live Server no VS Code).

Autor

João Pedro Fonseca Faria

GitHub: @Supra0811

Contacto: joao.pedro.fonseca.faria@gmail.com
