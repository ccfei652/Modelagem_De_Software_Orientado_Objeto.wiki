# Diagrama de Casos de Uso
![image](https://github.com/ccfei652/Modelagem_De_Software_Orientado_Objeto/assets/143043797/5a7d27d5-212c-4ee1-87fa-24446004a1dc)



# Especificação de Casos de Uso


|   |  UC-01 – Visualizar lista de pedidos|
| ------------- | ------------- |
| Função  | Exibir lista de pedidos para prestador  |
| Atores  | Prestador  |
| Pré-Condições| Receber serviços solicitados pelo cliente.  |
| Pós-Condições  |  Exibição da lista de pedidos para o prestador  |
| FLuxo principal| No momento em que o cliente solicita um serviço de acordo com a UC-04, essa solicitação é adicionada a uma lista disponível para visualização apenas dos usuários cadastros como “prestador”. |
| Fluxo Alternativo  | Não há ponto de inclusão  |
| Fluxo de Exceção  |  Não há ponto de extensão   |


<br>

|   |  UC-02 – Criar Serviço |
| ------------- | ------------- |
| Função  | Criação de anúncio de serviços  |
| Atores  | Prestador  |
| Pré-Condições| Estar logado com um perfil de “Prestador”.  |
| Pós-Condições  |  Geração do anúncio  |
| FLuxo principal| 1 - Prestador seleciona opção de criar anúncio; 2 - Sistema exibe opções de tipo de serviço e pede detalhamento; 3 - Prestador seleciona a opção e detalha o serviço;  4 - Sistema valida criação de anúncio; 5 - Sistema cria anúncio.|
| Fluxo Alternativo  | Não há ponto de inclusão  |
| Fluxo de Exceção  |  Não há ponto de extensão   |

<br>

|   |  UC-03 – Fazer login |
| ------------- | ------------- |
| Função  | Realizar login   |
| Atores  | Prestador e Cliente |
| Pré-Condições| Usuário cadastrado  |
| Pós-Condições  |  Entrar no SIstema  |
| FLuxo principal| 1-Usuário insere suas credenciais de login; 2 - Sistema valida login; 3 - Sistema redireciona usuário para a página principal; 4- Sistema envia nova senha para usuário por meio de email.|
| Fluxo Alternativo  | Não há ponto de inclusão  |
| Fluxo de Exceção  | 1 - Usuário tentar fazer login com credenciais erradas; 2- Sistema identifica o erro e informa o usuário  |


<br>

|   |  UC-04 – Solicitar Serviço |
| ------------- | ------------- |
| Função  | Solicitar um serviço   |
| Atores  | Cliente |
| Pré-Condições| Cliente estar visualizando a lista de serviços  |
| Pós-Condições  |  Adição da solicitação à lista de serviços  |
| FLuxo principal| 1 - Usuário seleciona um serviço; 2 - Sistema exibe o serviço detalhado; 3 - Usuário prossegue com a contratação do serviço; 4 - Sistema disponibiliza formulário de dados do pagamento; 5 - Usuário prossegue com a inserção dos dados; 6 - Sistema valida pagamento|
| Fluxo Alternativo  | Não há ponto de inclusão  |
| Fluxo de Exceção  | O serviço estar indisponível para data desejada pelo cliente  |


<br>

|   |  UC-05 – Avaliar Serviço |
| ------------- | ------------- |
| Função  | Avaliar um serviço   |
| Atores  | Cliente |
| Pré-Condições| Cliente ter solicitado um serviço  |
| Pós-Condições  |  Efetuar pagamento  |
| FLuxo principal| 1 - Usuário entra na aba de serviços contratados; 2 – Usuário seleciona o serviço; 3 - Sistema exibe o serviço detalhado; 4 – Usuário clica em um botão de avaliação; 5 - Usuário realiza a avaliação; 6 - Usuário submete a avaliação|
| Fluxo Alternativo  | Não há ponto de inclusão  |
| Fluxo de Exceção  | UC-09 Realizar Denúncia  |


<br>

|   |  UC-06 – Realizar Pagamento |
| ------------- | ------------- |
| Função  | Realizar pagamento de um serviço   |
| Atores  | Cliente |
| Pré-Condições| Serviço finalizado e avaliado  |
| Pós-Condições  |  Não possui  |
| FLuxo principal| 1 - Usuário entra na aba de serviços contratados; 2 – Usuário seleciona o serviço; 3 - Sistema exibe o serviço detalhado; 4 – Usuário clica em um botão pagamento; 5 - Usuário escolhe a forma de pagamento; 6 - Usuário efetua o pagamento|
| Fluxo Alternativo  | Não há ponto de inclusão  |
| Fluxo de Exceção  | Erro a efetuar o pagamento  |


<br>

|   |  UC-07 – Visualizar lista de serviços |
| ------------- | ------------- |
| Função  | Usuário ter acesso a lista de serviços   |
| Atores  | Cliente |
| Pré-Condições| Cliente estar logado  |
| Pós-Condições  |  UC-04 |
| FLuxo principal| 1 - Usuário entra na aba de lista de serviços; 2 – Usuário tem acesso a serviços executados e disponíveis |
| Fluxo Alternativo  | Não há ponto de inclusão  |
| Fluxo de Exceção  | Não possui  |


<br>

|   |  UC-08 – Realiza Cadastro |
| ------------- | ------------- |
| Função  | Usuário realizar um cadastro   |
| Atores  | Cliente ou Prestador |
| Pré-Condições| Não possui |
| Pós-Condições  |  UC-03 |
| FLuxo principal| 1 – Usuário ou Prestador acessa a opção de cadastro; 2– Usuário/Prestador preenchem seus dados; 3 – Usuário/Prestador clicam no botão de conclusão de cadastro; 4- Usuário/Prestador são redirecionados para tela de login|
| Fluxo Alternativo  | Não há ponto de inclusão  |
| Fluxo de Exceção  | Não possui  |

<br>

|   |  UC-09 – Realizar Denúncia |
| ------------- | ------------- |
| Função  | Realiza denúncia de um serviço executado   |
| Atores  | Cliente e Suporte |
| Pré-Condições| Ter contratado um serviço |
| Pós-Condições  |  Cliente ser reembolsado |
| FLuxo principal| 1 - UC-07; 2– Usuário selecionado o serviço executado no qual o mesmo quer realizar uma denúncia; 3– Usuário clica o botão de denúncia; 4– Usuário preenche um formulário de denúncia e anexa um boletim de ocorrência; 5– Usuário envia o formulário; 6– Formulário é enviado a equipe de suporte para análise|
| Fluxo Alternativo  | Não há ponto de inclusão  |
| Fluxo de Exceção  | Não possui  |
