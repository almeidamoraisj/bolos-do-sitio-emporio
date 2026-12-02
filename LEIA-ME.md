# Base de cardápio digital — perfil Barra do Garças
Versão 1.1 — configuração centralizada. Extraída da Revisão 07. Catálogo vazio de propósito.

1. Edite `loja.js` com nome, WhatsApp (55 + DDD + número), horário e prefixo.
2. Edite `catalogo.js`; use `catalogo.exemplo.js` como referência (dados fictícios). Adicionais são globais e limitados a um de cada por unidade, como no original.
3. Edite somente `taxas.js` para todas as taxas, limites em metros e origem das rotas. Aliases e identificação ficam em `script.js`.
4. Personalize cores em `style.css` e imagens em uma nova pasta `assets/produtos`. Use apenas dados de catálogo confiáveis, pois o renderizador usa HTML.
5. Rode `python -m http.server 8000` nesta pasta e abra localhost:8000; publique via HTTPS para GPS. Configure chave própria em `google-maps-config.js` se desejar Google.

## Núcleo preservado
`script.js`: carrinho, adicionais, GPS, identificação de bairro, pagamento e WhatsApp. `delivery-map.js`: mapa manual; `internal-routing.js`: cálculo local; `delivery-routes.js`: tarifas por percurso. `bairros-referencia.js` e `assets/entrega/`: perfil geográfico regional, com JSON espelho e mapa cadastral. `revisao-bairros.html`: ferramenta original de consulta de pontos (não valida todos os polígonos).

O perfil geográfico é específico de Barra do Garças, Pontal e Aragarças; para outras cidades é necessário adaptar dados, regras, referências e seleção de cidades. Polígonos aproximados herdados da revisão original, não revalidados. A chave Google original e os dados comerciais foram removidos. O catálogo vazio não permite pedidos até ser preenchido. Não há backend nem envio automático sem ação do cliente.

## Configuração das entregas (V1.1)
- `BARRA_NEIGHBORHOOD_FEES`: valor em reais por bairro.
- `BARRA_DEFAULT_FEE`: valor para bairro não cadastrado em Barra do Garças.
- `DELIVERY_DISTANCE_TIERS`: `limitMeters`, `nearFee` (até o limite inclusive), `farFee` (acima).
- `DELIVERY_REFERENCE`: nome, latitude e longitude da origem compartilhada. A nova origem precisa estar a até 160 m de uma rua da rede local; fora da cobertura será necessário atualizar a rede.
- Os valores históricos em arquivos geográficos são metadados legados, não usados para cobrar. Não é necessário editá-los.
- Após editar, publique e recarregue a página sem cache; use uma nova versão da URL de `taxas.js` se a hospedagem mantiver cache.
