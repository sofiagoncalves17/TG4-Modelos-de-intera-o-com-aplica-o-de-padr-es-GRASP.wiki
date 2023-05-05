
![](https://cdn.discordapp.com/attachments/1078456162514636810/1104164199640350820/SequenceDiagram2_grasp.jpg)
#  Descreva como os padrões foram aplicados e o motivo de sua utilização.

Criador:
* controlePedido cria Registradora
* controlePedido cria Token
* Venda cria Pagamento

Motivo: Criamos estas novas instâncias para implementar um método que satisfaça as responsabilidades de determinada classe. Também para gerar menor dependência para facilitar a manutenção, além de garantir acoplamento baixo.

Especialista na Informação
* Registradora: Sabe quando pedido foi finalizado
* Pagamento: Sabe as formas de pagamento, subtotal, total, confirmação do pagamento
* Lanchonete: Sabe os pedidos prontos, os status dos pedidos e pedidos em espera.

Motivo: baixo acoplamento e Coesão Alta permitem o encapsulamento das informações e a diminuição das requisições de serviços externos.

Acoplamento Baixo
* finalizarPedido
* realizarPagamento
* efetuarPagamento

Motivo: elementos são independentes e com isso, não sofrem com alterações em outros componentes e podem ser reutilizados e de fácil compreensão.

Controlador
* controlePedido
Motivo: aumenta as possibilidades de reutilização e de interfaces plugáveis, assim, gerando melhor visualização das atividades e operações do sistema.

Coesão Alta
* Registradora
* Venda
* Pagamento
