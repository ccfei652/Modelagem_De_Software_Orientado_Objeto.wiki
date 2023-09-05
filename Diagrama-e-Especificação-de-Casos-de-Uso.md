# Diagrama de Casos de Uso
![image](https://github.com/ccfei652/Modelagem_De_Software_Orientado_Objeto/assets/143043797/0417693e-24e4-4a0b-ac16-14bd7e3c3698)



# Especificação de Casos de Uso


|   |  UC-01 – Visualizar lista de solicitações |
| ------------- | ------------- |
| Função  | Exibir lista de solicitações para prestador  |
| Atores  | Prestador  |
| Pré-Condições| Receber serviços solicitados pelo cliente.  |
| Pós-Condições  |  Exibição da lista para o prestador  |
| FLuxo principal| No momento em que o cliente solicita um serviço de acordo com a UC-04, essa solicitação é adicionada a uma lista disponível para visualização apenas dos usuários cadastros como “prestador”. |
| Fluxo Alternativo  | Não há ponto de inclusão  |
| Fluxo de Exceção  |  Não há ponto de extensão   |


<br>

|   |  UC-02 – Criar anúncio |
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
