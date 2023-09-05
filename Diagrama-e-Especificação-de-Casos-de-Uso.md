# Diagrama de Casos de Uso
![image](https://github.com/ccfei652/Modelagem_De_Software_Orientado_Objeto/assets/143043797/0417693e-24e4-4a0b-ac16-14bd7e3c3698)



# Casos de Uso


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