# Leão Shop

Nova base visual da Leão Shop, criada do zero como uma página estática responsiva.

## Rodar localmente

Abra `index.html` no navegador. Não há dependências nem build obrigatório nesta primeira etapa.

## Estrutura atual

- Landing page responsiva com a identidade azul/amarela informada.
- Tela inicial de confirmação declaratória de idade.
- Seções institucionais e de atendimento.
- Nenhum checkout, carrinho transacional, catálogo de nicotina, cálculo de frete ou integração de pagamentos está ativo.

## Antes de habilitar comércio

A documentação original descreve produtos pods/vapes. A venda, publicidade, importação, entrega e pagamento de produtos de vaping estão sujeitos a restrições federais e provinciais no Canadá. A confirmação declaratória da tela inicial não é uma verificação de idade suficiente para concluir uma venda.

Antes de implementar qualquer fluxo comercial, validar a legalidade do produto e do modelo de venda na província de destino, a idade legal aplicável, as regras de publicidade e entrega, e a aceitação expressa do segmento pelo provedor de pagamento e pela plataforma de hospedagem.

## Segredos

Nunca colocar chaves NexusPag, segredos de webhook, tokens ou credenciais Supabase no frontend ou no Git. Como as credenciais anteriormente compartilhadas no chat ficaram expostas, revogue/rotacione-as antes de qualquer integração. Quando houver integração autorizada, use variáveis de ambiente no servidor.

## Próximos itens técnicos (somente após validação legal)

- Projeto Supabase novo e políticas de acesso (RLS).
- Backend de pedidos e processamento de pagamentos.
- Webhook com validação HMAC, tolerância temporal e idempotência.
- Marcação de pedido pago apenas após evento de crédito confirmado.
- Verificação de idade robusta e controles por região.
- Política de privacidade, termos, devoluções e informações legais.
