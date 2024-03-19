# Encontrar e definir os casos de uso do sistema

## 1. O que são casos de uso: 

Caso de uso (use case) é a especificação de uma sequência completa de interações entre um sistema e um
ou mais agentes externos a esse sistema. Representa um relato de uso de certa funcionalidade do sistema em questão, sem revelar a estrutura e o comportamento internos desse sistema. Casos de uso está diretamente relacionado ao verbo infinitivo.

## 2. Casos de uso do sistema: 

### Cliente compra um produto

Cliente escolhe o produto e se encaminha ao caixa, o vendedor escaneia os produtos e registra no sistema de cobrança, pede para o cliente informar o CPF, informa o valor total ao cliente e pergunta a forma de pagamento, caso seja no cartão: cliente realiza o pagamento na máquina de cartão e aguarda o aprovação do pagamento. Caso seja em dinheiro: cliente entrega o dinheiro e o vendedor entrega o troco se necessário. Caso seja por transferência por PIX: o vendedor gera o código QR code para o cliente escanear e realizar o pagamento, o vendedor aguarda confirmação pelo sistema. Após isso, o sistema irá emitir a nota fiscal e a nota fiscal de devolução, o vendedor entrega ao cliente e finaliza o processo. 


### Cliente realiza a troca do produto

Cliente se encaminha ao caixa para realizar a troca de uma peça, o vendedor pede para o cliente informar o CPF para buscar seus dados da compra realizada pelo sistema e solicita a nota fiscal de devolução, o vendedor realiza a busca do produto no sistema de estoque para verificar a disponibilidade dos tamanhos, caso o tamanho requisitado esteja disponível: o vendedor se encaminha ao estoque para buscar o produto e entrega ao cliente. Caso não tenha o tamanho requisitado, o vendedor irá gerar um cupom para compras na loja no valor do produto ou reembolsar o cliente, finalizando o processo.

### Funcionário realiza a reposição das peças no mostruário

Funcionário realiza a vistoria visual das peças presentes e faltantes no mostruário, o funcionário realiza a consulta dos produtos disponíveis no estoque, caso esteja disponível: o funcionário busca as peças e realiza a reposição no mostruário. Caso não esteja disponível, ela reporta para seu superior a falta das peças, finalizando o processo. 

### Gerente realiza a divulgação do seu negócio

Por meio do sistema de CRM, a gerente divulga os materiais promocionais para os clientes que já compraram na sua loja e para as redes sociais com o objetivo de buscar novos clientes potenciais. O sistema irá divulgar diferentes materiais de acordo com o perfil do cliente, recomendando peças semelhantes ou sugerindo alternativas.

### Gerente realiza o pedido com o fornecedor

A gerente acessa o sistema de estoque para realizar a consulta dos itens faltantes, por meio do sistema de fluxo de caixa será verificado a necessidade da compra de novos produtos, comprar mais ou menos de determinado produto com base nos dados de desempenho das vendas. Por meio dos dados, o responsável irá tomar a melhor decisão do que deve ser pedido e encaminhar ao fornecedor.

## 3. Atores diretamente relacionados com os casos de uso do sistemas:

- Gisele (Gerente); 
- Funcionários; 
- Clientes (Ator Primário).

## 4. Diagrama de Casos de Uso

![UCD drawio (1)](https://github.com/Faelestevs/Projeto-Desenvolvimento-de-Sistemas-I/assets/158126344/4ee889b4-9e53-4bfc-9899-caeeca4e1121)
