# Dados que precisamos

O objetivo inicial é reproduzir o cenário de baixa taxa de quadros relatado no PC com Ryzen 7 5700X e Radeon RX 9060 e separar diferenças de configuração de sinais de limite de CPU ou GPU. Colete somente dados observáveis e resumos de desempenho.

| Grupo | Campos | Para que servem | Fonte |
|---|---|---|---|
| Sistema | Windows e build, fabricante/modelo da CPU, núcleos/threads, fabricante/modelo da GPU, VRAM, RAM, DirectX, driver/data, ferramenta/versão de métricas | Confirma a plataforma e permite comparar sessões de máquinas diferentes | DxDiag, Gerenciador de Tarefas e ferramenta do fabricante; transcrever os campos, sem enviar arquivos brutos |
| Tela | resolução e frequência do monitor | Registra a saída que afeta a carga gráfica | Configurações de Vídeo do Windows |
| Jogo | versão exibida, resolução, preset, ray tracing, upscaler, V-Sync e limite de FPS | Torna a sessão comparável e documenta os recursos ativos | Interface normal do jogo |
| Inicialização | abriu ou não, tempo até o menu, etapa atingida e mensagem de erro visível | Mostra até onde a execução chegou sem instrumentar o processo | Cronômetro e observação da tela |
| Desempenho | FPS médio, FPS baixo (rótulo fornecido pela ferramenta, como 1% low ou p99), tempo de quadro, CPU/GPU busy ou utilização; clock, temperatura, potência, RAM e VRAM se disponíveis | Compara fluidez, carga e possível limite térmico observado | PresentMon/FrameView e/ou ferramenta oficial do fabricante |
| Sessão | duração, cena/atividade, resultado e observação curta | Ajuda a comparar execuções equivalentes | Pessoa que executou |
| Opcional | mesmos campos com saída em 1280 × 720 | Ajuda a observar se reduzir resolução muda o desempenho | Segunda sessão, mudando somente a resolução |

Antes de enviar qualquer contribuição, os campos **CPU (fabricante/modelo)**, **GPU (fabricante/modelo)**, **driver**, **versão do Windows** e **ferramenta de métricas** precisam estar preenchidos. Registre também o tipo de API gráfica (por exemplo D3D12) quando a interface ou o relatório normal a indicar. Se uma métrica não estiver disponível, marque `N/D`; não estime.

Não precisamos de endereço de função, disassembly, stack trace, conteúdo de memória, imagem de disco, arquivos do jogo, shader extraído, pacote de recursos, dump, ETL ou hash do executável para esta triagem inicial. Esse protocolo não tenta provar que o binário Xbox inicializa no Android.

## Como enviar os resultados

1. Preencha uma cópia da planilha ou copie os modelos em [templates/submission](../templates/submission/).
2. Confira cada campo de texto e remova o nome de usuário do Windows, caminho local, nome do computador, número de série, conta, e-mail e tokens. O login público do GitHub é usado apenas na estrutura de pastas.
3. Publique somente os campos resumidos usando a estrutura de pastas em [captures/README.md](../captures/README.md) e os arquivos em [templates/submission](../templates/submission/).
4. O login público do GitHub identifica a pasta do contribuidor. Não use nome civil.
5. Não anexe os logs brutos ao repositório público. Se uma análise posterior precisar deles, combine um canal privado e revise o conteúdo antes de compartilhar.

Uma contribuição sem identificação de CPU, GPU e driver deve ser completada antes de abrir o pull request. Consulte [CONTRIBUTING.md](../CONTRIBUTING.md).

## Limites de interpretação

Uma captura curta de PC pode mostrar que o jogo chegou ao menu, apresentar o FPS observado e sugerir se a carga varia com a resolução. Ela não demonstra compatibilidade de ABI ARM64, funcionamento de loader PE, compatibilidade do sistema Xbox, inicialização no Android, paridade visual ou desempenho no REDMAGIC. Para isso serão necessárias etapas e evidências próprias no aparelho.
