# Executar a captura no Windows

Faça primeiro uma sessão de referência sem mudar drivers, clocks, BIOS ou opções gráficas. Use apenas uma cópia do jogo que você esteja autorizado a executar e inicie-a pelo método normal.

## 1. Registre o sistema

1. Pressione `Win + R`, digite `dxdiag` e pressione Enter.
2. Use **Salvar Todas as Informações** e guarde o TXT no próprio computador.
3. Transcreva para a aba **Sistema**: edição e build do Windows, DirectX, fabricante/modelo da CPU, núcleos e threads, fabricante/modelo da GPU, VRAM, memória instalada e driver/data.
4. Registre também a ferramenta e versão usadas para as métricas, resolução e taxa de atualização do monitor. Esses campos de CPU, GPU e driver são obrigatórios antes de enviar a contribuição.

O DxDiag contém identificadores e detalhes do computador. Não publique o TXT bruto. A Microsoft documenta o DxDiag como ferramenta para consultar e compartilhar informações do sistema e dos drivers DirectX.

## 2. Registre as opções visíveis do jogo

Antes de iniciar a medição, anote a versão que aparece na interface, se houver, e as opções atuais: resolução, predefinição gráfica, ray tracing, upscaler, V-Sync e limite de FPS. Não mude essas opções durante a sessão de referência.

## 3. Configure a captura de métricas

Escolha uma ferramenta de captura compatível com a GPU e informe o nome e a versão na planilha. Para FPS e tempo de quadro em diferentes fornecedores, use o [PresentMon](https://game.intel.com/ch/intel-presentmon/) ou o [FrameView](https://www.nvidia.com/en-us/geforce/technologies/frameview/). As ferramentas do fabricante também podem fornecer sensores específicos:

- AMD: AMD Software: Adrenalin Edition, em **Desempenho > Métricas**;
- NVIDIA: NVIDIA App ou FrameView;
- Intel: PresentMon e, quando disponível, Intel Graphics Software.

Registre FPS, tempo de quadro, CPU/GPU busy ou utilização, se oferecidos. Clock, temperatura, potência, RAM e VRAM são opcionais e dependem do fabricante, modelo e driver. Use intervalo próximo de **1 segundo** quando a ferramenta permitir. Guarde CSVs e logs detalhados localmente; publique apenas valores resumidos.

## 4. Faça a sessão de referência

1. Inicie a captura de métricas antes de abrir o jogo.
2. Inicie o jogo normalmente e anote o tempo até chegar ao menu principal. Se não abrir, registre a mensagem e encerre a tentativa.
3. Deixe o menu parado por **30 segundos**.
4. Carregue uma sessão e jogue por **60 segundos** em uma área identificável. Anote a cena ou atividade em poucas palavras.
5. Pare a captura e preencha uma linha para `menu` e outra para `jogo 60 s` na aba **Sessões**. Use o mesmo log local para resumir os intervalos, se possível.

Se houver congelamento ou falha, não repita o lançamento em sequência. Anote o horário aproximado, a última etapa alcançada e o texto visível do erro.

## 5. Teste opcional de resolução

Faça este passo somente depois de salvar a referência. Repita a sessão de 60 segundos e altere **apenas a resolução de saída** para 1280 × 720. Preserve a cena, predefinição, ray tracing, upscaler, limite de FPS e as demais opções. Marque a linha como `A/B 720p`.

Se a taxa de quadros subir muito com a resolução menor e a GPU ficar perto da utilização máxima, isso é compatível com um limite predominantemente gráfico. Se pouco mudar e a GPU ficar abaixo da utilização máxima, pode haver outro limite. É uma indicação, não um diagnóstico definitivo.

## 6. Envie apenas o resumo

Preencha a planilha ou o CSV. Antes de enviar, confirme que CPU, GPU, driver, Windows e ferramenta de métricas estão identificados. Remova caminhos pessoais e confira que as notas não contenham nomes de conta ou identificadores. Envie os valores agregados por um relato no repositório. Mantenha localmente DxDiag, CSV bruto, vídeos, screenshots e quaisquer logs detalhados.

## Interrompa a captura se

- aparecer aviso de proteção, integridade ou bloqueio;
- houver travamento persistente, superaquecimento ou comportamento inesperado do sistema;
- o registro exigir ferramenta que injete código, leia memória do processo ou altere os arquivos do jogo.

Registre somente o que apareceu na tela e pare. Não tente contornar o bloqueio.
