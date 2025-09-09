# Diagrama de Casos de Uso

<img width="951" height="645" alt="image" src="https://github.com/user-attachments/assets/ba854965-5816-400f-8407-860339bdd406" />

# Especificação dos Casos de Uso

### UC01 – Afiliar-se (Consumidor)

**Ator Primário:** Consumidor
**Objetivo:** Permitir que o consumidor se cadastre para pesquisar e comprar medicamentos.

**Pré-condições:**

* Possuir CPF válido.

* Possuir dados de contato (e-mail e/ou telefone).

**Fluxo Principal:**

1. O consumidor acessa a tela Cadastrar-se.

1. O sistema solicita nome completo, CPF, e-mail, senha, endereço e telefone.

1. O consumidor preenche e confirma o formulário.

1. O sistema valida CPF e campos obrigatórios.

1. O sistema cria a conta e envia confirmação (e-mail/SMS).

1. O consumidor ativa a conta (quando aplicável) e acessa a plataforma.

**Fluxos Alternativos:**

* (FA1) CPF inválido → o sistema rejeita o cadastro e exibe mensagem.

* (FA2) CPF já cadastrado → o sistema solicita login ou recuperação de senha.

* (FA3) E-mail não confirmado (quando exigido) → o sistema mantém a conta em status pendente até confirmação.

**Pós-condições:**

* Conta de consumidor ativa.

* Consumidor apto a filtrar medicamentos e processar pagamento.

**Regras de Negócio:**

* Um CPF por conta (unicidade).

* Idade mínima ≥ 18 anos (ou responsável legal).

* Senha deve atender a política de segurança definida (tamanho mínimo, complexidade).

### UC02 – Afiliar-se (Farmácia/Distribuidora)

**Ator Primário:** Farmácia/Distribuidora
**Objetivo:** Permitir que a farmácia/distribuidora se cadastre para cadastrar e gerenciar medicamentos.

**Pré-condições:**

* Possuir CNPJ válido.

* Informar Responsável Técnico (nome, CRF/registro).

* Disponibilizar dados de contato e endereço da unidade.

**Fluxo Principal:**

1. A farmácia acessa a tela Afiliação.

1. O sistema solicita CNPJ, razão social, nome fantasia, endereço, e-mail, telefone, responsável técnico e comprovações (quando aplicável).

1. A farmácia preenche e envia o formulário.

1. O sistema valida CNPJ (formato e unicidade) e campos obrigatórios.

1. O sistema aprova a afiliação e cria a conta organizacional.

1. A farmácia acessa o painel e configura usuários/roles internos (opcional).

**Fluxos Alternativos:**

* (FA1) CNPJ inválido → o sistema rejeita e exibe mensagem.

* (FA2) CNPJ já cadastrado → o sistema orienta a recuperar acesso.

* (FA3) Dados incompletos/inconsistentes → o sistema solicita correção e mantém o processo pendente.

**Pós-condições:**

* Conta de farmácia/distribuidora ativa.

* Ator apto a cadastrar e gerenciar medicamentos.

**Regras de Negócio:**

* Um CNPJ por conta ativa (unicidade).

* O cadastro exige Responsável Técnico válido.

* Perfis de acesso internos devem seguir papéis/permissões definidos (ex.: Administrador, Operador).

### UC03 – Cadastrar Medicamento

**Ator Primário:** Farmácia/Distribuidora
**Objetivo:** Registrar medicamentos próximos à validade para disponibilização na plataforma.

**Pré-condições:**

* Farmácia/Distribuidora afiliada e autenticada.

* Existência de estoque do item.

**Fluxo Principal:**

1. A farmácia acessa Medicamentos → Cadastrar.

1. Informa nome, princípio ativo, fabricante, lote, data de fabricação, validade, quantidade, preço original e preço promocional.

1. O sistema valida campos obrigatórios e regras de preço/validade.

1. O sistema registra o medicamento e o torna disponível para consulta.

**Fluxos Alternativos:**

* (FA1) Campos incompletos → o sistema sinaliza e impede o salvamento.

* (FA2) Preço promocional ≥ preço original → o sistema bloqueia até correção.

* (FA3) Validade expirada → o sistema bloqueia cadastro.

**Pós-condições:**

* Medicamento cadastrado e disponível para busca.

* Item passa a compor a oferta pública da farmácia.

**Regras de Negócio:**

* Apenas itens com validade futura podem ser cadastrados.

* Preço promocional deve ser menor que o preço original.

* Cada lote deve possuir identificador único por CNPJ.

### UC04 – Gerenciar Medicamento

**Ator Primário:** Farmácia/Distribuidora
**Objetivo:** Editar dados ou remover medicamentos já cadastrados.

**Pré-condições:**

* Existirem medicamentos previamente cadastrados.

* Usuário com permissão para editar/remover.

**Fluxo Principal:**

1. A farmácia acessa Medicamentos → Meus cadastros.

1. Seleciona um item para editar ou remover.

1. O sistema valida as alterações (preço, validade, estoque).

1. O sistema salva as alterações ou inativa o item (remoção lógica).

**Fluxos Alternativos:**

* (FA1) Item em processo de compra → edição limitada (campos críticos bloqueados).

* (FA2) Tentativa de remoção com pedidos pendentes → o sistema impede e orienta finalizar pedidos.

**Pós-condições:**

* Dados do medicamento atualizados ou item indisponibilizado.

* Listagens e busca refletem o estado atual.

**Regras de Negócio:**

* Não é permitido alterar informações que invalidem compras em andamento.

* Remoção é preferencialmente lógica (histórico e auditoria).

### UC05 – Filtrar Medicamento

**Ator Primário:** Consumidor
**Objetivo:** Pesquisar medicamentos disponíveis conforme critérios.

**Pré-condições:**

* Existirem medicamentos cadastrados.

* Consumidor autenticado (quando exigido para visualizar preços/estoque local).

**Fluxo Principal:**

1. O consumidor acessa Buscar/Filtrar.

1. Define critérios: Nome/Princípio ativo; Faixa de preço; Prazo de validade (ex.: até 3 meses); Localização/raio de distância

1. O sistema aplica os filtros e retorna os resultados ordenados.

1. O consumidor visualiza detalhes e seleciona um item para continuar a compra.

**Fluxos Alternativos:**

* (FA1) Nenhum resultado → o sistema sugere ajustar filtros.

* (FA2) Conexão instável → o sistema exibe mensagem e permite tentar novamente.

**Pós-condições:**

* Consumidor com lista de opções relevante para eventual compra.

**Regras de Negócio:**

* Resultados devem exibir apenas itens disponíveis.

* Ordenação padrão por menor preço ou menor distância (configurável).

### UC06 – Processar Pagamento

**Atores:** Consumidor (primário), Instituição Financeira (secundário)
**Objetivo:** Concluir o pagamento do pedido com segurança.

**Pré-condições:**

* Consumidor selecionou um medicamento e confirmou o carrinho.

* Informações de entrega/retirada definidas (quando aplicável).

**Fluxo Principal:**

1. O consumidor seleciona a forma de pagamento (cartão, PIX, etc.).

1. O sistema envia a transação à Instituição Financeira/gateway.

1. A Instituição Financeira valida dados (autenticação, saldo/limite).

1. A Instituição Financeira retorna o status (aprovado/negado).

1. O sistema registra o pagamento, atualiza estoque e gera comprovante.

1. O sistema notifica consumidor e farmácia.

**Fluxos Alternativos:**

* (FA1) Negado por saldo/limite → o sistema informa falha e permite tentar outra forma.

* (FA2) Timeout/falha de comunicação → o sistema marca como inconcluso e tenta conciliar; consumidor pode reprocessar.

**Pós-condições:**

* Pedido com status pago (ou falha registrada).

* Estoque decrementado e comprovante disponível.

**Regras de Negócio:**

* Transações devem usar provedor homologado e PCI-DSS (quando aplicável).

* Política de estorno e prazo definidos pela plataforma/financeira.

* Estoque é reservado por um tempo limite durante o checkout.


## Diagrama de Classe

<img width="1222" height="645" alt="image" src="https://github.com/user-attachments/assets/d7688245-cd21-4fda-808a-fe5ddef39eaa" />

## Diagrama de Sequência

### Afiliar-se Farmácia/Distribuidora

<img width="1507" height="676" alt="image" src="https://github.com/user-attachments/assets/16760fae-89c0-40c5-bddf-729065b43518" />

### Afiliar-se Consumidor

<img width="1443" height="678" alt="image" src="https://github.com/user-attachments/assets/49378f52-49d2-4a2e-bab3-cbce9c2303e1" />

### Cadastrar Medicamento

<img width="1697" height="638" alt="image" src="https://github.com/user-attachments/assets/5db10114-094b-428d-9953-ba5f17499942" />

### Filtrar Medicamento

<img width="1782" height="598" alt="image" src="https://github.com/user-attachments/assets/b2689a2b-f50d-4d39-8fe8-375a2510c9de" />

### Gerenciar Medicamento

<img width="1241" height="692" alt="image" src="https://github.com/user-attachments/assets/b36fed77-37bb-42a2-9e9a-cb264dbbc3c3" />

