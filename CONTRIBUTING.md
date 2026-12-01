# Contribuir com uma captura

Use uma cópia autorizada do jogo, iniciada pelo método normal. Este repositório recebe apenas documentação e resumos sanitizados de sessões.

## Identifique o hardware antes de enviar dados

Antes de criar um commit que inclua resultados de captura, preencha e revise:

- fabricante e modelo da CPU;
- contagem de núcleos e threads, quando disponível;
- fabricante e modelo da GPU;
- VRAM e memória RAM instaladas, quando disponíveis;
- versão e build do Windows;
- versão/data do driver gráfico;
- API gráfica relatada, se visível;
- ferramenta e versão usadas para coletar FPS e frame time.

Esses campos aparecem na planilha e no modelo de relato. Use `N/D` quando o driver ou a ferramenta não fornecer um dado. Não complete com estimativas.

## Fluxo

1. Abra uma issue usando o formulário **Windows capture** e informe CPU, GPU, Windows, driver e ferramenta de métricas.
2. Execute a sessão seguindo [EXECUCAO_WINDOWS.md](docs/EXECUCAO_WINDOWS.md).
3. Preencha o resumo sanitizado. Não comite o CSV bruto, DxDiag, vídeo, screenshots, ETL, dumps, executáveis ou arquivos do jogo.
4. Salve o resumo em `captures/<prefixo>/<github-login>/<capture-id>/`. Use os dois primeiros caracteres do login em minúsculas como prefixo. Exemplo: `captures/co/coding-br/20261201-pc01-01/`.
5. Atualize `captures/<prefixo>/<github-login>/index.csv` com uma linha por etapa medida. Esse índice separado por dono reduz conflitos entre contribuições simultâneas.
6. No pull request, confirme novamente CPU, GPU e driver, indique a pasta da captura e diga se os dados são de referência, menu, gameplay ou comparação 720p.
7. Aguarde revisão antes de mesclar a contribuição.

## Dados proibidos neste repositório

Não envie conteúdo de memória, endereços privados, disassembly, código de jogo, chaves, credenciais, arquivos do jogo, cópias de executáveis/bibliotecas, shaders, dumps ou logs brutos. Não documente métodos para contornar proteção, integridade, anti-cheat ou anti-tamper. Se o jogo bloquear a inicialização, relate somente a mensagem exibida e pare a captura.

## Identificadores

Use IDs neutros como `PC-01` e `RUN-01`. Não use nome do computador, nome de usuário, caminho de arquivos, número de série, conta ou e-mail.

O identificador de diretório é o **login público do GitHub**, normalizado para minúsculas. Não use nome civil. O GitHub registra a autoria da issue e do pull request; inclua somente o login público na pasta de dados.
