# Coleta de desempenho no Windows

Repositório público com o protocolo e os modelos para uma pessoa registrar uma execução autorizada de GTA VI no Windows. A finalidade é documentar inicialização, estabilidade e métricas visíveis de desempenho para comparar cenários de PC e orientar medições futuras no Android.

Este projeto comunitário não é afiliado à Rockstar Games ou à Take-Two Interactive.

## Conteúdo

- [Execução no Windows](docs/EXECUCAO_WINDOWS.md): sequência de captura para AMD, NVIDIA, Intel ou outra GPU suportada.
- [Dados necessários](docs/DADOS_NECESSARIOS.md): campos que ajudam a diagnosticar a execução e por que precisamos deles.
- [Como contribuir](CONTRIBUTING.md): hardware obrigatório antes de enviar uma contribuição.
- [Capturas por contribuidor](captures/README.md): pastas organizadas por login do GitHub e ID da execução.
- [Planilha de captura](outputs/2026-12-01-windows-capture-kit/captura-windows.xlsx): modelo vazio para registrar sistema e sessões.
- [Modelos de contribuição](templates/submission/): JSON do sistema, CSV por etapa e resumo em Markdown.

## O que a captura cobre

O protocolo aceita qualquer CPU e GPU. Registra fabricante e modelo do processador e da placa gráfica, versões dos drivers, configurações visíveis do jogo, tempo até o menu, resultado da sessão e métricas disponíveis na ferramenta escolhida. Uma comparação opcional entre duas resoluções pode indicar se a execução reage à carga gráfica.

Isso ajuda a localizar gargalos de desempenho e a definir uma referência observável. Não revela, por si só, formatos internos do jogo, código, dados de memória ou detalhes de uma implementação Xbox. Este repositório não coleta traces de chamadas internas e não é prova de inicialização no Android.

## Privacidade e escopo

Compartilhe apenas valores agregados e texto redigido. Mantenha localmente o relatório completo do DxDiag e os CSVs brutos da ferramenta de métricas escolhida. Não publique vídeo, capturas com nomes de conta, caminhos pessoais, número de série, dumps, ETL, executáveis, bibliotecas, shaders ou arquivos do jogo.

Execute o jogo normalmente, por meio do método autorizado que já usa. Não use depuradores, injetores, hooks, extração de memória, alteração de arquivos do jogo ou métodos para desativar ou contornar mecanismos de proteção. Se uma proteção bloquear a inicialização, pare e registre apenas a mensagem exibida.

Consulte [como enviar os resultados](docs/DADOS_NECESSARIOS.md#como-enviar-os-resultados) antes de abrir um relato público.

## Fontes do procedimento

- [AMD: Monitor Performance Metrics with AMD Software: Adrenalin Edition](https://www.amd.com/en/resources/support-articles/faqs/DH3-038.html)
- [Intel PresentMon: captura de desempenho para diferentes fornecedores de hardware](https://game.intel.com/ch/intel-presentmon/)
- [NVIDIA FrameView: métricas de desempenho para GPUs GeForce, AMD e Intel](https://images.nvidia.com/content/geforce/technologies/frameview/frameview-1-7-user-guide-web-version.pdf)
- [Microsoft: Which version of DirectX is on your PC?](https://support.microsoft.com/en-us/windows/hardware/display-graphics/which-version-of-directx-is-on-your-pc)
