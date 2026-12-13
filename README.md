# Magento 2 — Frete Correios

| | |
| --- | --- |
| Módulo | `HEX_Correios` |
| Versão | 1.0.1 |
| Tipo | Método de frete (transportadora) |
| Compatibilidade | Magento Open Source / Adobe Commerce 2.4.x |
| PHP | 7.4 ou superior |
| Licença | Comercial, proprietária |

## O que o módulo faz

Calcula frete dos Correios no carrinho e no checkout do Magento 2, com preço e prazo por serviço.

- Serviços configuráveis, com os códigos 04669 e 04162 já previstos.
- Autenticação por usuário, código de acesso e cartão de postagem.
- Dimensões e peso padrão por produto, com mapeamento de atributos para largura, altura e comprimento.
- Frete grátis por valor de carrinho, com limite configurável.
- Taxa extra por valor fixo ou percentual, e prazo extra em dias.
- Formato de embalagem, valor declarado, mão própria e aviso de recebimento.

## Como a cotação é calculada

A cotação é síncrona: o módulo consulta a API dos Correios no momento em que o carrinho é montado e devolve as opções de frete com valor e prazo.

Não há cron, fila nem webhook. Se a API dos Correios não responde, o método não devolve cotação naquele momento.

## Requisitos

- Magento 2.4.x com os módulos nativos `Magento_Store`, `Magento_Sales`, `Magento_Quote` e `Magento_SalesRule`.
- PHP 7.4 ou superior.
- Contrato ativo nos Correios com usuário, código de acesso e cartão de postagem.
- SDK dos Correios (`hex/sdk-correios-php`) instalado no projeto, com `guzzlehttp/guzzle` 6.3 ou superior.

## Instalação

Copiar o conteúdo do pacote para `app/code/HEX/Correios/` e executar, na raiz do Magento:

```
php bin/magento module:enable HEX_Correios
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento setup:static-content:deploy -f
php bin/magento cache:flush
```

## Configuração

Lojas → Configuração → Vendas → Métodos de Entrega → Correios.

| Campo | O que faz |
| --- | --- |
| Enabled | Liga ou desliga o método |
| Title | Nome exibido ao comprador |
| Usuário | Usuário do contrato nos Correios |
| Código de Acesso | Código de acesso da API |
| Cartão de Postagem | Cartão de postagem do contrato |
| Formato da encomenda | Formato usado no cálculo |
| Serviço de valor declarado | Inclui valor declarado na cotação |
| Serviço de mão própria | Inclui mão própria na cotação |
| Serviço de aviso de recebimento | Inclui aviso de recebimento na cotação |
| Serviços | Códigos de serviço cotados |
| Serviço com entrega gratuita | Serviço oferecido sem cobrança |
| Valor máximo p/ frete grátis | Valor de carrinho a partir do qual o frete é gratuito |
| Altura / Largura / Comprimento padrão | Medidas usadas quando o produto não tem atributo próprio |
| Peso da encomenda | Origem do peso: produto ou padrão |
| Exibir prazo de entrega | Mostra o prazo ao lado do valor |
| Mensagem do prazo de entrega | Texto exibido junto ao prazo |
| Prazo extra | Dias somados ao prazo informado pelos Correios |
| Taxa Extra | Acréscimo por valor fixo ou percentual |
| Mapeamento de atributos | Atributos do produto usados para largura, altura e comprimento |
| Show Method if Not Applicable | Exibe o método quando não há cotação |
| Sort Order | Ordem de exibição entre os métodos de entrega |

## Limitações

- Não faz rastreamento do envio nem atualização de status do pedido a partir do código de rastreio.
- Não gera etiqueta nem declaração de conteúdo.
- A cotação depende da disponibilidade da API dos Correios no momento da compra.

## Solução de problemas

| Sintoma | Causa provável |
| --- | --- |
| Nenhum método de frete aparece | Método desabilitado, credenciais inválidas ou CEP fora de cobertura |
| Valor diferente do site dos Correios | Medidas ou peso padrão divergentes, ou serviço adicional habilitado |
| Frete grátis não aplicado | Limite de valor não atingido ou serviço gratuito não selecionado |
| Erro de autenticação | Usuário, código de acesso ou cartão de postagem incorretos |

## Licença e suporte

Software comercial proprietário. O uso é licenciado para a loja que adquiriu o módulo; redistribuição e revenda não são permitidas. Suporte e atualizações por 12 meses a partir da compra.

Contato: contato@hexcommerce.com.br
