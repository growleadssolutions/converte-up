# Oito artigos para negócios locais — revisão de 05/12/2026

## Entrega e convenção

Oito arquivos Markdown adicionados em `src/content/blog/`. Autor `ConverteUp`, data editorial `2026-12-05`. O nome do arquivo é o slug; a URL é `/blog/<categoria>/<slug>/`. Títulos, descrições, categorias, tags, títulos e descrições SEO estão no frontmatter. Nenhum artigo preexistente ou URL publicada foi alterado nesta tarefa.

As capas são opcionais no schema. O case usa a captura real do novo site como capa e a captura real do site antigo no corpo, ambas já existentes em `public/images/cases/`. Os demais artigos não receberam capas genéricas.

| Título | Categoria / slug |
| --- | --- |
| Como conseguir mais pedidos de instalação de ar-condicionado em Curitiba pelo Google | `seo/instalacao-ar-condicionado-curitiba-google` |
| Case Reecell: como uma assistência técnica em Bombinhas passou a ser encontrada no Google | `seo/case-reecell-bombinhas-google` |
| Quanto investir no Google Ads para instalação de ar-condicionado? | `google-ads/quanto-investir-google-ads-instalacao-ar-condicionado` |
| Como divulgar uma empresa de serviços em Bombinhas antes da alta temporada | `aquisicao-digital/divulgar-empresa-servicos-bombinhas-alta-temporada` |
| Minha empresa atende em domicílio. Como aparecer no Google Maps sem loja física? | `seo/google-maps-sem-loja-fisica` |
| Devo criar uma página para cada serviço ou colocar tudo na mesma página? | `criacao-de-sites/pagina-para-cada-servico` |
| O cliente pede orçamento no WhatsApp e some. O que mudar no atendimento? | `aquisicao-digital/cliente-pede-orcamento-whatsapp-e-some` |
| O que acontece com meu domínio, site e contas do Google se eu trocar de agência? | `aquisicao-digital/trocar-agencia-dominio-site-contas-google` |

## Separação editorial

- Curitiba: jornada concreta de contratação e estrutura da página de instalação; remete ao guia existente de cadastro no Google.
- Case: contexto, mudanças e relato existente, sem transformar a captura do site em prova de desempenho.
- Ads: decisão econômica com hipóteses explícitas; remete ao artigo geral de custos.
- Bombinhas: preparação operacional antes, durante e depois da temporada; complementa o artigo de verba para pousadas e restaurantes.
- Maps: elegibilidade de atendimento em domicílio, endereço e cobertura; não repete o tutorial geral de cadastro.
- Páginas de serviço: critérios para separar ou agrupar e URLs ilustrativas; preserva URLs existentes.
- WhatsApp: atendimento após a chegada, modelos de mensagens e registro da etapa de parada.
- Troca de agência: inventário de ativos, permissões e pagamentos; remete ao artigo existente de migração técnica.

## Case Reecell: evidências e pendências

O case permanece com `draft: true`.

Fontes internas: seção de resultados de `src/pages/seo.astro`, seção do case da home e as duas capturas reais fornecidas no projeto. A unidade original foi preservada: **mais de 100 visitantes por mês**. O artigo atribui o dado ao relato existente, sem apresentá-lo como uma nova medição independente. As capturas documentam apresentação e conteúdo do site, não tráfego ou receita.

Antes de liberar o case, confirmar:

1. Mês ou intervalo a que se refere o dado de visitantes, ferramenta/relatório de origem, definição da métrica e abrangência dos canais.
2. Consultas, posições e períodos que sustentam a afirmação de ganho nas pesquisas locais.
3. Datas e abrangência de cada intervenção para uma cronologia documentada, caso se queira acrescentá-la.
4. Para eventual menção a aproximadamente R$ 40 mil: indicador exato, períodos comparados, base documental e contexto. O valor não foi incluído no artigo. Sua menção em texto de serviço não basta como comprovação.

Essas pendências ficam neste documento, fora do corpo editorial do artigo.

## Prévia de rascunhos

`isBlogPostVisible`, em `src/lib/blog.ts`, permite rascunhos somente quando `import.meta.env.DEV` é verdadeiro. Listagem, categorias, rotas e artigos relacionados usam o mesmo filtro. Rascunhos têm identificação de prévia local e `noindex, nofollow` na página do artigo; a data é rotulada como editorial.

Isso também permite revisar os três rascunhos antigos no servidor de desenvolvimento, sem alterar seus arquivos ou estados. O build normal continua excluindo todos os rascunhos. Não foi criada uma variável de ambiente que habilite rascunhos em produção.

Arquivos de suporte alterados:

- `src/lib/blog.ts`
- `src/pages/blog/index.astro`
- `src/pages/blog/[category]/index.astro`
- `src/pages/blog/[category]/[slug].astro`

## Fontes oficiais consultadas

Consultadas em 05/12/2026 e citadas nos trechos pertinentes dos artigos:

- [Google: áreas de cobertura](https://support.google.com/business/answer/9157481?hl=pt-BR)
- [Google: diretrizes de representação](https://support.google.com/business/answer/3038177?hl=pt-BR)
- [Google: classificação local](https://support.google.com/business/answer/7091?hl=pt-BR)
- [Perfil da Empresa: propriedade principal](https://support.google.com/business/answer/3415281?hl=pt-BR)
- [Google Ads: níveis de acesso](https://support.google.com/google-ads/answer/9978556?hl=pt-BR)
- [Google Ads: administrador pagador](https://support.google.com/google-ads/answer/9703430?hl=pt-BR)
- [Google Ads: orçamento diário médio](https://support.google.com/google-ads/answer/6385083?hl=pt-BR)
- [Analytics: acesso e restrições](https://support.google.com/analytics/answer/9305587?hl=pt-BR)
- [Tag Manager: permissões](https://support.google.com/tagmanager/answer/6107011?hl=pt-BR)
- [Search Console: usuários e proprietários](https://support.google.com/webmasters/answer/7687615?hl=pt-BR)
- [Pesquisa Google: páginas de entrada](https://developers.google.com/search/docs/essentials/spam-policies#doorway-abuse)

## Verificação realizada

- `npm.cmd run build`: aprovado, 54 páginas; sete novas rotas incluídas. Schema da coleção validado pelo build.
- `git diff --check`: aprovado. Avisos de conversão LF/CRLF não indicaram erro de whitespace.
- Navegação Playwright: oito artigos com HTTP 200, presentes na listagem e na categoria correspondente.
- 24 combinações de página/largura: oito artigos em 1440, 390 e 320 px, sem overflow horizontal da página.
- Revisão visual da leitura no celular para os oito textos; tabela de orçamento com rolagem interna e foco por teclado verificados.
- H1 único, description, canonical, autoria, data e schema BlogPosting conferidos nas oito páginas. Na prévia, canonical usa a origem local conforme configuração existente.
- 17 destinos internos únicos do corpo dos artigos: HTTP 200; âncora `#resultados` existente.
- CTAs específicos com WhatsApp `5541991816988` e mensagem coerente; sem envio de mensagens.
- Imagens do case carregadas; nenhum erro de JavaScript observado durante a navegação.
- Case ausente de `dist/blog/seo/`, da listagem compilada e de `dist/sitemap-0.xml`.
- Artigos antigos sem diff; alterações anteriores da home e serviços preservadas.
- Sem commit, push ou deploy nesta tarefa.

### Matemática do exemplo de Ads

Preço 1.000 − variáveis 600 = margem 400. Reserva pretendida 200 por instalação: aquisição máxima 200. Fechamento 25%: limite total 50 por lead. Gestão 600 / 40 leads = 15 por lead; teto de mídia na hipótese = 35 por lead.

Mídia 1.200 / CPL 30 = 40 leads; 40 × 25% = 10 instalações. Margem total 4.000 − mídia 1.200 − gestão 600 = 2.200 antes dos custos fixos e demais despesas não modeladas. Aquisição total por instalação = 180. Com fechamento de 15%, sobra 600; com 10%, saldo de −200. Todos os valores são hipotéticos.
