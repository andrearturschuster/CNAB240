# Inspetor / Validador CNAB 240

Ferramenta web para **inspecionar, validar e editar** arquivos CNAB 240 (remessa e retorno) direto no navegador. É um único arquivo `index.html` (HTML + CSS + JavaScript inline, sem bibliotecas externas e sem build).

> **Privacidade:** todo o processamento acontece **no seu navegador**. Nenhum arquivo é enviado a servidores — os dados de remessa/retorno não saem da sua máquina.

## Recursos

- **Detecção automática de banco** pelas posições 1–3 da primeira linha.
- **Bancos com leiaute e validação próprios:**
  - Sicredi (748) — Pagamento a Fornecedor e Folha de Pagamento (serviço 30, leiaute 082)
  - Itaú (341) — SISPAG
  - Banco do Brasil (001)
  - Sicoob (756) — Importação CNAB 240 v2.11
- **Modo genérico FEBRABAN** para bancos sem plugin dedicado: exibe os campos pelo leiaute padrão (pagamentos e cobrança — segmentos P, Q, R, S, T, U, Y) sem aplicar regras específicas, com opção de validar pelo FEBRABAN.
- **Segmentos "fora do manual"** são sinalizados e exibidos pelo leiaute genérico, sem validação específica.
- **Inspeção de remessa** com validação campo a campo (tamanho de 240 bytes, numérico/data/código de barras, regras do banco) e destaque dos erros.
- **Validação da estrutura do arquivo (Sicredi):** numeração dos lotes (`0000` no header de arquivo, `0001` em diante nos lotes, `9999` no trailer — Nota G007), nº sequencial do registro no lote começando em `00001` e crescendo de 1 em 1 (Nota G012), presença dos trailers de lote e de arquivo, segmentos obrigatórios em par por forma de lançamento (A+B, J+J-52), limites de 70 lotes por arquivo e 10.000 movimentos por lote, e a regra de conta Sicredi de 6 dígitos no crédito em conta-corrente. Correspondem às ocorrências de rejeição AA, AH, AO, H1, HG, HH e YB.
- **PIX por dados bancários (chave 05):** leiaute próprio do segmento B, com a chave nas posições 068-091 decomposta em CPF/CNPJ + ISPB + tipo de conta (Nota G024) e validada.
- **Painéis recolhidos por padrão,** com o nome do favorecido e o valor do pagamento no próprio cabeçalho de cada registro (os segmentos complementares B, J-52 e Z mostram os dados do lançamento que acompanham) e botão **Expandir tudo / Recolher tudo**.
- **Inspeção de retorno** com decodificação das ocorrências e status por registro (Efetivado / Aceito-Agendado / Informativo / Rejeitado) para os quatro bancos, com resumo por classe, valor confirmado e **filtro por status** (Todos / Efetivados / Aceitos / Rejeitados / Informativos) para mostrar apenas os registros de interesse.
- **Editor de campos:** botão **Editar** abre uma tela com todos os registros e seus campos editáveis (respeitando tamanho e tipo de cada posição), com busca, aplicação com reanálise e download do `.REM` editado.
- **Diretório de bancos:** menu → **Bancos** abre uma janela com o nome, o **código de compensação (Compe)** e o **ISPB** das instituições, com ícone e busca por nome/código/ISPB. Os bancos com validação nativa vêm sinalizados.
- **Ferramenta de código de barras:** decodifica código de barras (44 díg.) e linha digitável de boleto (47) e de convênio/arrecadação (48), com round-trip barras ↔ linha.
- **Exportação de relatório em PDF** (offline, sem bibliotecas).
- **Exportação do resumo em CSV** (offline): colunas conforme o modo (remessa — erros, atenção e "fora do manual"; retorno — status, códigos e descrições das ocorrências), respeitando o filtro de status ativo. Delimitador `;` com BOM UTF-8, abrindo direto no Excel em pt-BR.
- **Arquivos `.REM` de exemplo por banco:** menu → **Exemplos (.REM)** carrega uma remessa de exemplo — validada a 0 erros pelo próprio inspetor — para Sicredi (748), Itaú (341), Banco do Brasil (001) e Sicoob (756), útil para conhecer a ferramenta sem um arquivo em mãos.
- Arrastar-e-soltar arquivo, colar conteúdo e leitura via seletor de arquivo.

## Como usar

Acesse a página publicada ou abra o `index.html` localmente (basta abrir o arquivo no navegador). Em seguida:

1. Cole o conteúdo de um arquivo `.REM`/`.RET` (240 colunas por linha), arraste o arquivo para a área de entrada ou use **Abrir arquivo…**.
2. Clique em **Analisar**.
3. Use o menu lateral para alternar entre **Inspecionar CNAB 240**, **Inspecionar Retorno** e a ferramenta de **Código de Barras**.
4. Para alterar campos, clique em **Editar**, ajuste os valores e use **Aplicar e reanalisar** ou **Baixar .REM**.

## Publicação no GitHub Pages

O projeto é totalmente estático e a publicação é automática: o workflow `.github/workflows/deploy-pages.yml` envia a raiz do repositório para o GitHub Pages a cada push na branch `main` (ou manualmente pela aba **Actions**). Em **Settings → Pages**, a origem deve estar como **GitHub Actions**.

A página fica disponível em `https://<usuario>.github.io/<repositorio>/`.

O GitHub Pages serve via HTTPS, necessário para o funcionamento pleno da leitura de arquivos e do download do `.REM`.

### Arquivo opcional `bancos-catalogo.js`

O `index.html` já traz embutido o diretório de bancos e os ícones essenciais, então funciona sozinho. Opcionalmente, o arquivo `bancos-catalogo.js` pode ser colocado ao lado do `index.html`: ele expõe `window.BANCOS_CATALOGO` com o registro completo e **todos os ícones** (por código de compensação e por identificador), disponíveis para uso futuro. Se o arquivo não estiver presente, o aplicativo continua funcionando normalmente.

## Aviso

Ferramenta de apoio à conferência de arquivos CNAB 240. As tabelas de leiautes e ocorrências seguem os manuais dos bancos e o padrão FEBRABAN, mas podem existir variações por versão/convênio. Confira sempre com o manual vigente do seu banco antes de usar em produção.
