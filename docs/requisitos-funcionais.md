# Requisitos funcionais

## Eventos

A aplicação deve permitir criar e organizar eventos de alimentação. Cada evento deve ter nome, descrição, tipo, data e horário, prazo para alterações e status.

Status mínimos: `RASCUNHO`, `ABERTO`, `ENCERRADO`, `REALIZADO` e `CANCELADO`. As ações permitidas devem respeitar o status; eventos encerrados ou realizados não aceitam contribuições. Defina as transições entre status.

## Participantes

Cada usuário representa um colaborador e participa dos eventos com seu próprio cadastro. Colaboradores podem participar de vários eventos, mas não mais de uma vez no mesmo evento. O cadastro deve incluir nome, CPF válido com 11 dígitos e permitir informar restrições alimentares.

## Categorias e itens

Eventos podem organizar itens por categoria. Cada item deve informar nome, categoria e quantidade necessária.

## Contribuições e prazo

Participantes podem incluir, alterar ou remover contribuições até o prazo definido para o evento. Cada contribuição associa participante, item e quantidade. Mais de uma pessoa pode contribuir com o mesmo item, mas a soma não pode ultrapassar a quantidade necessária. Após o prazo ou o encerramento do evento, alterações não são permitidas.

Defina um comportamento consistente para a interação entre prazo e status do evento.

## Restrições alimentares

O cadastro do participante deve permitir informar restrições alimentares. Essas informações devem estar disponíveis para consulta na lista de participantes do evento.

## Acesso e permissões

A aplicação deve permitir cadastro e login de usuários. O usuário que cria um evento é seu organizador e pode gerenciar seus dados, itens e status. Usuários autenticados podem participar de eventos e gerenciar suas próprias contribuições, respeitando os prazos e as regras do evento. As permissões devem ser validadas no backend.

## Escolha de implementação

Identifique uma necessidade do sistema não detalhada neste enunciado e implemente uma solução pequena e útil para ela. Pode ser um comportamento, uma regra ou uma funcionalidade.

Quando uma alteração afetar dados ou compromissos já registrados, como cancelamentos, exclusões ou mudanças de quantidade, defina um comportamento consistente e esteja preparado para explicá-lo.
